# JavaScript Async Generator 游标分页实战：按需拉取、取消与重复游标保护

导出订单、构建批量预览或跨页扫描记录时，常见实现是在一个 while 循环里不断 fetch，并将所有数据追加到数组。用户只需要前几十条时仍可能下载全部页面，接口返回异常游标时还会无限请求。本文使用异步生成器封装 cursor pagination，支持按需消费、取消、重复游标检测和有限内存处理。服务端需提供稳定的游标契约与记录顺序。

## 区分页码分页与游标分页

游标通常是不透明字符串，客户端不应解析内部偏移或自行加一。下一页 cursor 由服务器返回，null 表示没有下一页。查询条件、租户或排序变化后，旧游标不能直接复用。对于动态列表，服务器还需明确快照或排序语义，否则分页期间新增和删除可能产生重复或漏项。

```html
<div>
  <section><h2>批量读取订单</h2><label>状态<select name="status"><option value="paid">已付款</option><option value="open">待处理</option></select></label><button type="button" data-scan>开始读取</button></section>
</div>
```

```typescript
type Cursor=string|null;
interface Order {id:string;amountCents:number;}
interface OrderPage {items:Order[];nextCursor:Cursor;}
interface Query {status:'paid'|'open';limit:number;}
```

## 将单页 HTTP 请求封装成可注入函数

生成器只管理遍历，不应直接绑定某个 UI。单页函数接收不可变查询、cursor 与 AbortSignal，负责 URL 编码、HTTP 状态和 JSON 契约。这里 limit 由调用方配置，服务端仍需要限制最大允许页长。返回 items 必须经过验证，避免把错误响应的对象当成空页而提前结束。

```html
<div>
  <section><h3>当前请求</h3><output data-cursor></output><output data-page-size></output><p role="alert" data-request-error></p></section>
</div>
```

```typescript
function parseOrderPage(data:unknown):OrderPage{
 if(!data||typeof data!=='object')throw new Error('分页响应无效');const p=data as Record<string,unknown>;
 if(!Array.isArray(p.items)||!(p.nextCursor===null||typeof p.nextCursor==='string')||p.nextCursor==='')throw new Error('分页字段无效');
 const items=p.items.map(x=>{if(typeof x?.id!=='string'||!Number.isSafeInteger(x.amountCents)||x.amountCents<0)throw new Error('订单字段无效');return {id:x.id,amountCents:x.amountCents};});return {items,nextCursor:p.nextCursor};
}
async function readPage(query:Query,cursor:Cursor,signal:AbortSignal){const params=new URLSearchParams({status:query.status,limit:String(query.limit)});if(cursor!==null)params.set('cursor',cursor);const response=await fetch('/api/orders?'+params,{signal});if(!response.ok)throw new Error(`HTTP ${response.status}`);return parseOrderPage(await response.json());}
```

## 用 async generator 保持天然的背压

async generator 在消费方调用 next 时推进，执行到 yield 后暂停。若按页 yield，消费者完成当前页的处理后才请求下一页，不会预先拉取所有数据。这样可以控制网络与内存占用，但不等于自动并行预取。本文选择串行是为了严格按服务端 cursor 顺序读取，并让错误恢复相对简单。

```html
<div>
  <section><p role="status" data-page-state>等待下一页</p><output data-pages-loaded></output></section>
</div>
```

```typescript
type PageLoader=(query:Query,cursor:Cursor,signal:AbortSignal)=>Promise<OrderPage>;
export async function* orderPages(query:Query,load:PageLoader,signal:AbortSignal,maxPages:number):AsyncGenerator<OrderPage>{
 if(!Number.isInteger(query.limit)||query.limit<1||!Number.isInteger(maxPages)||maxPages<1)throw new Error('分页限制无效');
 const frozen={...query};let cursor:Cursor=null;const seen=new Set<string>();
 for(let i=0;i<maxPages;i++){
  if(signal.aborted)throw signal.reason;const page=await load(frozen,cursor,signal);if(signal.aborted)throw signal.reason;
  const next=page.nextCursor;if(next!==null){if(seen.has(next))throw new Error('服务器返回重复游标');seen.add(next);}
  yield page;if(next===null)return;cursor=next;
 }
 throw new Error('达到最大分页次数，结果尚未完整');
}
```

## 在消费端按需读取并提前停止

for await...of 允许使用 break 提前结束生成器，适合只需要前 N 条匹配记录的预览。因为生成器只在需要时请求下一页，break 后不会继续下载后续页面。注意一整页已经被请求，即使只使用其中部分；服务端 limit 应与场景匹配。直接 break 时没有新的在途请求，若其他界面主动取消当前 await，则还需要 AbortSignal。

```html
<div>
  <section><h3>前若干条预览</h3><ol data-preview></ol><output data-preview-count></output></section>
</div>
```

```typescript
async function preview(query:Query,signal:AbortSignal,count:number){if(!Number.isInteger(count)||count<0)throw new Error('预览数量无效');const items:Order[]=[];if(count===0)return items;for await(const page of orderPages(query,readPage,signal,1000)){for(const item of page.items){items.push(item);if(items.length>=count)return items;}}return items;}
```

## 聚合统计不需要保留所有记录对象

若目标只是计算订单数量和金额，可以处理每一页后释放页面数组。累计金额使用 BigInt，避免多页加总超过安全整数。是否对重复订单去重必须依据服务端契约：下面假设游标提供一致快照，所有记录唯一。若服务端不提供保证，可用 id 集合检测重复，但其内存随记录数增长，仍无法弥补漏项。

