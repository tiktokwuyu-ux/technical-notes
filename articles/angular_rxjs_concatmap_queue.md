# Angular RxJS 串行保存队列实战：concatMap、失败重试与组件销毁

批量录入工具允许用户逐条提交数据，服务端要求按接收顺序处理，并且每次保存可能产生新的版本。若将点击事件直接映射为并行 HTTP 请求，后发请求可能先到达。本文采用 Angular HttpClient 与 RxJS 7 的 concatMap 建立可观察的保存队列，假设服务端提供幂等请求标识并返回提交结果，重点讨论队列积压和未知结果。

## 明确哪些操作需要保持顺序

顺序要求来自业务契约而不是框架。独立文件上传可并行，但同一审批记录的多次修改需要考虑版本冲突。concatMap 保证当前订阅内部的 inner Observable 依次订阅；只有前一个完成，才开始下一个。它不能保证另一个标签页的请求也遵守此顺序，因此服务端仍需要并发控制。

```html
<div>
  <section><h2>待保存记录</h2><ol data-queue></ol><output data-pending-count></output></section>
</div>
```

```typescript
interface SaveJob {requestId:string;recordId:string;note:string;}
interface SaveReceipt {requestId:string;recordId:string;revision:number;}
type JobResult={kind:'saved';job:SaveJob;receipt:SaveReceipt}|{kind:'failed';job:SaveJob;error:unknown};
```

## 创建不可变的提交快照

如果队列保存的是表单对象的引用，等待期间的编辑会改变尚未提交的数据。入队时应从当前表单提取必要字段，规范化输入并生成唯一请求标识。再次点击提交若代表新意图，就产生新标识；失败重试同一任务时则必须保留原标识。不要从按钮上的文本推断请求内容。

```html
<div>
  <form><label>审核说明<textarea name="note"></textarea></label><button>加入保存队列</button></form>
</div>
```

```typescript
function makeJob(recordId:string,note:string):SaveJob {
 const value=note.trim();
 if(!recordId||!value)throw new Error('记录与说明不能为空');
 return {requestId:crypto.randomUUID(),recordId,note:value};
}
```

## 将 HTTP 请求延迟到实际出队时

HttpClient 返回冷 Observable，订阅时发送请求。用 defer 可以把可能抛出的同步逻辑也纳入错误通道。这里将 idempotency key 作为应用协议，服务端必须实际按该标识去重；仅客户端设置一个 Header 不会自动获得幂等能力。请求标识与账号身份还应由服务器联合校验。

```html
<div>
  <section><h3>当前提交</h3><output data-request-id></output><p role="status" data-network-state></p></section>
</div>
```

```typescript
import {HttpClient} from '@angular/common/http';
import {defer} from 'rxjs';
function postJob(http:HttpClient,job:SaveJob){
 return defer(()=>http.post<SaveReceipt>('/api/reviews',{
   recordId:job.recordId,note:job.note
 },{headers:{'Idempotency-Key':job.requestId}}));
}
```

## catchError 应该放在哪一层

若在 concatMap 外层捕获错误后返回 EMPTY，整个队列可能完成，后续任务不再处理。对每个 inner Observable 捕获并映射为失败结果，可以让不相干的下一条记录继续提交。若任务之间有强依赖关系，例如后一条必须引用前一条返回的 revision，则不能简单跳过错误，应将依赖链暂停并显式处理冲突。

```html
<div>
  <section><p role="alert" data-error></p><button type="button" data-retry>重试失败任务</button></section>
</div>
```

```typescript
import {catchError,concatMap,map,of,Subject} from 'rxjs';
function resultsFor(http:HttpClient,jobs:Subject<SaveJob>){
 return jobs.pipe(concatMap(job=>postJob(http,job).pipe(
  map((receipt):JobResult=>({kind:'saved',job,receipt})),
  catchError(error=>of<JobResult>({kind:'failed',job,error}))
 )));
}
```

## 为队列设置容量和生命周期

concatMap 的等待队列不自动限制长度。持续点击可能积累大量旧快照。下面的类维护一个容量受限的 pending 集合，结果流只有一个内部订阅，防止多个订阅各自执行 HTTP。UI 可以订阅状态而不是重新订阅请求流；组件销毁时明确停止当前请求并返回未确认任务，而不是悄悄丢弃。

```html
<div>
  <section><h3>提交任务</h3><output data-queued></output><button type="button" data-stop>停止队列</button><ul data-results></ul></section>
</div>
```

```typescript
import {BehaviorSubject,Subscription} from 'rxjs';
class SaveQueue {
 private readonly input=new Subject<SaveJob>();
 private readonly pending=new Map<string,SaveJob>();
 private readonly count=new BehaviorSubject(0);
 readonly pendingCount$=this.count.asObservable();
 private readonly sub:Subscription;
 private closed=false;
 constructor(http:HttpClient,private readonly capacity:number,onResult:(result:JobResult)=>void){
  if(!Number.isInteger(capacity)||capacity<1)throw new Error('容量无效');
  this.sub=resultsFor(http,this.input).subscribe(result=>{
   this.pending.delete(result.job.requestId);
   this.count.next(this.pending.size);onResult(result);
  });
 }
 enqueue(job:SaveJob):boolean {
  if(this.closed||this.pending.size>=this.capacity||this.pending.has(job.requestId))return false;
  this.pending.set(job.requestId,{...job});this.count.next(this.pending.size);
  this.input.next(this.pending.get(job.requestId)!);return true;
 }
 dispose():SaveJob[]{
  this.closed=true;this.sub.unsubscribe();this.input.complete();
  const unfinished=[...this.pending.values()];this.pending.clear();this.count.next(0);this.count.complete();
  return unfinished;
 }
}
```

