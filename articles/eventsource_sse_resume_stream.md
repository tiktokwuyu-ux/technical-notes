# 前端 SSE 实时任务进度实战：EventSource 断线重连、事件去重与快照恢复

后台导出报表可能持续数分钟，页面需要显示进度和最终下载状态。定时查询可以实现，但当后端已经提供单向事件流时，Server-Sent Events 能减少客户端自行管理长连接细节的工作。真正的问题往往是断线期间漏事件、重连后重复消息以及旧任务回调覆盖新任务。本文定义一个任务进度协议，使用原生 EventSource 并配合服务端事件重放和快照读取。

## 明确为什么选择单向事件流

SSE 是服务端向浏览器持续发送 UTF-8 文本事件的机制，适合进度、通知和只读状态推送。客户端命令仍通过普通 HTTP 请求提交，不需要为了更新进度引入双向协议。EventSource 提供自动重连行为，但不保证服务端保留所有历史事件。若任务要求每条事件可审计，服务端必须持久化事件日志，前端连接不能承担唯一存储责任。

```html
<div>
  <section><h2>报表导出</h2><button type="button" data-start>开始任务</button><progress data-progress max="100"></progress><p role="status" data-state></p></section>
</div>
```

```typescript
type ExportState='queued'|'running'|'done'|'failed';
interface TaskSnapshot {taskId:string;seq:number;state:ExportState;completed:number;total:number;}
```

## 服务端事件格式与 ID 设计

SSE 流中的 event 指定自定义事件类型，id 会更新浏览器的最后事件 ID，data 可包含多行内容。空行结束一次事件。本文约定每个任务有连续递增的序号，所有进度事件都是完整状态快照。事件 ID 与 JSON 中 seq 必须一致；服务端校验连接所属任务和会话。注释行可用于心跳，不应被业务解析为任务进度。

```html
<div>
  <section><h3>当前事件</h3><output data-event-id></output><output data-task-id></output></section>
</div>
```

```text
id: 12
event: progress
data: {"taskId":"job-a","seq":12,"state":"running","completed":30,"total":100}

: heartbeat
```

```javascript
function encodeProgress(snapshot){return `id: ${snapshot.seq}\nevent: progress\ndata: ${JSON.stringify(snapshot)}\n\n`;}
```

## 解析事件时验证任务范围和计数

JSON.parse 只能验证语法，不能证明返回字段合法。序号、完成数、总数必须满足业务约束，状态枚举也应明确验证。这里不要求完成总数永远不变，因为后端可能在任务初始化期间发现更多记录，但同一任务的 seq 必须单调增长。done 状态的完整性由服务端协议定义，不能仅凭 progress 元素达到 100% 就认定导出成功。

```html
<div>
  <section><dl><dt>已处理</dt><dd data-completed></dd><dt>总记录数</dt><dd data-total></dd></dl><p role="alert" data-invalid></p></section>
</div>
```

```typescript
function decodeSnapshot(value:unknown,taskId:string):TaskSnapshot{
 if(!value||typeof value!=='object')throw new Error('任务状态无效');const p=value as Record<string,unknown>;
 const integer=(n:unknown):n is number=>typeof n==='number'&&Number.isSafeInteger(n)&&n>=0;
 const state=p.state;
 if(p.taskId!==taskId||!integer(p.seq)||!integer(p.completed)||!integer(p.total)||p.completed>p.total||!(state==='queued'||state==='running'||state==='done'||state==='failed'))throw new Error('进度字段无效');
 return {taskId,seq:p.seq,state,completed:p.completed,total:p.total};
}
```

## 重连时区分重复事件和真正缺失

原生 EventSource 在自动重连时可发送 Last-Event-ID，服务器应根据它继续重放。新建 EventSource 对象不会继承旧对象的事件 ID，因此手动重建时需通过应用约定的 after 查询参数传递最后已应用序号。服务端必须处理序号过期，例如历史已淘汰时发送 reset 事件要求重新读取完整快照。客户端不应在每次 error 事件中创建新的 EventSource，否则可能与原生重连同时工作。

