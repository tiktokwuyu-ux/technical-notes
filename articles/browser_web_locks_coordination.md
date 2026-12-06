# Web Locks API 多标签页互斥实战：共享草稿写入与并发一致性

同一用户可能在两个浏览器标签页同时编辑本地工作记录。若两页都先读取一个 localStorage JSON，再各自增加条目并写回，最后一次写入会覆盖另一个标签页的修改。BroadcastChannel 只能通知变化，不能直接提供互斥。本文针对支持 Web Locks API 的安全上下文，构建同源标签页协作的草稿追加操作，并明确不支持该 API 时的处理边界。服务端写入仍需要服务端事务。

## 重现读取、修改、写回之间的竞争

两个标签页分别读取版本为 5 的草稿集合，各自增加一个记录，然后保存版本 6。因为两次写入基于同一旧快照，最终只剩其中一条新增记录。localStorage 单次 setItem 的成功不代表读取加修改构成原子事务。将本地消息事件作为变化通知也不能修复已经发生的丢失更新。

```html
<div>
  <section><h2>本地工作草稿</h2><label>记录<textarea name="note"></textarea></label><button type="button" data-add>增加记录</button><ol data-drafts></ol></section>
</div>
```

```typescript
interface Draft {id:string;note:string;createdAt:number;}
interface DraftBook {revision:number;items:Draft[];}
```

## 为锁和存储建立一致的账户作用域

Web Locks 的协调范围不是互联网全局，而是支持该机制的相应浏览器存储范围。锁名称是协作协议，不是权限凭证。多个功能如果修改同一个草稿 key，就必须使用同一把锁；不同账户则应使用不同名称，避免无意义地互相阻塞。账户标识来自可信会话，不由用户任意输入决定。

```html
<div>
  <section><h3>当前工作区</h3><output data-account></output><output data-revision></output></section>
</div>
```

```typescript
function namespace(accountId:string){if(!accountId)throw new Error('缺少账户范围');const suffix=encodeURIComponent(accountId);return {key:`draftbook:v1:${suffix}`,lock:`draftbook:v1:${suffix}`};}
```

## 只在持锁回调中读取最新数据

navigator.locks.request 默认请求 exclusive 锁，回调完成或其 Promise settle 后释放锁。不能在申请锁之前读取旧快照，再将旧值带入回调。读取、校验、修改、写回必须位于同一临界区。这里使用本地存储作为演示，并限制集合规模以防无界增长；实际更复杂的数据可直接使用 IndexedDB 事务。

```html
<div>
  <section><p role="status" data-lock-state>等待保存</p><output data-pending></output></section>
</div>
```

```typescript
function readBook(storage:Storage,key:string):DraftBook{
 const raw=storage.getItem(key);if(raw===null)return {revision:0,items:[]};const data=JSON.parse(raw);
 if(!Number.isSafeInteger(data?.revision)||data.revision<0||!Array.isArray(data.items)||!data.items.every((x:Draft)=>typeof x?.id==='string'&&typeof x.note==='string'&&Number.isFinite(x.createdAt)))throw new Error('本地草稿格式损坏');
 if(new Set(data.items.map((x:Draft)=>x.id)).size!==data.items.length)throw new Error('草稿编号重复');return data;
}
```

## 通过可重试的操作 ID 防止重复追加

用户可能因为页面反馈不及时重复点击。为一次明确的添加意图创建 id，若保存结果未知，后续重试沿用该 id。持锁时先检查该 id 是否已经存在，避免重复写入。容量上限与文本长度限制应在存储边界执行，不能只依赖输入框 maxlength。存储错误要向调用者返回，而不是吞掉失败并更新 UI。

```html
<div>
  <form><label>工作记录<textarea maxlength="2000" name="draft"></textarea></label><button>保存草稿</button><p role="alert" data-error></p></form>
</div>
```

```typescript
function createDraft(note:string):Draft{const value=note.trim();if(!value||value.length>2000)throw new Error('记录长度不合法');return {id:crypto.randomUUID(),note:value,createdAt:Date.now()};}
async function appendDraft(accountId:string,draft:Draft,options:{capacity:number;signal?:AbortSignal;storage?:Storage}){
 if(!navigator.locks)throw new Error('当前环境不支持多标签互斥');
 if(!draft.id||!draft.note.trim()||draft.note.length>2000||!Number.isFinite(draft.createdAt)||!Number.isSafeInteger(options.capacity)||options.capacity<1)throw new Error('草稿参数无效');
 const {key,lock}=namespace(accountId);const storage=options.storage??localStorage;
 return navigator.locks.request(lock,{mode:'exclusive',signal:options.signal},()=>{
  const current=readBook(storage,key);if(current.items.some(x=>x.id===draft.id))return current;
  if(current.items.length>=options.capacity||current.revision===Number.MAX_SAFE_INTEGER)throw new Error('草稿容量或版本已达上限');
  const next={revision:current.revision+1,items:[...current.items,{...draft}]};storage.setItem(key,JSON.stringify(next));return next;
 });
}
```

## 等待锁可以取消，但已获得的锁不同

