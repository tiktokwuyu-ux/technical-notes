# Page Visibility API 后台轮询优化实战：可见期刷新、重入保护和网络失败恢复

订单看板每隔一段时间读取服务器状态。用户切到其他标签页后，浏览器可能限制计时器频率，隐藏页面仍尝试执行轮询也没有展示价值。直接在 visibilitychange 中启动新的 setInterval 又容易形成多个并发请求。本文建立一个可见期轮询控制器，明确立即刷新、失败退避、旧响应失效和页面销毁规则。对于必须持续运行的业务任务，服务器而非浏览器定时器才是可靠执行者。

## 定义隐藏页面应该停止的工作

页面隐藏时不再刷新只读看板，已提交的服务器业务仍然继续。不要把隐藏标签等同于退出账户，也不要清空用户输入。Page Visibility 描述文档的可见性，不等同于窗口焦点；focus 与 blur 不能完全替代 visibilitychange。这里只管理服务器只读状态刷新，不处理需要可靠后台运行的上传任务。

```html
<div>
  <section><h2>订单看板</h2><output data-visible-state>可见</output><output data-open-count></output><button type="button" data-refresh>立即刷新</button></section>
</div>
```

```typescript
interface BoardSnapshot {open:number;processing:number;revision:number;}
type PollStatus='paused'|'loading'|'ready'|'error';
```

## 避免 setInterval 与异步请求重叠

如果 setInterval 每五秒触发一次，而某次接口需要十秒才返回，就会同时存在多个请求。串行轮询应在当前 Promise 完成后再安排下一次 setTimeout。隐藏页面时清除尚未执行的 timeout，并尝试终止当前读取。恢复可见时可以立即拉取，不需要等待旧计时器自然结束。

```html
<div>
  <section><p role="status" data-poll-state>等待刷新</p><output data-last-refresh></output></section>
</div>
```

```typescript
function checkInterval(value:number){if(!Number.isFinite(value)||value<=0)throw new Error('刷新周期无效');return value;}
```

## 对每个可见期建立独立任务身份

页面从可见变为隐藏，再很快恢复，旧 fetch 的 JSON 解析可能稍后才完成。即使 abort 已经调用，也需要在最终提交前检查任务身份。下面使用 generation 与 AbortController 双重保护；停止时递增 generation，使旧回调无效。控制器不依赖浏览器计时器恰好按时执行，因此适合处理后台节流与休眠后的恢复。

```html
<div>
  <section><h3>读取状态</h3><output data-generation></output><p>切换标签不会提交旧读数。</p></section>
</div>
```

```typescript
function parseBoard(raw:unknown):BoardSnapshot{if(!raw||typeof raw!=='object')throw new Error('看板响应无效');const p=raw as Record<string,unknown>;const valid=(x:unknown):x is number=>typeof x==='number'&&Number.isSafeInteger(x)&&x>=0;if(!valid(p.open)||!valid(p.processing)||!valid(p.revision))throw new Error('看板字段无效');return {open:p.open,processing:p.processing,revision:p.revision};}
```

## 实现可注入的轮询控制器

控制器由 load、render、report 和周期参数构成。每次可见期最多一个在途请求；成功后恢复正常间隔，失败后使用有上限的指数退避。manualRefresh 先终止旧的读取，再在当前可见状态启动新读取。状态报告仅属于当前 generation，旧请求 finally 不得安排新的定时器。以下退避只是应用配置示例，不代表所有接口都适用。

```html
<div>
  <section data-board><dl><dt>待处理订单</dt><dd data-open></dd><dt>处理中</dt><dd data-processing></dd></dl><p role="status" data-status></p><button type="button" data-refresh>刷新</button></section>
</div>
```

