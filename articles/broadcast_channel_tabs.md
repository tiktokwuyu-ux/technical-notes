# 同源后台多标签页数据同步：BroadcastChannel、持久化与并发修改

管理后台中的两个标签页经常同时编辑通知偏好。如果只在 Vue 或 React 内部保存开关，另一标签页不会感知变化；如果只广播一个布尔值，新打开的页面又无法恢复历史状态。以账户通知偏好为例，下面建立可恢复的持久化状态、跨页面通知及明确的冲突策略，不把广播通道当成数据库。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 区分状态存储和变化通知

BroadcastChannel 连接同一存储分区中的同源上下文，消息在发布时传给其他连接，不提供离线消息重放，也不会自动发回发送该消息的对象。新标签页应先读取持久化数据；广播只告诉其他页面重新读取。若偏好涉及跨设备共享或授权，服务端仍是最终数据来源。

```html
<div>
  <section aria-label="通知设置"><label><input type="checkbox" name="email">邮件通知</label><output data-sync></output></section>
</div>
```

```javascript
const channel = new BroadcastChannel('preferences:v2');
channel.addEventListener('message', ({data}) => {
  if (data?.type === 'invalidate') reloadPreferences();
});
```

## 2. 为每个账户隔离命名空间

同一域名可能先后登录多个账户。将账户作用域作为持久化键的一部分，不能让新账户直接继承上一账户的偏好。通道名称也按作用域建立，但名称不是鉴权凭证。任何能运行在同源页面里的脚本都可能发送消息，因此消息只能作为刷新提示。

```html
<div>
  <section data-account><h2>当前账户通知</h2><p data-account-name></p></section>
</div>
```

```javascript
function namespace(accountId) {
  if (typeof accountId !== 'string' || !accountId) throw new Error('缺少账户身份');
  return `preferences:v2:${encodeURIComponent(accountId)}`;
}
```

## 3. 选择字段级存储避免无意覆盖

在两个标签页分别修改邮件与站内消息开关时，整对象读取、修改和写回不是事务。若两页使用不同的旧快照，会丢掉互不相关的修改。对于独立布尔字段可分别存储；若字段之间有强约束，则需要事务性存储或服务端版本控制。

```html
<div>
  <fieldset><legend>消息渠道</legend><label><input name="inbox" type="checkbox">站内消息</label><label><input name="digest" type="checkbox">日报</label></fieldset>
</div>
```

```javascript
function fieldStore(prefix, storage = localStorage) {
  const key = field => `${prefix}:${encodeURIComponent(field)}`;
  return {
    read: field => storage.getItem(key(field)) === 'true',
    write: (field, enabled) => storage.setItem(key(field), String(enabled)),
    owns: name => name === null || name.startsWith(`${prefix}:`)
  };
}
```

## 4. 设计只包含失效通知的消息协议

广播的数据不必包含完整配置，接收方应忽略不认识的版本和字段。版本字段用于协议升级，而不是并发冲突的绝对排序。消息发送失败不应把已经成功保存的本地状态回滚。独立字段允许使用较小粒度的无效化通知。

```html
<div>
  <p role="status" data-channel-state>等待其他页面变化</p>
</div>
```

```javascript
function isInvalidation(value) {
  return value !== null && typeof value === 'object' &&
    value.version === 2 && value.type === 'invalidate' &&
    typeof value.field === 'string';
}
```

## 5. 建立页面初始化和本地事件处理

下面给出单页偏好面板的主体逻辑：先注册监听器，再读取快照，避免初始化过程中漏掉变化。保存操作由具体表单字段触发，不需要在渲染阶段写入存储。这个版本把每个字段作为最后一次成功写入者获胜的独立偏好，若写入失败则恢复该字段显示并报告错误。

```html
<div>
  <form id="preferences"><label><input type="checkbox" name="email">邮件</label><label><input type="checkbox" name="digest">日报</label><p role="alert" data-error></p></form>
</div>
```

