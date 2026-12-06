# 前端 POST 请求失败后能否重试：幂等键、未知结果与版本冲突实战

审批提交、创建订单和保存配置等写入请求，可能在服务器成功处理后因为断网而未收到响应。如果前端简单将 catch 视为失败，并用新的请求身份重试，可能导致重复创建或重复执行。本文以创建内部工单为例，设计前端提交意图与服务端幂等协议的协作方式，明确网络错误、确定失败和业务冲突的区别。示例假设服务端已实现持久幂等键及查询提交状态的接口，不声称客户端单独能够实现数据库幂等。

## 将一次用户意图与一次 HTTP 尝试区分开

用户填写工单并点击提交，形成一个业务意图；超时后的重复 HTTP 请求属于同一意图。若用户修改表单内容并决定新建另一工单，则是新意图。请求身份应在第一次提交前生成，并与不可变的请求快照绑定。不能在每次 fetch 内部调用 randomUUID，否则服务端无法识别重复尝试。

```html
<div>
  <form><label>工单标题<input name="title" required></label><label>描述<textarea name="description" required></textarea></label><button>创建工单</button><p role="status" data-status></p></form>
</div>
```

```typescript
interface TicketInput {title:string;description:string;}
interface TicketCommand {requestId:string;payload:TicketInput;}
function createCommand(input:TicketInput):TicketCommand{const title=input.title.trim(),description=input.description.trim();if(!title||!description||title.length>120||description.length>10000)throw new Error('工单内容无效');return {requestId:crypto.randomUUID(),payload:{title,description}};}
```

## 服务端幂等协议必须先定义清楚

示例接口接受 Idempotency-Key，并按账户与操作类型联合建立唯一约束。相同键和相同内容重复请求时，返回首次已确认结果；相同键但不同内容时拒绝，避免无意复用旧身份。服务端应在业务写入与幂等记录之间建立可靠事务边界。仅将 key 存在进程内 Map 无法覆盖多实例、重启或并发请求。客户端需要知道幂等记录的有效期和状态查询方式。

```html
<div>
  <section><h3>提交身份</h3><code data-command-id></code><p>同一操作的重试沿用该标识。</p></section>
</div>
```

```typescript
type Receipt={requestId:string;ticketId:string;revision:number;};
type Outcome={kind:'confirmed';receipt:Receipt}|{kind:'rejected';reason:string}|{kind:'conflict';reason:string}|{kind:'unknown';reason:string};
```

## 明确 HTTP 状态与业务状态的映射

fetch 遇到 400 或 500 通常不会自动 reject；只有网络失败、取消等情况才走 Promise rejection。即便服务器返回 500，也不能总是断言事务未执行。本文约定服务端 400/422 明确表示未写入，409 表示内容或版本冲突，401/403 代表认证授权拒绝；其他无法确认的响应统一进入未知状态。真实项目必须以实际接口契约为准，不可把状态码当成任意后端通用业务承诺。

```html
<div>
  <section><p role="alert" data-reject-reason></p><button type="button" data-check>查询提交状态</button><button type="button" data-retry>重试原操作</button></section>
</div>
```

```typescript
function parseReceipt(raw:unknown,key:string):Receipt{if(!raw||typeof raw!=='object')throw new Error('确认响应无效');const p=raw as Record<string,unknown>;if(p.requestId!==key||typeof p.ticketId!=='string'||typeof p.revision!=='number'||!Number.isSafeInteger(p.revision)||p.revision<0)throw new Error('确认字段无效');return {requestId:key,ticketId:p.ticketId,revision:p.revision};}
async function sendCommand(command:TicketCommand,signal:AbortSignal):Promise<Outcome>{
 try{const response=await fetch('/api/tickets',{method:'POST',headers:{'Content-Type':'application/json','Idempotency-Key':command.requestId},body:JSON.stringify(command.payload),signal});
 if(response.status===200||response.status===201)return {kind:'confirmed',receipt:parseReceipt(await response.json(),command.requestId)};
 if([400,401,403,422].includes(response.status))return {kind:'rejected',reason:`服务器明确拒绝：${response.status}`};
 if(response.status===409)return {kind:'conflict',reason:'提交内容或版本冲突'};
 return {kind:'unknown',reason:`尚不能确认：HTTP ${response.status}`};}catch{return {kind:'unknown',reason:'连接中断、取消或确认数据无效'};}
}
```