```typescript
function createPoller(load:(signal:AbortSignal)=>Promise<BoardSnapshot>,render:(value:BoardSnapshot)=>void,report:(status:PollStatus)=>void,interval:number,maxDelay:number){
 checkInterval(interval);if(maxDelay<interval||!Number.isFinite(maxDelay))throw new Error('退避上限无效');
 let generation=0,controller:AbortController|null=null,timer:ReturnType<typeof setTimeout>|null=null,closed=false,active=false,failures=0;
 function stop(){active=false;++generation;if(timer!==null)clearTimeout(timer);timer=null;controller?.abort();controller=null;}
 async function tick(token:number){if(closed||!active||token!==generation)return;timer=null;const owner=new AbortController();controller=owner;report('loading');
  try{const data=await load(owner.signal);if(token!==generation||owner.signal.aborted)return;failures=0;render(data);report('ready');}
  catch{if(token===generation&&!owner.signal.aborted){failures++;report('error');}}
  finally{if(token===generation&&active&&!closed){controller=null;const delay=Math.min(maxDelay,interval*2**Math.min(failures,20));timer=setTimeout(()=>void tick(token),delay);}}
 }
 function start(){if(closed||active)return;active=true;failures=0;void tick(++generation);}
 function pause(){stop();report('paused');}
 function refresh(){if(closed||!active)return;stop();start();}
 function dispose(){closed=true;stop();}
 return {start,pause,refresh,dispose};
}
```

## 将 visibilitychange 绑定到控制器生命周期

在页面初始化时先检查 document.hidden，避免初始就是后台标签仍启动请求。监听 visibilitychange，在隐藏时 pause、恢复时 start。页面卸载时移除监听并 dispose，确保路由切换后旧组件不会再次启动。BFCache 恢复场景可以额外处理 pageshow，重新根据当前可见性同步，不能把 pagehide 一概当成永久卸载。

```html
<div>
  <section><p role="status" data-visibility>根据页面可见性刷新</p><button type="button" data-refresh>手动刷新</button></section>
</div>
```

```typescript
function bindVisibility(root:HTMLElement,poller:ReturnType<typeof createPoller>){const life=new AbortController();const sync=()=>{document.hidden?poller.pause():poller.start();};document.addEventListener('visibilitychange',sync,{signal:life.signal});window.addEventListener('pageshow',sync,{signal:life.signal});window.addEventListener('pagehide',()=>poller.pause(),{signal:life.signal});root.querySelector('[data-refresh]')?.addEventListener('click',poller.refresh,{signal:life.signal});sync();return ()=>{life.abort();poller.dispose();};}
```

## 网络状态事件不是服务器可达性的证明

navigator.onLine 与 online/offline 事件只能作为网络提示，不能证明目标 API 可用。即使浏览器认为在线，DNS、认证或后端服务也可能失败。恢复 online 时可在可见页面触发一次刷新，但不应把每次事件都视为成功读取。对于 401 或 403 等身份错误，应该停止自动重试并进入认证处理流程，而不是持续退避请求。

```html
<div>
  <section><p role="alert" data-network-error></p><button type="button" data-reconnect>检查连接</button></section>
</div>
```

```typescript
async function loadBoard(signal:AbortSignal,onUnauthorized:()=>void){const response=await fetch('/api/board',{cache:'no-store',signal});if(response.status===401||response.status===403){onUnauthorized();throw new Error('身份失效');}if(!response.ok)throw new Error(`HTTP ${response.status}`);return parseBoard(await response.json());}
// onUnauthorized 应暂停或销毁所属 poller，并触发应用自己的身份恢复流程。
```

## 保留最后成功快照并明确陈旧状态

失败不代表服务器上的订单数量变为零。界面应保留最后成功数据，并显示刷新失败和成功时间。版本由服务端提供时可拒绝旧版本响应；如果版本会随服务器重启重置，还需定义流实例身份。以下 renderer 在同一版本域内比较 revision，记录成功提交时刻，不将失败响应覆盖为默认数值。

```html
<div>
  <section><h3>最近确认的数据</h3><output data-open></output><output data-processing></output><time data-last-success></time><p role="status" data-freshness></p></section>
</div>
```

