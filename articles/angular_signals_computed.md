# Angular Signals 实战：订单筛选、派生统计与不可变状态更新

Angular 后台常同时展示订单列表、筛选数量、待处理金额和选中项。如果每个区域分别保存统计结果，再在每个按钮事件中更新，某些分支就会遗漏同步。本文以 Angular 17+ standalone 订单面板为例，用 signal 保存事实、computed 表达派生关系，并说明何时才需要 effect。示例金额采用整数分，服务端状态枚举在 API 边界解析。

## 先定义真正需要保存的状态

订单数组是接口返回的事实，当前筛选条件和选择集合是用户输入；匹配数量和合计金额则是计算结果。不必为这些派生值各自创建可写 signal。这样切换订单状态后，筛选列表和统计会依据同一快照计算，减少多个赋值之间的不一致。金额若可能超过安全整数范围，应使用更严格的金额表示。

```html
<div>
  <section><h2>订单概览</h2><output data-count></output><output data-total></output><ul data-orders></ul></section>
</div>
```

```typescript
type OrderStatus='open'|'paid'|'cancelled';
interface Order {readonly id:string;readonly status:OrderStatus;readonly amountCents:number;readonly customer:string;}
type Filter='all'|OrderStatus;
```

## 用 computed 表达筛选与汇总

computed 会跟踪实际读取到的信号，缓存计算结果，在依赖失效后按需重新求值。它适合纯计算，不适合发送请求或修改其他 signal。这里将状态筛选和关键词匹配组合在一个派生值中，数量与金额继续读取 filtered，避免多套筛选条件逐渐产生差异。

```html
<div>
  <form><label>状态<select name="status"><option>全部</option><option>待付款</option></select></label><label>客户<input name="query"></label></form>
</div>
```

```typescript
import {signal,computed} from '@angular/core';
export function createOrdersModel(initial:readonly Order[]=[]){
 const orders=signal<readonly Order[]>(initial);
 const filter=signal<Filter>('all');const query=signal('');
 const filtered=computed(()=>{
  const status=filter(),q=query().trim().toLocaleLowerCase();
  return orders().filter(o=>(status==='all'||o.status===status)&&(!q||o.customer.toLocaleLowerCase().includes(q)));
 });
 const count=computed(()=>filtered().length);
 const total=computed(()=>filtered().reduce((sum,o)=>sum+o.amountCents,0));
 return {orders,filter,query,filtered,count,total};
}
```

## 为什么原地修改数组没有可靠通知

signal 默认使用 Object.is 比较更新值。调用 orders().push 或直接修改对象属性既可能绕过 set，又可能保留同一个引用，使依赖不被正确标记。这里使用 readonly 类型阻止常见误操作，并为真正改变的记录创建新对象。如果业务对象含有嵌套数组，则需要在对应层级复制，而不是无意义地复制所有层。

```html
<div>
  <section><p>订单状态：<output data-current-status></output></p><button type="button" data-mark-paid>标记已付款</button></section>
</div>
```

```typescript
function updateStatus(model:ReturnType<typeof createOrdersModel>,id:string,status:OrderStatus){
 model.orders.update(list=>{
  const index=list.findIndex(o=>o.id===id);
  if(index<0||list[index].status===status)return list;
  return list.map((o,i)=>i===index?{...o,status}:o);
 });
}
```

## 用 Set 保存选择身份，而不是保存选中的对象

接口刷新会创建新的订单对象，保存对象引用会让选择状态失效。选择应该基于 id，并在订单删除后清理无效选择。还要区分当前筛选范围的选择和所有页面的选择：用户点击全选时，究竟选择所有查询结果还是仅当前列表，需要由产品规则明确。这里定义为当前可见项。

```html
<div>
  <section><label><input type="checkbox" data-select-all>选择当前结果</label><output data-selection-count></output></section>
</div>
```

```typescript
function createSelection(model:ReturnType<typeof createOrdersModel>){
 const ids=signal<ReadonlySet<string>>(new Set());
 const active=computed(()=>model.filtered().filter(o=>ids().has(o.id)));
 function toggle(id:string){ids.update(old=>{const next=new Set(old);next.has(id)?next.delete(id):next.add(id);return next;});}
 function selectVisible(){ids.update(old=>new Set([...old,...model.filtered().map(o=>o.id)]));}
 function prune(){const valid=new Set(model.orders().map(o=>o.id));ids.update(old=>new Set([...old].filter(id=>valid.has(id))));}
 return {ids,active,toggle,selectVisible,prune};
}
```

## Standalone 组件如何接入模型

模板中调用 signal 的 getter，不需要手动调用 ChangeDetectorRef。使用 @for 时通过稳定 id 跟踪记录，避免列表重排后 DOM 身份错位。筛选输入的类型通过模板引用读取；枚举选择最好使用显式解析函数，不要将任意 HTML value 强制断言为合法业务状态。

```html
<div>
  <section><label>客户名称<input type="search" data-query></label><ul><li>待付款订单</li></ul><output data-sum></output></section>
</div>
```

```typescript
import {Component,ChangeDetectionStrategy} from '@angular/core';
@Component({selector:'orders-page',standalone:true,changeDetection:ChangeDetectionStrategy.OnPush,template:`
 <label>客户 <input #q type="search" (input)="model.query.set(q.value)"></label>
 <p>共 {{model.count()}} 条，合计 {{model.total()/100}} 元</p>
 <button (click)="selection.selectVisible()">选择当前结果</button>
 @for(order of model.filtered();track order.id){
 <label><input type="checkbox" [checked]="selection.ids().has(order.id)" (change)="selection.toggle(order.id)">{{order.customer}}：{{order.status}}</label>
 }@empty{<p>暂无匹配结果</p>}`})
export class OrdersPage {
 readonly model=createOrdersModel();readonly selection=createSelection(this.model);
}
```

