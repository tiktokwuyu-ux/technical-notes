# MessageChannel 在 iframe 中实现请求响应协议：端口握手、超时与来源校验

业务后台嵌入独立部署的报表预览 iframe 时，父页面常需要发送筛选条件并取得预览状态。直接使用 window.postMessage 并在两个页面全局监听 message，容易出现来源混淆、请求响应无法匹配、iframe 重载后旧回调残留等问题。本文设计基于 MessageChannel 的有限 RPC 协议，要求父子页面均由应用控制，来源配置明确，并且仅开放报表预览这一小组方法。端口不是服务器权限替代品。

## 先确定父页面与 iframe 的信任边界

跨源 iframe 不能直接读取对方 DOM，通信应通过浏览器提供的消息机制。握手必须验证 event.origin 和 event.source，发送时使用明确 targetOrigin，不能对任意窗口使用通配符发送业务数据。本文要求 iframe 具有正常可识别来源，不针对被 sandbox 变为不透明 origin 的页面。嵌入限制由服务器 CSP frame-ancestors 等规则独立配置。

```html
<div>
  <section><h2>报表预览</h2><iframe title="独立报表预览" data-preview-frame></iframe><p role="status" data-frame-status></p></section>
</div>
```

```typescript
interface PreviewFilter {from:string;to:string;department:string;}
interface PreviewStatus {rows:number;ready:boolean;}
```

## 用明确的方法白名单建立消息结构

postMessage 使用结构化克隆，不需要将每个普通对象先 stringify。消息仍是不可信输入，应验证类型、版本、请求 ID 和方法参数。不要让子页面接收任意函数名称并在全局对象上执行。下面只支持 updateFilter 和 getStatus，响应结构包含对应请求 ID，错误信息为有限、可展示的描述。

```html
<div>
  <section><label>部门<select name="department"><option value="sales">销售</option></select></label><button type="button" data-apply>更新预览</button></section>
</div>
```

```typescript
type RpcRequest={v:1;id:string;method:'updateFilter';params:PreviewFilter}|{v:1;id:string;method:'getStatus';params:null};
type RpcReply={v:1;id:string;ok:true;result:PreviewStatus}|{v:1;id:string;ok:false;error:string};
```

## 父窗口建立通道并转移第二个端口

MessageChannel 创建互相连接的 port1 和 port2。父页面持有 port1，将 port2 随初始化消息转交给指定 iframe。转移后的 port2 不应继续作为父页面的通信端口。每次 iframe load 都意味着需要重新建立会话；旧端口和所有待响应请求必须关闭或拒绝。初始化消息不要包含不必要的认证数据。

```html
<div>
  <section><h3>通道状态</h3><output data-handshake></output><button type="button" data-reconnect>重新连接</button></section>
</div>
```

```typescript
function makeChannel(frame:HTMLIFrameElement,childOrigin:string){const target=frame.contentWindow;if(!target)throw new Error('预览窗口不可用');const channel=new MessageChannel();target.postMessage({v:1,type:'preview:init'},childOrigin,[channel.port2]);return channel.port1;}
```

## 子页面验证握手来源再接受端口

子页面必须将允许的父 origin 作为部署配置，并同时确认 event.source===window.parent。每个新会话替换旧端口，防止重复握手残留监听器。下面的 handler 在通过验证后接受 event.ports[0]，安装方法处理函数并发回 ready。由于 MessagePort 后续消息不具有可用于重新认证窗口的同样 origin 语义，最初的端口交付必须严格控制。

```html
<div>
  <section><h3>预览服务</h3><p role="status" data-port-state>等待受信父页面</p><output data-ready></output></section>
</div>
```

```typescript
function acceptParent(parentOrigin:string,attach:(port:MessagePort)=>void){let active:MessagePort|null=null;const life=new AbortController();window.addEventListener('message',event=>{if(event.origin!==parentOrigin||event.source!==window.parent||event.data?.v!==1||event.data?.type!=='preview:init'||event.ports.length!==1)return;active?.close();active=event.ports[0];attach(active);active.postMessage({v:1,type:'ready'});},{signal:life.signal});return ()=>{life.abort();active?.close();};}
```

## 请求 ID 对应 Promise 并设置超时