```html
<div>
  <section><p role="status" data-connection>连接中</p><output data-resume-after></output></section>
</div>
```

```typescript
function eventPath(taskId:string,after:number){return `/api/exports/${encodeURIComponent(taskId)}/events?`+new URLSearchParams({after:String(after)});}
function classify(last:number,next:number){if(next<=last)return 'duplicate';if(next===last+1)return 'next';return 'gap';}
```

## 用快照建立初始状态后再订阅

初始快照和事件订阅之间存在时间窗口。服务器必须支持从快照 seq 之后重放事件，不能只发送连接建立之后的新消息。客户端先请求快照，成功后创建 EventSource；收到间隙或 reset 时关闭旧连接并重新读取快照。下面的核心类将所有回调绑定到当前任务代数，每次切换任务或重置时让旧回调失效。HTTP 读取失败则交给用户显式重试。

```html
<div>
  <section><h3>任务详情</h3><progress data-task-progress></progress><p role="status" data-task-state></p><button type="button" data-resync>重新同步</button></section>
</div>
```

```typescript
export function createTaskStream(render:(s:TaskSnapshot)=>void,status:(message:string)=>void){
 let generation=0,source:EventSource|null=null,controller:AbortController|null=null;
 function stop(){++generation;source?.close();source=null;controller?.abort();controller=null;}
 async function start(taskId:string,allowRecovery=true){
  stop();const run=generation;const owner=new AbortController();controller=owner;status('读取快照');
  try{const response=await fetch(`/api/exports/${encodeURIComponent(taskId)}`,{signal:owner.signal,cache:'no-store'});if(!response.ok)throw new Error(`HTTP ${response.status}`);
   let last=decodeSnapshot(await response.json(),taskId);if(run!==generation)return;render(last);if(run!==generation)return;
   if(last.state==='done'||last.state==='failed'){status('任务已结束');return;}
   const events=new EventSource(eventPath(taskId,last.seq));source=events;
   function resync(){if(run!==generation)return;events.close();if(allowRecovery)void start(taskId,false);else status('重复出现事件间隙，请手动重新同步');}
   events.addEventListener('progress',raw=>{if(run!==generation)return;
    try{const event=raw as MessageEvent<string>;const next=decodeSnapshot(JSON.parse(event.data),taskId);
     if(String(next.seq)!==event.lastEventId)throw new Error('事件编号不一致');
     const kind=classify(last.seq,next.seq);if(kind==='duplicate')return;if(kind==='gap'){resync();return;}
     last=next;render(next);if(run!==generation)return;if(next.state==='done'||next.state==='failed'){events.close();status('任务已结束');}
    }catch{events.close();status('收到非法事件，请重新同步');}
   });
   events.addEventListener('reset',resync);
   events.onopen=()=>{if(run===generation)status('实时连接已建立');};
   events.onerror=()=>{if(run===generation)status(events.readyState===EventSource.CLOSED?'连接已关闭，请重试':'连接中断，等待自动重连');};
  }catch{if(run===generation&&!owner.signal.aborted)status('快照读取失败，请重试');}
 }
 return {start,stop};
}
```

这里每次用户启动最多允许一次自动快照恢复。若新连接仍出现 reset 或 gap，则关闭连接并等待用户手动重新同步，避免服务端长期协议异常导致快速循环。若生产系统需要更多自动恢复次数，应设置有界退避与总次数。

## 认证与跨域必须遵守 EventSource 的接口限制

原生 EventSource 构造函数不能像 fetch 一样自由设置 Authorization 请求头。对于同源系统，使用受保护的会话 Cookie，并由服务端检查任务归属；跨域带凭证连接需要正确配置 CORS 与 Cookie 属性。不要把长期认证令牌放进查询参数，因为 URL 可能出现在日志或历史中。若必须使用自定义头，应另行选择 fetch 流式客户端并自行实现协议与重连。