## 失败不等于服务端没有保存

浏览器断网或超时后，服务器可能已经完成事务，只是响应未送达。对于这类未知结果，重试必须沿用原 requestId。401、403、400 等错误通常需要用户操作或修改数据，而不是盲目重复。409 需要根据应用协议判断是版本冲突还是正在处理。这里仅对服务端明确允许重试的错误分类。

```html
<div>
  <section><h3>失败详情</h3><p data-reason></p><button type="button" data-check>查询处理结果</button></section>
</div>
```

```typescript
import {HttpErrorResponse} from '@angular/common/http';
function retryKind(error:unknown):'unknown'|'later'|'manual'{
 if(!(error instanceof HttpErrorResponse))return 'manual';
 if(error.status===0)return 'unknown';
 if(error.status===429||error.status===503)return 'later';
 return 'manual';
}
```

## 退避期间是否阻塞后续任务

如果顺序具有严格含义，等待重试应该位于当前 inner 内部，使后续任务不提前开始。以下例子只重试明确允许的临时错误，最多两次，并使用可配置延迟函数。真实业务应根据 Retry-After 及服务端协议调整，而不是固定频率高强度请求。若任务独立，可以选择将失败项放入另一个人工处理队列。

```html
<div>
  <section><p role="status" data-backoff>临时不可用，等待再次提交</p><button type="button" data-cancel>取消剩余操作</button></section>
</div>
```

```typescript
import {retry,throwError,timer} from 'rxjs';
function withRetry(http:HttpClient,job:SaveJob,delayFor:(attempt:number)=>number){
 return postJob(http,job).pipe(retry({count:2,delay:(error,attempt)=>
  retryKind(error)==='later'?timer(delayFor(attempt)):throwError(()=>error)
 }));
}
```

## 区分取消订阅与取消业务事务

卸载组件时取消 HTTP 订阅会尝试终止客户端请求，但已经到达服务器的操作仍可能成功。需要持久恢复的队列不应归属于短生命周期页面，应由账户级服务或持久化任务系统持有。若选择页面级队列，离开时要显示尚未确认任务，禁止把它们标记为未执行。

```html
<div>
  <section><h3>离开页面前</h3><p>仍有未确认保存任务</p><output data-unconfirmed></output></section>
</div>
```

```typescript
import {DestroyRef} from '@angular/core';
function attachQueue(life:DestroyRef,queue:SaveQueue,onUnconfirmed:(jobs:SaveJob[])=>void){
 life.onDestroy(()=>onUnconfirmed(queue.dispose()));
}
```

## 用 marble 测试证明实际订阅顺序

测试不能只断言输出数组顺序，因为并行操作完成后排序也可能得到相同数组。TestScheduler 可以断言第二个 inner 的订阅起点晚于第一个结束。以下测试的源在第1、3帧提交，第一项在第5帧完成，第二项随后才订阅；这与 mergeMap 的行为不同。

```html
<div>
  <section><h3>串行验收</h3><ol><li>第一条开始</li><li>第一条确认</li><li>第二条开始</li></ol></section>
</div>
```

```typescript
import {TestScheduler} from 'rxjs/testing';
const scheduler=new TestScheduler((actual,expected)=>expect(actual).toEqual(expected));
scheduler.run(({hot,cold,expectObservable,expectSubscriptions})=>{
 const a=cold('---x|'),b=cold('-y|');
 const jobs=hot('-a-b----|');
 expectObservable(jobs.pipe(concatMap(key=>key==='a'?a:b))).toBe('----x-y-|');
 expectSubscriptions(a.subscriptions).toBe('-^---!');
 expectSubscriptions(b.subscriptions).toBe('-----^-!');
});
```

## 上线验收以任务身份为主线

同时触发两个提交并人工让第一个延迟，检查 Network 中第二个请求开始时间；模拟第一个 HTTP 失败，确认独立任务仍执行；模拟服务端处理后响应丢失，用原标识重试并验证只写入一次。最后卸载页面，检查 pending 状态是否被明确交接。队列的目的不是隐藏等待，而是让每个用户意图具有可追踪的开始、结果和恢复方式。

```html
<div>
  <dl><dt>成功</dt><dd data-saved></dd><dt>失败</dt><dd data-failed></dd><dt>结果未知</dt><dd data-unknown></dd></dl>
</div>
```

```typescript
function summarize(results:JobResult[]){
 return results.reduce((acc,result)=>{
  if(result.kind==='saved')acc.saved++;
  else if(retryKind(result.error)==='unknown')acc.unknown++;
  else acc.failed++;
  return acc;
 },{saved:0,failed:0,unknown:0});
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

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<!-- publisher:github-format=3 -->