```javascript
function bindPreferences(root, accountId) {
  const prefix = namespace(accountId);
  const store = fieldStore(prefix);
  const chan = typeof BroadcastChannel === 'function' ? new BroadcastChannel(prefix) : null;
  const life = new AbortController();
  const fields = [...root.querySelectorAll('input[type=checkbox][name]')];
  const names = new Set(fields.map(x => x.name));
  const error = root.querySelector('[data-error]');
  function refresh() {
    try {
      for (const field of fields) field.checked = store.read(field.name);
    } catch { error.textContent = '本地存储不可用'; }
  }
  root.addEventListener('change', event => {
    const field = event.target;
    if (!fields.includes(field)) return;
    try {
      store.write(field.name, field.checked);
      error.textContent = '';
    } catch {
      refresh(); error.textContent = '保存失败'; return;
    }
    try { chan?.postMessage({version: 2, type: 'invalidate', field: field.name}); }
    catch { /* storage 事件仍能触发刷新 */ }
  }, {signal: life.signal});
  chan?.addEventListener('message', event => {
    if (isInvalidation(event.data) && names.has(event.data.field)) refresh();
  }, {signal: life.signal});
  window.addEventListener('storage', event => {
    if (event.storageArea === localStorage && store.owns(event.key)) refresh();
  }, {signal: life.signal});
  refresh();
  return () => { life.abort(); chan?.close(); };
}
```

## 6. 用 storage 事件处理兼容与恢复

localStorage 的 storage 事件会通知同源的其他文档，但不会通知发起写入的当前文档。删除整个存储区时 key 可能为 null，刷新逻辑要能处理这种情况。广播与 storage 通知可能同时抵达，读取当前状态应具备幂等性，不要每次都触发一次新的保存。

```html
<div>
  <section aria-label="同步状态"><p>当前标签页保存后立即更新，其他页面读取最新值。</p></section>
</div>
```

```javascript
window.addEventListener('storage', event => {
  if (event.storageArea === localStorage && event.key === null) {
    // 存储被清空后重新读取实际默认值，而不是继续展示旧快照
    refreshFromStorage();
  }
});
```

## 7. 处理休眠页面与浏览器返回缓存

长时间处于后台的页面恢复时，不能假设所有通知都已按预期处理。使用 visibilitychange 和 pageshow 做恢复性读取，尤其是从前进后退缓存恢复的文档。不要把 pagehide 一律当成销毁，因为被缓存的页面可能再次显示。

```html
<div>
  <output data-last-refresh aria-label="最近一次配置读取"></output>
</div>
```

```javascript
function observeRestore(refresh, signal) {
  window.addEventListener('pageshow', refresh, {signal});
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'visible') refresh();
  }, {signal});
}
```

## 8. 明确冲突处理的能力上限

两个页面同时改变同一开关时，本地存储只表达最后写入的结果，不能可靠表达用户真实意图先后。如果修改的是多个必须同时成立的设置，不能简单拆成多个独立键。可改为服务端按版本提交，冲突时重新获取状态并要求用户选择，避免覆盖其他会话的更新。

```html
<div>
  <section role="alert"><p>设置已在其他会话修改。</p><button type="button" data-reload>读取最新设置</button></section>
</div>
```

```javascript
async function saveVersioned(payload, etag) {
  const response = await fetch('/api/preferences', {
    method: 'PUT', headers: {'Content-Type':'application/json','If-Match':etag},
    body: JSON.stringify(payload)
  });
  if (response.status === 412) return {conflict:true};
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return {conflict:false, etag:response.headers.get('ETag')};
}
```

## 9. 在两个页面里验证关键竞态

测试必须包含初始化顺序、两页各改不同字段、同一字段交错修改、关闭一个页面后再次打开，以及清理存储后回到页面。使用独立浏览器上下文测试账户隔离；同一个上下文内的两页才应共享偏好。不要把通知收到的次数当作最终正确性指标，而要检查两个页面最终读取的值一致。