```typescript
function createRenderer(root:HTMLElement){let last=-1;return (value:BoardSnapshot)=>{if(value.revision<last)return;last=value.revision;root.querySelector('[data-open]')!.textContent=String(value.open);root.querySelector('[data-processing]')!.textContent=String(value.processing);const time=root.querySelector<HTMLTimeElement>('[data-last-success]')!;const now=new Date();time.dateTime=now.toISOString();time.textContent=now.toLocaleTimeString();};}
```

## 请求超时与轮询间隔是独立参数

如果 load 永远不完成，串行轮询也会永远等待。可以给每个读取附加超时 signal，超时后进入正常失败处理。AbortSignal.any 与 AbortSignal.timeout 需要目标浏览器支持；下面展示不依赖它们的兼容实现，将父级取消和计时器取消汇总到一个 controller。对于忽略 signal 的第三方 loader，仍需另外保证超时返回和隔离迟到结果。

```html
<div>
  <section><p role="status" data-timeout>服务器响应超时将重新尝试。</p><output data-timeout-state></output></section>
</div>
```

```typescript
async function boundedRead(parent:AbortSignal,timeout:number){const controller=new AbortController();const abort=()=>controller.abort(parent.reason);if(parent.aborted)abort();else parent.addEventListener('abort',abort,{once:true});const timer=setTimeout(()=>controller.abort(new DOMException('读取超时','TimeoutError')),timeout);try{const response=await fetch('/api/board',{signal:controller.signal,cache:'no-store'});if(!response.ok)throw new Error(`HTTP ${response.status}`);return parseBoard(await response.json());}finally{clearTimeout(timer);parent.removeEventListener('abort',abort);}}
```

## 以受控 Promise 验证没有重复请求

测试中提供一个可延迟完成的 load，调用 start 两次，断言只启动一次。随后 pause、start，使第二次读取拥有新身份；故意让第一次读取忽略 abort 并晚于第二次完成，验证 render 未接收旧快照。定时器可使用 Vitest fake timers，不要通过固定 sleep 等待后台节流。

```html
<div>
  <section><h3>轮询验收</h3><ol><li>重复启动不叠加请求</li><li>暂停使旧响应失效</li><li>恢复立即读取</li></ol></section>
</div>
```

```typescript
import {expect,it} from 'vitest';
it('ignores old visibility generation',async()=>{const resolves:((s:BoardSnapshot)=>void)[]=[];const seen:number[]=[];const poller=createPoller(()=>new Promise(resolve=>resolves.push(resolve)),value=>seen.push(value.revision),()=>{},1000,8000);try{poller.start();poller.start();expect(resolves.length).toBe(1);poller.pause();poller.start();expect(resolves.length).toBe(2);resolves[1]({open:2,processing:0,revision:2});await Promise.resolve();resolves[0]({open:1,processing:0,revision:1});await Promise.resolve();expect(seen).toEqual([2]);}finally{poller.dispose();}});
```

## 不将后台轮询误用为持久任务调度器

浏览器休眠、系统冻结、页面回收和关闭都可能终止定时器，不能承诺隐藏标签每隔固定秒数执行。看板恢复时以服务端最新快照为准，而不是补跑所有错过的间隔。若业务需要可靠定时处理，应交给后台任务系统，再让前端查询或订阅结果。上线前观察长时间运行、频繁切换标签和认证失效后的实际请求数量，确保轮询真正减少无用工作。

```html
<div>
  <dl><dt>可见页面</dt><dd>串行刷新</dd><dt>隐藏页面</dt><dd>停止看板读取</dd><dt>后台业务</dt><dd>服务器继续运行</dd></dl>
</div>
```

```typescript
function freshnessLabel(lastSuccess:number|null,now=Date.now()){if(lastSuccess===null)return '尚未成功读取';return `距上次确认 ${Math.max(0,Math.floor((now-lastSuccess)/1000))} 秒`;}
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

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<!-- publisher:github-format=3 -->