AbortSignal 适合取消尚未取得锁的请求。已进入回调后，不应假设 controller.abort 会强制中断任意 JavaScript 逻辑或自动撤销已经写入的数据。本文临界区只执行同步本地存储操作，保持短小；如果需要异步工作，则在回调中主动检查取消状态，并设计提交点。不要持锁等待用户确认，否则其他标签页可能长期无法保存。

```html
<div>
  <section><p role="status" data-waiting>正在等待其他标签页保存</p><button type="button" data-cancel>取消等待</button></section>
</div>
```

```typescript
function acquireForDraft(accountId:string,draft:Draft,capacity:number){const controller=new AbortController();const result=appendDraft(accountId,draft,{capacity,signal:controller.signal});return {result,cancel:()=>controller.abort()};}
```

## 锁之外的消息只负责通知其他页面刷新

成功写回后，可以通过 storage 事件通知其他同源标签页，也可以额外发送 BroadcastChannel 失效消息。通知不应包含未经校验的完整状态，更不能在收到消息时将其直接覆盖本地持久化结果。发送者通常不会收到自己触发的 storage 事件，因此应直接渲染保存返回的最新快照。这里使用 storage 事件，并在重新聚焦时补读。

```html
<div>
  <section><h3>其他页面更新</h3><p role="status" data-sync></p><ul data-list></ul></section>
</div>
```

```typescript
function watchBook(accountId:string,render:(book:DraftBook)=>void,onError:(error:unknown)=>void){const {key}=namespace(accountId);const life=new AbortController();const refresh=()=>{try{render(readBook(localStorage,key));}catch(e){onError(e);}};window.addEventListener('storage',e=>{if(e.storageArea===localStorage&&(e.key===key||e.key===null))refresh();},{signal:life.signal});window.addEventListener('focus',refresh,{signal:life.signal});refresh();return ()=>life.abort();}
```

## 立即尝试获取锁用于非阻塞辅助操作

某些操作不必排队，例如在后台刷新本地索引时，如果另一页面已经处理，就可以跳过。ifAvailable:true 会在锁不可获得时将 null 传给回调，而不是等待。不要将它用于必须保存的用户意图，否则忙碌时可能丢弃修改。以下示例只做可跳过的草稿计数检查。

```html
<div>
  <section><button type="button" data-check>检查当前草稿数</button><output data-check-result></output></section>
</div>
```

```typescript
async function tryInspect(accountId:string){const {key,lock}=namespace(accountId);return navigator.locks.request(lock,{ifAvailable:true},held=>held?{kind:'ready' as const,count:readBook(localStorage,key).items.length}:{kind:'busy' as const});}
```

## 不支持 Web Locks 时不要伪造互斥保证

功能检测失败时，不能退化为一个基于 localStorage 标志位的简单自旋锁并声称有原子性。两个标签页仍可能同时认为锁空闲。可选方案是将数据迁移到 IndexedDB 的读写事务，或者明确限制功能为单标签页并由服务端解决冲突。下面展示能力判断，让界面能够显示准确的功能状态，而不是静默执行不安全写入。

```html
<div>
  <section><p role="alert" data-capability>当前浏览器不支持多标签草稿互斥。</p><button type="button" data-alternate>使用其他保存方式</button></section>
</div>
```

```typescript
function storageCapability(){return typeof navigator!=='undefined'&&typeof navigator.locks?.request==='function'?'web-locks':'requires-alternative';}
```

## 用两个真实标签页验证并发结果

单个函数顺序执行两次无法证明跨页面协调。测试应在同一浏览器 context、同一源的两个 Page 中同时提交不同草稿，然后读取最终快照，检查两个 ID 都存在。再故意持锁并取消第二个等待请求，确认取消没有修改数据。Playwright 测试应等待真实保存完成提示，而不是依赖固定 sleep。

```html
<div>
  <section><h3>并发验收</h3><ol><li>两个标签同时追加</li><li>两个记录都存在</li><li>取消等待不产生记录</li></ol></section>
</div>
```

```typescript
import {expect,type Page} from '@playwright/test';
async function assertBothDrafts(a:Page,b:Page){await Promise.all([a.getByRole('textbox').fill('来自 A'),b.getByRole('textbox').fill('来自 B')]);await Promise.all([a.getByRole('button',{name:'保存草稿'}).click(),b.getByRole('button',{name:'保存草稿'}).click()]);await expect(a.getByText('来自 A',{exact:true})).toBeVisible();await expect(a.getByText('来自 B',{exact:true})).toBeVisible();}
```

## 临界区最小化并明确服务端边界

Web Locks 只协调遵守同一命名协议的上下文，其他脚本直接写入同一 storage key 仍可能破坏一致性。不同浏览器、设备和账户会话之间也不共享这把锁。服务端同步草稿时仍需版本、权限和幂等规则。将本地互斥、持久化和通知分别设计，可以在浏览器内防止丢失更新，同时避免把客户端锁误认为服务端数据库事务。

```html
<div>
  <dl><dt>互斥范围</dt><dd>协作的同源浏览器上下文</dd><dt>存储</dt><dd>受限本地草稿</dd><dt>跨设备冲突</dt><dd>服务端解决</dd></dl>
</div>
```

```typescript
function isAbort(error:unknown){return error instanceof DOMException&&error.name==='AbortError';}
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

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<!-- publisher:github-format=3 -->