```html
<div>
  <section><dl><dt>已读取记录</dt><dd data-count></dd><dt>累计金额（分）</dt><dd data-sum></dd></dl><progress data-progress></progress></section>
</div>
```

```typescript
async function aggregate(query:Query,signal:AbortSignal,onProgress:(state:{count:number;sum:bigint})=>void){let count=0,sum=0n;for await(const page of orderPages(query,readPage,signal,1000)){for(const item of page.items){count++;sum+=BigInt(item.amountCents);}onProgress({count,sum});}return {count,sum};}
```

## UI 切换查询时使旧任务立即失效

用户可能在扫描过程中切换订单状态。旧任务应取消，同时设置新的任务身份，以防某些自定义 loader 忽略 signal。下面的控制器保存当前运行代数，并在进度和最终结果回调前检查。取消不意味着已经处理的部分被自动清理，因此界面应该区分取消后的部分统计和完整统计。

```html
<div>
  <section><button type="button" data-start>扫描订单</button><button type="button" data-cancel>停止扫描</button><p role="status" data-state></p></section>
</div>
```

```typescript
function createScanner(report:(message:string,value?:{count:number;sum:bigint})=>void){let run=0,controller:AbortController|null=null;
 function cancel(){++run;controller?.abort();controller=null;report('已取消，当前结果不完整');}
 async function start(query:Query){const token=++run;controller?.abort();const owner=new AbortController();controller=owner;report('扫描中');
  try{const result=await aggregate(query,owner.signal,value=>{if(token===run&&!owner.signal.aborted)report('扫描中',value);});if(token===run)report('扫描完成',result);}
  catch(error){if(token===run&&!owner.signal.aborted)report(error instanceof Error?error.message:'扫描失败');}
  finally{if(token===run)controller=null;}
 }
 return {start,cancel};
}
```

## 空页不能直接等同于遍历结束

某些服务端分页过滤会返回 items=[] 但仍提供 nextCursor。这种情况应该继续读取，直到 nextCursor 为 null，或触发保护上限。重复游标和总页数限制用于防止服务端错误产生无界循环；达到限制必须明确报告不完整，而不是把部分结果当成全量统计。若服务端能够提供总数，只能用于辅助进度展示，仍以 cursor 终止协议为准。

```html
<div>
  <section><p role="status" data-empty-page>当前页无记录，继续检查后续游标。</p><output data-pages></output></section>
</div>
```

```typescript
function pageSummary(page:OrderPage){return {records:page.items.length,finished:page.nextCursor===null};}
```

## 对临时失败使用有限重试而非重启整次遍历

如果只读请求允许重试，应重试当前 cursor，而不是无条件从第一页开始。这里将重试范围限制为调用方判断的临时错误，等待函数需要支持取消；不应对身份失效、非法 cursor 或响应契约错误盲目重试。真正的服务端游标可能有有效期，超过有效期需重新建立一致快照，而非跳过错误页。

```html
<div>
  <section><p role="status" data-retry-state>读取暂时失败</p><button type="button" data-restart>重新开始</button></section>
</div>
```

```typescript
function retryLoader(load:PageLoader,transient:(e:unknown)=>boolean,wait:(attempt:number,signal:AbortSignal)=>Promise<void>):PageLoader{return async(query,cursor,signal)=>{for(let attempt=0;;attempt++){if(signal.aborted)throw signal.reason;try{return await load(query,cursor,signal);}catch(error){if(signal.aborted||attempt>=2||!transient(error))throw error;await wait(attempt+1,signal);}}};}
```

## 用假 loader 验证背压与终止条件

测试可让第一页返回一个 cursor，第二页返回 null，并记录每次调用的游标。生成器创建时不会立即执行请求，首次 next 才读取第一页；只消费一页后 return，不应调用第二页。另一个测试让接口不断返回同一个 cursor，确认生成器拒绝而非无限循环。以下测试在支持顶层 await 的模块中执行。

```html
<div>
  <section><h3>分页验收</h3><ol><li>按需请求下一页</li><li>提前停止不继续下载</li><li>重复游标报告错误</li></ol></section>
</div>
```

```typescript
const calls:Cursor[]=[];const fake:PageLoader=async(_q,c)=>{calls.push(c);return {items:[{id:'a',amountCents:100}],nextCursor:c===null?'next':null};};
const iterator=orderPages({status:'paid',limit:10},fake,new AbortController().signal,5);
console.assert(calls.length===0);await iterator.next();console.assert(JSON.stringify(calls)==='[null]');await iterator.return(undefined);console.assert(Number(calls.length)===1);
```

## 选择完整统计、预览或服务端导出的边界

异步生成器非常适合串行遍历和有界消费，但不能自动使任意大型导出适合浏览器。如果记录量很大、查询需要跨分钟快照、导出需审计或生成复杂文件，服务端任务更可靠。前端扫描时应设置最大页数、请求超时与取消行为，并显示数据是否完整。通过统一 loader 和 generator，可以复用游标协议，而无需每个功能复制一套不一致的 while 循环。

```html
<div>
  <dl><dt>预览模式</dt><dd>达到数量后结束</dd><dt>统计模式</dt><dd>遍历至终止游标</dd><dt>取消状态</dt><dd>结果不完整</dd></dl>
</div>
```

```typescript
function displayAggregate(value:{count:number;sum:bigint},complete:boolean){return {count:value.count,totalCents:value.sum.toString(),label:complete?'完整统计':'部分统计'};}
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

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<!-- publisher:github-format=3 -->