```html
<div>
  <section><h3>会话状态</h3><p>仅订阅当前账户拥有的任务。</p><button type="button" data-signout>退出</button></section>
</div>
```

```typescript
function attachToSession(stream:ReturnType<typeof createTaskStream>,onLogout:(handler:()=>void)=>()=>void){const off=onLogout(stream.stop);return ()=>{off();stream.stop();};}
```

## 代理缓冲和超时会影响实际传输

服务端返回 Content-Type: text/event-stream，避免缓存，并在发送事件后及时 flush。反向代理可能缓冲响应，导致多个事件集中到达；空闲超时也可能关闭连接。需要结合部署环境检查代理配置和心跳间隔。下面是专用 SSE 路径的 Nginx 配置片段，实际 upstream、认证和其他安全配置由现有站点负责。

```html
<div>
  <section><h3>传输诊断</h3><output data-last-message-time></output><p role="status" data-proxy-state></p></section>
</div>
```

```nginx
location /api/exports/ {
    proxy_pass http://export_backend;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 90s;
}
```

## 最终结果与进度展示分开

任务完成后需要根据服务端确认的状态提供下载入口。即使累计数量达到总数，仍可能在文件打包阶段失败。进度元素在 total 为零或未知时应显示不确定状态；不能把除零产生的 NaN 写入 DOM。下载地址由应用的受权接口生成，不在客户端拼接服务器文件系统路径。

```html
<div>
  <section><label>任务进度<progress data-progress max="1"></progress></label><output data-count></output><a data-download hidden>下载报表</a></section>
</div>
```

```typescript
function renderTask(root:HTMLElement,s:TaskSnapshot){const bar=root.querySelector<HTMLProgressElement>('[data-progress]')!;if(s.total===0)bar.removeAttribute('value');else{bar.max=s.total;bar.value=s.completed;}root.querySelector('[data-count]')!.textContent=`${s.completed}/${s.total}`;const link=root.querySelector<HTMLAnchorElement>('[data-download]')!;link.hidden=s.state!=='done';if(s.state==='done')link.href=`/api/exports/${encodeURIComponent(s.taskId)}/download`;else link.removeAttribute('href');}
```

## 用序号构造可复现的断线测试

测试服务器可在发送 seq=1 后关闭连接，重连时故意重复发送 seq=1，再发送 seq=2，客户端应忽略重复值。若服务器直接发 seq=4，则触发快照读取。再让旧任务的快照延迟返回，用户切换任务后不得覆盖当前界面。下面的纯函数测试仅验证序号分类，自动重连和代理行为需要浏览器集成测试。

```html
<div>
  <section><h3>重连验收</h3><ol><li>重复事件不重复应用</li><li>间隙触发快照恢复</li><li>旧任务回调失效</li></ol></section>
</div>
```

```typescript
console.assert(classify(1,1)==='duplicate');console.assert(classify(1,2)==='next');console.assert(classify(2,4)==='gap');
```

## 将连接寿命绑定到业务工作区

页面卸载、账号退出或用户切换导出任务时调用 stop，关闭当前 EventSource 并取消初始读取。需要在多个组件共享同一任务流时，由账户级服务管理连接，组件只订阅状态，避免为每个进度条建立独立连接。最终验收应同时覆盖正常进度、自动重连、历史淘汰、终态和授权失效。SSE 解决的是运输方式，可靠性仍来自序号协议、服务端恢复能力以及客户端对任务身份的检查。

```html
<div>
  <section><button type="button" data-leave>离开任务详情</button><p>任务在服务器继续运行。</p></section>
</div>
```

```typescript
function bindLeave(button:HTMLButtonElement,stream:ReturnType<typeof createTaskStream>){const life=new AbortController();button.addEventListener('click',stream.stop,{signal:life.signal});return ()=>{life.abort();stream.stop();};}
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

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<!-- publisher:github-format=3 -->
