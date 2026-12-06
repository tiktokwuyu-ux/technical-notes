# TypeScript Readonly 与不可变更新：配置编辑器的结构共享、撤销和身份比较

一个配置编辑器通常同时持有已保存版本和当前草稿。如果草稿直接引用已保存对象，再通过嵌套属性修改，取消操作也无法恢复原始值。本文使用 readonly 类型与结构共享实现分组配置更新，讨论深层只读、无变化时保留引用、撤销历史及序列化边界。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 区分服务器基线和本地编辑草稿

已保存基线来自服务器确认的版本，草稿代表尚未提交的修改。两者最初可以共享同一个不可变对象；当某个字段修改时只复制发生变化的路径。如果共享对象被原地修改，dirty 判断、取消编辑和历史快照都会失效。把状态更新集中在纯函数内。

```html
<div>
  <section><h2>配置编辑器</h2><label>应用名称<input name="appName"></label><p role="status" data-dirty></p></section>
</div>
```

```typescript
type Field=Readonly<{key:string;value:string}>;
type Group=Readonly<{id:string;fields:readonly Field[]}>;
type Config=Readonly<{groups:readonly Group[]}>;
```

## 2. Readonly 默认只约束一层属性

Readonly<T> 不会自动递归转换每个嵌套属性。数组需要 readonly T[] 或 ReadonlyArray<T>，嵌套对象也应建立相应只读类型。类型约束在编译后消失，来自其他 JavaScript 代码的引用仍可能被修改。对于只读 DTO，明确类型边界比在任意对象上强制使用深冻结更容易维护。

```html
<div>
  <fieldset><legend>基本设置</legend><label>项目名称<input name="name"></label><label>说明<input name="description"></label></fieldset>
</div>
```

```typescript
type Shallow=Readonly<{fields:{key:string;value:string}[]}>;
// Shallow.fields 不能重新赋值，但其数组元素仍然可修改。
const safe:readonly Field[]=[{key:'name',value:'项目'}];
```

## 3. 按稳定业务身份定位修改目标

使用 groupId 和字段 key 定位要更新的对象，而不是数组下标。分组排序、插入新字段后，下标不再可靠。对于不存在的字段，应返回原对象或明确报错，不能在普通更新函数中偷偷创建字段。新字段的添加应由独立业务操作负责。

```html
<div>
  <section data-group-id="notifications"><label>邮件地址<input data-field-key="email"></label></section>
</div>
```

```typescript
function lookup(config:Config,groupId:string,key:string):Field|undefined{return config.groups.find(group=>group.id===groupId)?.fields.find(field=>field.key===key);}
```

## 4. 只复制从根到修改对象的路径

结构共享的目标不是让每次编辑创建全量深拷贝，而是保留未修改的分组和字段引用。只有值真正变化才返回新的字段、字段数组、分组和根对象。下面的更新函数不会修改 source；对于不存在的键或值相同的情况返回原对象，便于上层通过身份判断无变化。

```html
<div>
  <section><h3>通知设置</h3><label>邮件通知<input name="email"></label><label>站内提醒<input name="inbox"></label></section>
</div>
```

```typescript
function updateField(source:Config,groupId:string,key:string,value:string):Config{
  let changed=false;
  const groups=source.groups.map(group=>{
    if(group.id!==groupId)return group;
    let local=false;
    const fields=group.fields.map(field=>{
      if(field.key!==key||field.value===value)return field;
      local=true;return {...field,value};
    });
    if(!local)return group;changed=true;return {...group,fields};
  });
  return changed?{...source,groups}:source;
}
```

## 5. 用引用相等表达无操作更新

若更新函数始终返回新的根对象，哪怕实际值未变化，也会触发依赖引用比较的重新计算。只有所有状态都通过不可变更新路径修改时，root===previous 才能表示本次无变化。草稿经过修改后再改回原值可能具有不同引用，因此判断相对服务器基线是否真正有差异需要内容比较或变更集合。

```html
<div>
  <p data-change-indicator>未检测到实际字段修改</p><button type="button" data-save>保存设置</button>
</div>
```