RPC 调用不保证对方一定响应，因此 pending Map 需要超时和容量上限。父端收到响应后先验证 id 对应在途请求，再清除计时器。关闭端口时应拒绝全部 pending Promise，避免调用方无限等待。下面将连接 ready 前禁止业务调用，处理 messageerror，并限定支持的方法与返回值。调用方应在收到 ready 通知后再启用操作按钮。

```html
<div>
  <section><button type="button" data-preview-request disabled>读取预览状态</button><p role="alert" data-rpc-error></p><output data-rpc-pending></output></section>
</div>
```

```typescript
function isStatus(x:unknown):x is PreviewStatus{return !!x&&typeof x==='object'&&Number.isSafeInteger((x as PreviewStatus).rows)&&(x as PreviewStatus).rows>=0&&typeof (x as PreviewStatus).ready==='boolean';}
function createClient(port:MessagePort,timeout:number,onReady:()=>void){let ready=false,closed=false;const pending=new Map<string,{resolve:(s:PreviewStatus)=>void;reject:(e:Error)=>void;timer:ReturnType<typeof setTimeout>}>();
 function finish(id:string,result:unknown,error?:Error){const p=pending.get(id);if(!p)return;pending.delete(id);clearTimeout(p.timer);if(error)p.reject(error);else if(isStatus(result))p.resolve(result);else p.reject(new Error('响应格式无效'));}
 function close(){if(closed)return;closed=true;for(const id of [...pending.keys()])finish(id,null,new Error('预览连接已关闭'));port.close();}
 port.onmessage=event=>{const data=event.data;if(closed||data?.v!==1)return;if(data.type==='ready'){if(!ready){ready=true;onReady();}return;}if(typeof data.id!=='string'||typeof data.ok!=='boolean')return;finish(data.id,data.result,data.ok?undefined:new Error(typeof data.error==='string'?data.error:'预览失败'));};port.onmessageerror=close;
 function request(method:'updateFilter'|'getStatus',params:PreviewFilter|null){return new Promise<PreviewStatus>((resolve,reject)=>{if(closed||!ready||pending.size>=20){reject(new Error('预览连接未准备好或请求过多'));return;}const id=crypto.randomUUID();const timer=setTimeout(()=>finish(id,null,new Error('预览请求超时')),timeout);pending.set(id,{resolve,reject,timer});try{port.postMessage({v:1,id,method,params});}catch{finish(id,null,new Error('无法发送请求'));}});}
 return {request,close};
}
```

## 子端按方法校验数据并约束异步并发

为了避免连续更新筛选时旧预览覆盖新预览，子端可将操作串行化，或者由自身的查询层检查版本。这里选择每个端口串行处理有限队列，并拒绝超过容量的调用。服务端预览 API 仍验证当前用户可访问的部门。不要返回数据库详细错误或内部堆栈给跨窗口调用方。

```html
<div>
  <section><h3>预览筛选</h3><label>开始日期<input type="date" name="from"></label><label>结束日期<input type="date" name="to"></label><p role="status" data-preview-state></p></section>
</div>
```

```typescript
function validFilter(x:unknown):x is PreviewFilter{if(!x||typeof x!=='object')return false;const p=x as PreviewFilter;const date=(s:unknown)=>typeof s==='string'&&/^\d{4}-\d{2}-\d{2}$/.test(s);return date(p.from)&&date(p.to)&&p.from<=p.to&&typeof p.department==='string'&&p.department.length<=100;}
function attachServer(port:MessagePort,service:{updateFilter:(f:PreviewFilter)=>Promise<PreviewStatus>;getStatus:()=>Promise<PreviewStatus>}){let queue=Promise.resolve(),count=0;port.onmessage=event=>{const req=event.data;if(req?.v!==1||typeof req.id!=='string'||req.id.length>100)return;const reply=(data:Omit<RpcReply,'v'|'id'>|{ok:true;result:PreviewStatus}|{ok:false;error:string})=>port.postMessage({v:1,id:req.id,...data});if(count>=20){reply({ok:false,error:'预览请求过多'});return;}count++;queue=queue.then(async()=>{try{let result:PreviewStatus;if(req.method==='updateFilter'&&validFilter(req.params))result=await service.updateFilter(req.params);else if(req.method==='getStatus'&&req.params===null)result=await service.getStatus();else throw new Error();reply({ok:true,result});}catch{reply({ok:false,error:'预览操作未完成'});}finally{count--;}}).catch(()=>{});};}
```

