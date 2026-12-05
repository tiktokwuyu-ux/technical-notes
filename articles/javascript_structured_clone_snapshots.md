# JavaScript structuredClone 实战：编辑器数据快照、撤销与深拷贝边界

配置编辑器通常需要在用户点击保存之前保留一个可恢复的原始版本。如果只复制对象第一层，嵌套数组和对象仍可能被共享，取消编辑时就无法还原。structuredClone 提供浏览器原生的结构化克隆能力。本文以配置编辑器和撤销记录为例，讨论数据复制、循环引用、可转移对象以及不能克隆的类型。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 浅拷贝为何破坏取消编辑

下面的配置项包含嵌套通知对象。对象展开只能复制第一层，修改副本的 notification.enabled 仍可能改变原对象。对普通结构化数据，需要建立独立快照。

```html
<div>
  <section class="notification-editor"><h2>通知配置</h2><label><input type="checkbox" data-notify>接收通知</label><button type="button" data-cancel>取消编辑</button></section>
</div>
```

```javascript
const saved = { notification: { enabled: true } };
const shallow = { ...saved };
shallow.notification.enabled = false;
console.assert(saved.notification.enabled === false);
const draft = structuredClone(saved);
draft.notification.enabled = true;
console.assert(saved.notification.enabled === false);
```

## 2. 创建明确的编辑会话

将保存版本与编辑草稿分开，取消操作只恢复草稿，提交成功才接受服务器确认的数据。不要把表单元素、回调或整个组件实例放进待复制的业务对象。

```html
<div>
  <form data-profile-editor><label>显示名称<input name="name" required></label><button type="submit">保存</button><button type="button" data-restore>恢复</button></form>
</div>
```

```javascript
function createSession(initial) {
  let committed = structuredClone(initial);
  let draft = structuredClone(committed);
  return {
    getDraft: () => draft,
    restore() { draft = structuredClone(committed); },
    accept(serverValue) {
      committed = structuredClone(serverValue);
      draft = structuredClone(committed);
    }
  };
}
```

## 3. 日期、集合与 JSON 转换的区别

JSON 序列化会把 Date 转为字符串，并且 Map、Set 默认无法按原结构保存。结构化克隆可以复制这些内置类型，但这并不改变 HTTP 接口所采用的 JSON 契约。

```html
<div>
  <dl class="schedule-preview"><dt>更新时间</dt><dd data-last-edit></dd><dt>项目标签</dt><dd data-tag-count></dd></dl>
</div>
```

```javascript
const state = { updatedAt: new Date(), labels: new Set(['draft']), flags: new Map([['review', true]]) };
const snapshot = structuredClone(state);
console.assert(snapshot.updatedAt instanceof Date);
console.assert(snapshot.labels instanceof Set);
console.assert(snapshot.flags.get('review') === true);
```

## 4. 循环引用不等于无限递归

某些本地模型含父子引用或共享子对象。structuredClone 能保持这些引用关系在副本内部的结构，不会把循环引用直接递归到栈溢出。不过 JSON 接口仍不能直接序列化循环对象。

```html
<div>
  <section class="tree-editor"><h2>目录结构</h2><ul><li>项目目录<ul><li>配置目录</li></ul></li></ul></section>
</div>
```

```javascript
const parent = { name: 'root', children: [] };
const child = { name: 'config', parent };
parent.children.push(child);
const copy = structuredClone(parent);
console.assert(copy !== parent);
console.assert(copy.children[0].parent === copy);
```

## 5. 识别不能克隆的值

函数、DOM 节点不能通过结构化克隆复制，包含它们的对象可能抛出 DataCloneError。自定义类实例也不保证保留原型链、访问器或属性描述符。应先从运行时对象提取明确的业务字段。

```html
<div>
  <section class="export-panel"><button type="button" data-export>生成数据快照</button><p data-clone-error role="alert"></p></section>
</div>
```

```javascript
function trySnapshot(value) {
  try { return { ok: true, value: structuredClone(value) }; }
  catch (error) {
    if (error?.name === 'DataCloneError') return { ok: false, message: '数据包含不能复制的字段' };
    throw error;
  }
}
```

## 6. 实现具有容量限制的撤销栈

每次确定的编辑操作开始前记录一个独立快照，而不是每次读取视图都复制。给撤销记录设置上限；对于文本输入可在一次编辑事务结束时生成快照，避免按每个字符保存整份模型。

```html
<div>
  <div class="edit-toolbar"><button type="button" data-undo>撤销</button><output data-history-size>0</output></div>
</div>
```

```javascript
function createUndoHistory(limit) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('invalid limit');
  const history = [];
  return {
    push(value) {
      history.push(structuredClone(value));
      if (history.length > limit) history.shift();
    },
    undo() { return history.pop(); },
    get size() { return history.length; }
  };
}
```

## 7. 二进制数据复制与所有权转移

ArrayBuffer 可以被复制，也可以通过 transfer 选项转移。转移后原缓冲区被分离，不能再用于原来的编辑预览。用于撤销快照时通常需要复制；只有明确移交所有权的场景才考虑 transfer。