```html
<div>
  <section><h3>双标签页验收</h3><ol><li>A 修改邮件</li><li>B 修改日报</li><li>刷新 A 和 B 后核对两个开关</li></ol></section>
</div>
```

```javascript
// Playwright 测试中 pageA 与 pageB 来自同一个 browser context。
await pageA.getByRole('checkbox',{name:'邮件'}).check();
await pageB.getByRole('checkbox',{name:'日报'}).check();
await expect(pageB.getByRole('checkbox',{name:'邮件'})).toBeChecked();
await expect(pageA.getByRole('checkbox',{name:'日报'})).toBeChecked();
```

## 10. 退出账户时释放订阅并重建作用域

在 SPA 切换账户时，应销毁旧偏好绑定再建立新实例。不要让旧通道的异步事件在新账户页面执行。持久化保留策略取决于隐私需求：若需要退出即删除，必须仅删除当前账户的专用键，而不是清除整个域名存储。同步设计的重点是数据所有权、可恢复性及明确的冲突边界。

```html
<div>
  <section><button type="button" data-signout>退出账户</button><p role="status" data-session-state></p></section>
</div>
```

```javascript
let disposePreferences = () => {};
function switchAccount(root, nextAccountId) {
  disposePreferences();
  disposePreferences = nextAccountId ? bindPreferences(root, nextAccountId) : () => {};
}
```

- 从张居正法之必行看总书记用典考量
- 四连冠！国乒8比1力克日本
- 杭州12月气温31°C 西湖边上演乱穿衣
- 蓝天上的答卷
- 你在南方艳阳高照 我在北方大雪纷飞
- 王楚钦打崩张本智和
- 机器狼狼窝将展出
- 浪琴向赵丽颖道歉
- 特鲁姆普vs吴宜泽
- 大同强降雪 红墙飞檐美如水墨画
- 斯诺克要成我们的新国球了吗
- 中国科协辟谣新病害会致香蕉灭绝
- 36岁妈妈满头白发去墓地看望孩子
- 纽约华人社区已为梁杰才募集300万元
- 王楚钦2比1张本智和
- 王楚钦倒地爆冲救球
- 孙颖莎3比0横扫张本美和
- 1岁4个月娃乘车偶遇满车人民子弟兵
- 南京零元面馆沿街店铺均关店
- 记者登寒光乙驾驶舱自嘲太胖坐不下
- 北京大雪被外卖员的背影戳中了
- 李在明回忆戒严：妻子哭着开车送他
- 天安门武警雪中站成最美风景
- 新郎被挤到里面 主持人高情商救场
- 男子怂恿他人喝农药身亡被控故意杀人
- 宁波一高中生跑出世界冠军
- 刘亦菲阿布扎比观赛F1
- 林诗栋蒯曼混双完胜日本
- 人民日报评大结果成流行语
- 17岁英国女孩不来月经查出颅内肿瘤
- 法拉第未来被纳斯达克通知退市
- 时隔1672天 韩国总统重返青瓦台官邸
- 高铁一等座乘客脱鞋将脚放小桌板上
- 现场感受王楚钦的爆冲美学
- 刘亦菲发文为唐嫣庆生
- 孙颖莎回应国乒夺冠
- 顾客打碎酒店窗玻璃遭索赔4万多元
- 本届混团世界杯国乒夺冠之路
- 波兰总理德国外长为何同时访华
- 北京7.4万人备勤扫雪铲冰
- 上海马拉松30年迎“热”考
- 伴檀健次歌声赏故宫唯美雪景
- 本轮雨雪为何范围广持续时间长
- 徐冬冬：将退出演员行业 免费代言椰树
- 特朗普考虑恢复打击伊朗
- 汪明荃回应在酒店开音乐会被指降格
- MH370搜寻公司签7000万美元对赌协议
- 中国篮球名宿陈道宏逝世
- 王楚钦：中国队整体水平世界最强
- 北京山区积雪可达15厘米

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<!-- publisher:github-format=3 -->