## 将超时视作停止等待而不是撤销事务

AbortController 可以尝试中止客户端请求与响应读取，但无法保证服务器已经执行的数据库事务回滚。请求超时后应保留 command，展示未确认状态，并允许查询或安全重试。下面的 timeout helper 合并调用方 signal 与本次等待期限，清除定时器和监听器以避免泄漏。请求超时参数应根据后端接口约定配置。

```html
<div>
  <section><p role="status" data-wait-state>等待服务器确认</p><button type="button" data-stop-wait>停止等待</button></section>
</div>
```

```typescript
async function withDeadline(command:TicketCommand,parent:AbortSignal,ms:number){const controller=new AbortController();const abort=()=>controller.abort(parent.reason);if(parent.aborted)abort();else parent.addEventListener('abort',abort,{once:true});const timer=setTimeout(()=>controller.abort(new DOMException('等待超时','TimeoutError')),ms);try{return await sendCommand(command,controller.signal);}finally{clearTimeout(timer);parent.removeEventListener('abort',abort);}}
```

## 建立可以恢复的提交状态机

表单控制器持有一份未确认 command，提交按钮不会在已有未知结果时创建另一份请求。用户修改内容时可以保留新编辑，但在旧意图未确认前应明确展示两者不同。下面只允许一个当前提交意图，并通过 busy 防止同时进行查询与重试。最终状态确认或明确拒绝后才释放原 command；冲突需要先处理，不自动重试。

```html
<div>
  <section data-ticket-panel><p role="status" data-submit-status></p><output data-request-id></output><button type="button" data-lookup>查询结果</button><button type="button" data-retry-command>重试原提交</button></section>
</div>
```

```typescript
function createSubmitter(send:(c:TicketCommand,s:AbortSignal)=>Promise<Outcome>,lookup:(id:string,s:AbortSignal)=>Promise<Outcome>,render:(outcome:Outcome,command:TicketCommand)=>void){
 let current:TicketCommand|null=null,busy=false,closed=false,blockedByConflict=false,controller:AbortController|null=null;
 async function run(mode:'send'|'lookup'){
  if(busy||closed||!current||(mode==='send'&&blockedByConflict))return;const command=current;busy=true;const owner=new AbortController();controller=owner;
  let result:Outcome;try{result=mode==='send'?await send(command,owner.signal):await lookup(command.requestId,owner.signal);}catch{result={kind:'unknown',reason:'查询或提交结果未确认'};}finally{busy=false;controller=null;}
  if(closed||current!==command)return;if(result.kind==='conflict')blockedByConflict=true;if(result.kind==='confirmed'||result.kind==='rejected'){current=null;blockedByConflict=false;}render(result,command);
 }
 function begin(input:TicketInput){if(busy||current||closed)throw new Error('请先处理已有提交');current=createCommand(input);return run('send');}
 return {begin,retry:()=>run('send'),check:()=>run('lookup'),stopWaiting:()=>controller?.abort(),pending:()=>current?{requestId:current.requestId,payload:{...current.payload}}:null,dispose(){closed=true;controller?.abort();}};
}
```

此控制器故意不提供自动丢弃未知结果的按钮。冲突恢复应由应用先读取原操作状态，再根据服务器规则关闭旧意图或继续处理。

## 状态查询接口应返回可解释的结果

服务端可以提供按 requestId 查询提交状态的读取接口，且必须检查该标识属于当前账户。404 可能意味着记录不存在，也可能意味着请求尚未到达、幂等记录过期或权限隐藏；不能自动将其解释为从未执行。本文将 404 当作未知状态。以下约定服务器响应包含 state 和已确认 receipt，处理中则继续等待。

```html
<div>
  <section><h3>服务器处理结果</h3><p role="status" data-lookup-state></p><a data-ticket-link hidden>打开已创建工单</a></section>
</div>
```

```typescript
async function lookupCommand(id:string,signal:AbortSignal):Promise<Outcome>{const res=await fetch(`/api/ticket-requests/${encodeURIComponent(id)}`,{signal,cache:'no-store'});if(!res.ok)return {kind:'unknown',reason:'暂时无法确认服务器记录'};const data=await res.json();if(data?.state==='confirmed')return {kind:'confirmed',receipt:parseReceipt(data.receipt,id)};if(data?.state==='rejected')return {kind:'rejected',reason:'服务器记录为拒绝'};return {kind:'unknown',reason:'仍在处理或无法确认'};}
```