```html
<div>
  <section class="binary-editor"><h2>二进制文件处理</h2><input type="file" data-binary-file><output data-buffer-size></output></section>
</div>
```

```javascript
async function prepareBinary(file) {
  const original = await file.arrayBuffer();
  const retained = structuredClone(original);
  const moved = structuredClone(original, { transfer: [original] });
  return { retained, moved };
}
```

## 8. 避免把深拷贝当成响应式更新策略

如果每次修改一个复选框就深拷贝几千条记录，会产生不必要的分配。局部更新只复制发生变化的路径即可；完整快照应服务于明确的业务节点，例如撤销检查点。

```html
<div>
  <section class="feature-list"><label><input type="checkbox" data-feature="audit">开启审计</label><label><input type="checkbox" data-feature="report">开启报告</label></section>
</div>
```

```javascript
function setFeature(state, key, enabled) {
  return { ...state, features: { ...state.features, [key]: enabled } };
}
```

## 9. 不要直接克隆框架代理对象

响应式框架可能用 Proxy 包装对象。Proxy 不是结构化克隆支持的类型。应在业务边界建立普通数据 DTO，明确选取字段，不能依赖克隆框架内部运行状态。

```html
<div>
  <section class="draft-summary"><h2>待保存配置</h2><p data-display-name></p><p data-enabled-state></p></section>
</div>
```

```javascript
function toDraftDTO(model) {
  return { name: String(model.name), enabled: Boolean(model.enabled), tags: Array.from(model.tags, String) };
}
function capture(model) { return structuredClone(toDraftDTO(model)); }
```

## 10. 设计针对引用隔离的测试

测试重点不是两个对象的 JSON 字符串相同，而是修改嵌套值后原对象不变，以及共享引用在新对象内部仍保持正确关系。还应覆盖空值、特殊内置对象和克隆失败。

```html
<div>
  <section class="snapshot-checks"><h2>编辑器验证</h2><ul><li>取消编辑后恢复原值</li><li>连续撤销返回前一版本</li><li>错误快照不会覆盖原数据</li></ul></section>
</div>
```

```javascript
function verifySnapshot() {
  const original = { rows: [{ value: 1 }] };
  const copy = structuredClone(original);
  copy.rows[0].value = 2;
  if (original.rows[0].value !== 1) throw new Error('snapshot is not isolated');
}
```

## 总结

结构化克隆适合建立独立数据快照，而不是替代所有对象更新方式。先明确可复制的数据模型，区分普通复制与所有权转移，并为撤销历史设置容量和提交边界，才能在复杂编辑器中保持数据一致。

- 从党性入手 抓住作风问题本质
- 暴雨暴雪来了！大降温
- 小区禁止外卖上楼 机器人送1次0.99元
- 世界最快高铁列车完成设计定型
- 甲亢哥现身上海跳闪身步
- 国乒将与日本争冠
- “山野系男明星”越来越多
- L-15E高级教练机“回娘家”
- 独居女孩遇害：房东2天后发现异常报警
- 国务院安委会对福建隧道火灾挂牌督办
- 女明星不一定要穿裙子一样漂亮
- 日常接触购物小票会致癌？谣言
- “大巴司机开小门逃跑 没通知乘客”
- 王楚钦爆冲名场面
- 7岁女童叼风车摔倒 木棍直插脖颈
- 重卡女司机在长沙开嗓 唱进全国十强
- 娜扎被裙子勒红了
- 南京通报“女子怀疑大爷偷拍”
- 陆军特战队超萌小摩托全网求同款
- 李乃文：我算计朱瞻基 我是计算基
- 甲亢哥现身上海外滩打太极
- 田曦薇红毯造型像把丝巾裹身上
- 卡卡现身重庆 球迷扛20多斤相框追星
- 这些证书能抵个税
- 娜扎红毯被喊全名的反应
- 物业费涨价 业主该不该交
- 小区飘下大量百元钞票 目击者发声
- 比尔盖茨炮轰马斯克
- 长沙气温狂飙至30℃ 12月穿短袖
- 王楚钦神仙球
- 尖叫之夜田曦薇姜珮瑶撞衫
- 22岁男生爬山失联28天家属发声
- 国乒8-1击败德国队
- 80孃孃团：把生活过成自己喜欢的样子
- 盖茨：AI抢饭碗不是危言耸听
- 已有车主收到特斯拉FSD推送
- 浙江发现万年云湖遗址
- 林允造型被调侃像扑棱蛾子
- 赛前张雪儿子宣誓忘词 台下欢呼打气
- 遇害华人厨师家属发声：捐献其器官
- 薛之谦确诊单耳疲劳性失聪
- 张雨霏打破100米蝶泳短池亚洲纪录
- 22岁男子网购石膏粉自制牙套被卡
- 沈腾和白鹿像过年来串亲戚的
- 尖叫之夜杨紫C位
- 我们可能低估了周杰伦的赚钱能力
- 田曦薇尖叫之夜第三套造型
- 曾加价也要买的国产大众CC正式停产
- 林诗栋蒯曼3比0横扫德国组合
- 美国今年麻疹确诊病例接近7000例

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<!-- publisher:github-format=3 -->