## 动态依赖与无关分支的更新

computed 在一次计算中只跟踪实际读取的依赖。如果仅在展开统计时计算昂贵分组，关闭时可以不读取订单数组。再次展开时会读取最新订单，而不是恢复旧结果。此技巧不意味着业务数据可以不受版本约束；它仅减少无需展示时的派生工作。

```html
<div>
  <section><button type="button" data-toggle-stats>展开统计</button><dl data-status-summary></dl></section>
</div>
```

```typescript
function createStatusSummary(model:ReturnType<typeof createOrdersModel>){
 const expanded=signal(false);
 const groups=computed(()=>{
  if(!expanded())return null;
  const counts:Record<OrderStatus,number>={open:0,paid:0,cancelled:0};
  for(const order of model.orders())counts[order.status]++;
  return counts;
 });
 return {expanded,groups};
}
```

## effect 用于外部同步，而非复制计算结果

如果筛选条件需要保存到浏览器本地存储，可以使用 effect 或在用户事件中显式保存。effect 需要 Angular 注入上下文，浏览器存储可能因 SSR、权限或配额而不可用。示例让存储由调用方注入，避免组件在服务端直接访问 window。不要用 effect 将 total 写入另一个 signal，否则重新引入同步与循环问题。

```html
<div>
  <section><p role="status" data-preferences>筛选偏好保存在当前浏览器</p></section>
</div>
```

```typescript
import {effect,Injector} from '@angular/core';
function saveFilter(model:ReturnType<typeof createOrdersModel>,storage:Storage,scope:string,injector:Injector){
 return effect(()=>{
  const filter=model.filter();
  try{storage.setItem(`orders-filter:${scope}`,filter);}catch{/* 偏好写入失败不影响订单 */}
 },{injector});
}
```

## API 刷新时提交统一快照

前端 signal 不会替代 HTTP 校验和并发控制。新订单数据应在校验后一次性 set；接口请求身份检查应由加载层负责，避免旧查询覆盖新范围。下面的纯函数拒绝重复 id 和非法金额，之后才更新模型。若删除记录后仍保留选择 id，必须调用清理操作。

```html
<div>
  <section><button type="button" data-refresh>刷新订单</button><p role="alert" data-load-error></p></section>
</div>
```

```typescript
function replaceOrders(model:ReturnType<typeof createOrdersModel>,selection:ReturnType<typeof createSelection>,next:readonly Order[]){
 const ids=new Set<string>();let sum=0;
 for(const o of next){
  if(!o.id||ids.has(o.id)||!Number.isSafeInteger(o.amountCents)||o.amountCents<0)throw new Error('订单数据非法');
  if(!['open','paid','cancelled'].includes(o.status)||typeof o.customer!=='string')throw new Error('订单字段非法');
  sum+=o.amountCents;if(!Number.isSafeInteger(sum))throw new Error('金额合计溢出');ids.add(o.id);
 }
 model.orders.set(next.map(o=>({...o})));selection.prune();
}
```

## 用纯模型测试验证计算不变量

模型中的 signal 和 computed 可以在不挂载模板的情况下测试。改变筛选后检查数量、金额和选择范围；改变单条状态后应同步反映在列表中；刷新为新对象后仍按 id 选择。测试不需要依赖 effect 的具体调度顺序，因为这些计算没有异步外部副作用。

```html
<div>
  <section><h3>状态模型测试</h3><ol><li>筛选状态变化</li><li>合计金额重新计算</li><li>已删除选择清理</li></ol></section>
</div>
```

```typescript
it('updates derived totals and stable selection',()=>{
 const m=createOrdersModel([{id:'a',status:'open',amountCents:100,customer:'A'},{id:'b',status:'paid',amountCents:250,customer:'B'}]);
 const s=createSelection(m);m.filter.set('open');s.selectVisible();
 expect(m.total()).toBe(100);updateStatus(m,'a','paid');expect(m.count()).toBe(0);
 m.filter.set('all');expect(s.active()[0].id).toBe('a');
 replaceOrders(m,s,[{id:'b',status:'paid',amountCents:250,customer:'B'}]);expect(s.ids().size).toBe(0);
});
```

## 何时拆分为多个特性模型

当分页、远程过滤和权限加入后，不应将所有数据塞进一个巨大的 signal 对象。以订单查询范围、选择和编辑事务为边界拆分模型，明确哪些字段由服务端负责，哪些只是当前界面派生。对于远程分页，当前页的本地合计不代表整个查询的总额，必须显示清楚范围。最终验收标准是任意状态变更后所有派生展示来自一致的事实，而不是手工维护多个副本。

```html
<div>
  <dl><dt>统计范围</dt><dd>当前页</dd><dt>服务端总数</dt><dd data-server-total></dd><dt>已选当前页</dt><dd data-visible-selection></dd></dl>
</div>
```

```typescript
interface OrderPage {items:readonly Order[];totalCount:number;nextCursor:string|null;}
function scopeSummary(page:OrderPage){return {visible:page.items.length,overall:page.totalCount};}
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

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<!-- publisher:github-format=3 -->