```typescript
function equalConfig(a:Config,b:Config):boolean{
  if(a===b)return true;
  if(a.groups.length!==b.groups.length)return false;
  return a.groups.every((g,i)=>{const other=b.groups[i];return g.id===other.id&&g.fields.length===other.fields.length&&g.fields.every((f,j)=>f.key===other.fields[j].key&&f.value===other.fields[j].value);});
}
```

## 6. 使用不可变快照建立有限撤销历史

因为每次更新都保留未变化路径，历史记录可以保存根对象引用，而不必每次结构化克隆全部数据。但旧快照仍然持有曾经存在的对象，需要限制历史长度。新操作发生后清除 redo 分支；取消编辑则回到服务器基线，并按业务规则决定是否清空历史。

```html
<div>
  <button type="button" data-undo>撤销</button><button type="button" data-redo>重做</button><output data-history-size></output>
</div>
```

```typescript
function makeHistory(initial:Config,limit:number){
  let current=initial;const past:Config[]=[],future:Config[]=[];
  return {get current(){return current;},
    apply(next:Config){if(next===current)return;past.push(current);while(past.length>limit)past.shift();current=next;future.length=0;},
    undo(){const prev=past.pop();if(prev){future.push(current);current=prev;}return current;},
    redo(){const next=future.pop();if(next){past.push(current);current=next;}return current;}
  };
}
```

## 7. 服务端保存时捕获提交快照

用户点击保存后继续编辑，网络响应可能确认较早的一版草稿。不能把当前草稿直接设置为已保存基线，否则尚未提交的新修改会被标记已保存。捕获提交时的对象引用，成功后以服务端返回的规范化配置及版本更新基线，再决定是否保留后续编辑。

```html
<div>
  <section><button type="button" data-save>保存草稿</button><p role="status" data-save-version></p></section>
</div>
```

```typescript
async function commitSnapshot(draft:Config,save:(value:Config)=>Promise<Config>){const submitted=draft;const confirmed=await save(submitted);return {submitted,confirmed};}
```

## 8. 在 JSON 边界恢复领域类型

只读类型不会自动验证 JSON，解析后需要检查分组身份唯一、字段身份唯一及值类型。示例模型只包含字符串，因此可直接序列化；若增加 Date、Map 或文件引用，就需要专用序列化协议。服务端版本冲突也不能通过本地结构共享自动解决。

```html
<div>
  <section role="alert"><p data-version-error>服务器配置可能已更新。</p><button type="button" data-reload>读取最新版本</button></section>
</div>
```

```typescript
function uniqueKeys(config:Config):boolean{
  return new Set(config.groups.map(g=>g.id)).size===config.groups.length&&config.groups.every(g=>new Set(g.fields.map(f=>f.key)).size===g.fields.length);
}
```

## 9. 测试不变性与结构共享

除了检查新值，还要断言原始对象未改变、未修改分组引用不变、相同值更新返回原对象。历史测试覆盖撤销、重做、新分支清除以及改回基线后的 dirty 判断。可在测试样本上递归冻结简单对象，帮助发现意外原地写入，但生产环境的冻结成本应另行评估。

```html
<div>
  <section><h3>编辑器验收</h3><ol><li>取消后恢复原值</li><li>无关分组保留引用</li><li>撤销后不污染基线</li></ol></section>
</div>
```

```typescript
const original:Config={groups:[{id:'a',fields:[{key:'x',value:'1'}]},{id:'b',fields:[]}]};
const updated=updateField(original,'a','x','2');
console.assert(original.groups[0].fields[0].value==='1');
console.assert(updated.groups[1]===original.groups[1]);
console.assert(updateField(updated,'a','x','2')===updated);
```

## 10. 选择合适的数据结构与更新粒度

小型配置树适合路径复制；对于非常大的索引化实体集合，可以按实体 ID 分离存储，降低深层遍历成本。大量历史快照需要独立容量预算，不能只看每次创建的对象数量。Readonly 提供静态约束，结构共享提供运行时更新纪律，两者结合才能支持可靠的取消、撤销和差异判断。

```html
<div>
  <section><button type="button" data-discard>放弃全部修改</button><p role="status" data-baseline></p></section>
</div>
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

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<!-- publisher:github-format=3 -->