## 版本冲突与重复意图不是同一个问题

编辑现有工单时，可以将服务端强 ETag 放入 If-Match，服务器在表示已变化时返回 412。这用于并发版本控制，而 Idempotency-Key 用于重复尝试识别。两者可以同时使用。冲突后应显示当前服务器版本和用户草稿，用户确认合并后再创建新意图。不能将旧版本请求反复重试直到覆盖其他人的修改。

```html
<div>
  <section><h3>版本冲突</h3><p>服务器工单已被其他操作修改。</p><button type="button" data-reload>读取最新版本</button><button type="button" data-merge>检查并合并</button></section>
</div>
```

```typescript
function editHeaders(commandId:string,strongEtag:string){if(!strongEtag||strongEtag.startsWith('W/'))throw new Error('编辑要求服务器提供强验证器');return {'Content-Type':'application/json','Idempotency-Key':commandId,'If-Match':strongEtag};}
```

## 页面关闭后的恢复需要持久化协议

如果刷新页面后丢失 requestId，旧未知意图就无法直接查询。可以在账户级的待确认任务存储中记录最小必要标识、创建时间和操作类型，避免将敏感工单正文长期放入 localStorage。若要求页面刷新后重试原始内容，必须通过经授权的服务端草稿或明确安全的本地存储实现。以下恢复记录只适合查询状态，不足以重新提交原始请求。

```html
<div>
  <section><h3>待确认操作</h3><ol data-pending-requests></ol><p>重新打开页面时检查未确认记录。</p></section>
</div>
```

```typescript
interface RecoveryRef {accountId:string;requestId:string;operation:'create-ticket';createdAt:number;}
function recoveryRef(accountId:string,command:TicketCommand):RecoveryRef{return {accountId,requestId:command.requestId,operation:'create-ticket',createdAt:Date.now()};}
```

## 测试服务器已提交但客户端未收到响应

最关键的集成测试是让服务器第一次请求完成写入后关闭连接，客户端得到未知结果，再用相同键发送同一快照。断言数据库只新增一条工单，并且第二次响应返回同一 ticketId。以下纯前端测试使用假服务模拟这项契约，仅能验证控制器不会生成新 key；真实幂等必须另外验证服务器事务及多实例竞争。

```html
<div>
  <section><h3>幂等验收</h3><ol><li>第一次响应丢失</li><li>使用原键重试</li><li>同一工单编号得到确认</li></ol></section>
</div>
```

```typescript
async function assertRetryIdentity(){const keys:string[]=[];const states:Outcome[]=[];const submitter=createSubmitter(async c=>{keys.push(c.requestId);return keys.length===1?{kind:'unknown',reason:'模拟断线'}:{kind:'confirmed',receipt:{requestId:c.requestId,ticketId:'ticket-1',revision:1}};},async()=>({kind:'unknown',reason:'尚未确认'}),result=>states.push(result));await submitter.begin({title:'网络故障',description:'检查连接'});await submitter.retry();console.assert(keys.length===2&&keys[0]===keys[1]&&states[1].kind==='confirmed'&&submitter.pending()===null);}
```

## 以可确认结果为写入交互的验收标准

网络错误之后保留意图标识、允许查询、只在幂等窗口内重试、冲突时人工检查，是可靠前端写入的重要原则。不要无限自动重试创建、支付或发布操作；服务端幂等期限到期后必须先通过业务记录核对。用户应该能够看出已确认、明确拒绝与结果未知的差异，而不是只有成功和失败两种含混提示。

```html
<div>
  <dl><dt>已确认</dt><dd>服务端返回工单身份</dd><dt>明确拒绝</dt><dd>按接口协议未提交</dd><dt>结果未知</dt><dd>保留操作标识并查询</dd></dl>
</div>
```

```typescript
function canOfferRetry(outcome:Outcome,withinIdempotencyWindow:boolean){return outcome.kind==='unknown'&&withinIdempotencyWindow;}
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

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<!-- publisher:github-format=3 -->