日期正则仅验证形状，service 仍需校验真实日期、范围和权限；端口替换后也应取消旧会话的预览读取或由 service 执行会话身份检查。

## iframe 重载后旧端口不再拥有界面

父端应在 load 时关闭当前 RPC client，创建新的通道，并清除旧预览状态。ready 握手也需要超时，否则 iframe 加载异常时页面会一直显示连接中。下面将握手和请求超时分开，使用 generation 防止旧 ready 回调更新新会话。真实页面还应在 iframe.src 改变时立即关闭当前会话，不只等待新 load。

```html
<div>
  <section><iframe title="报表内容" data-frame></iframe><p role="status" data-connection></p><button type="button" data-query disabled>查询状态</button></section>
</div>
```

```typescript
function bindFrame(frame:HTMLIFrameElement,origin:string,setStatus:(s:string)=>void){let generation=0,client:ReturnType<typeof createClient>|null=null,timer:ReturnType<typeof setTimeout>|null=null;const life=new AbortController();function clear(){if(timer!==null)clearTimeout(timer);timer=null;client?.close();client=null;}function connect(){clear();const token=++generation;setStatus('连接中');try{const port=makeChannel(frame,origin);client=createClient(port,5000,()=>{if(token===generation){if(timer!==null)clearTimeout(timer);timer=null;setStatus('连接成功');}});timer=setTimeout(()=>{if(token===generation){clear();setStatus('握手超时');}},5000);}catch{setStatus('连接失败');}}frame.addEventListener('load',connect,{signal:life.signal});return {connect,query:()=>client?.request('getStatus',null)??Promise.reject(new Error('未连接')),dispose(){++generation;life.abort();clear();}};}
```

## 超时不是远端业务取消

父端 timeout 只说明没有在指定时间收到响应，子端可能仍在处理。如果 RPC 方法具有写入副作用，超时后不能盲目用新 id 重试。本文限定为只读预览与筛选更新，旧会话应在子端服务层失效。需要真实取消时，定义 cancel 消息与远端 AbortController，并明确哪些操作已经进入不可撤销的提交阶段。

```html
<div>
  <section><p role="alert" data-timeout>预览响应超时</p><button type="button" data-read-again>重新查询当前预览</button></section>
</div>
```

```typescript
function safeReadAgain(client:ReturnType<typeof createClient>){return client.request('getStatus',null);}
```

## 使用本地端口对测试响应匹配与关闭

MessageChannel 可在同一页面创建两个端口进行协议测试，不需要真实跨域服务器。让子端先发送 ready，再处理 getStatus，检查响应对应正确 Promise。另一个测试不返回响应，验证 timeout；随后关闭 client，未完成请求应立即拒绝。来源校验必须另用真实 iframe 集成测试，模拟不允许的 origin 和窗口。

```html
<div>
  <section><h3>通信验收</h3><ol><li>合法握手</li><li>请求响应匹配</li><li>超时与关闭释放 pending</li></ol></section>
</div>
```

```typescript
async function testPorts(){const channel=new MessageChannel();let ready!:()=>void;const connected=new Promise<void>(resolve=>ready=resolve);const client=createClient(channel.port1,1000,ready);attachServer(channel.port2,{getStatus:async()=>({rows:3,ready:true}),updateFilter:async()=>({rows:1,ready:true})});channel.port2.postMessage({v:1,type:'ready'});try{await connected;const result=await client.request('getStatus',null);console.assert(result.rows===3);}finally{client.close();channel.port2.close();}}
```

## 保持小协议而不是暴露通用远程执行能力

组件之间需要通信不代表应该允许任意方法调用。限制来源、传递端口、校验消息和参数、设置超时与容量，是维护协议的关键。权限仍属于实际服务器接口，不能把拿到 MessagePort 当成获得所有业务权限。验收还应覆盖 iframe 重载、父页面销毁、子页面异常和多个独立预览实例，确保每个实例都有自己的通道与生命周期。

```html
<div>
  <dl><dt>握手</dt><dd>验证窗口与来源</dd><dt>请求</dt><dd>固定方法与唯一标识</dd><dt>关闭</dt><dd>释放端口和等待任务</dd></dl>
</div>
```

```typescript
const supportedMethods=['updateFilter','getStatus'] as const;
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

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<!-- publisher:github-format=3 -->
