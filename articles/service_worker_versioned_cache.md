# Service Worker 更新后仍显示旧版页面：缓存版本、生命周期与安全发布

部署新版前端后，有用户刷新页面仍看到旧入口，另一些用户则出现脚本资源不存在。常见原因是 Service Worker 的缓存策略、等待激活的 worker 与服务器发布顺序相互冲突。本文实现一个有明确版本边界的离线应用壳，只缓存发布清单列出的公开静态资源，不缓存个人 API。示例要求 HTTPS 或浏览器认可的本地安全上下文。

## 区分 HTTP 缓存和 Cache Storage

浏览器 HTTP 缓存根据响应头工作，Cache Storage 是由应用显式读写的请求响应存储。清空 Cache Storage 并不等于清除所有 HTTP 缓存；反过来强制刷新也未必会删除 worker 管理的缓存。诊断时同时检查当前页面的 controller、registration 的 waiting/active 状态和请求实际来源。

```html
<div>
  <section><h2>应用版本诊断</h2><output data-controller></output><output data-cache-keys></output><button type="button" data-check>检查</button></section>
</div>
```

```javascript
async function inspectWorker(){
 const reg=await navigator.serviceWorker.getRegistration();
 return {controller:navigator.serviceWorker.controller?.scriptURL??null,active:reg?.active?.state??null,waiting:reg?.waiting?.state??null,cacheKeys:await caches.keys()};
}
```

## 构建产物生成唯一版本与资源清单

不要在每次 worker 启动时使用 Date.now 生成缓存名，否则同一版本也会产生多个独立缓存。构建流程应该注入稳定 release id，并列出该版本真正需要的资源。文件名包含内容哈希的静态资源可以长期缓存，但 HTML 入口需要可更新。以下是生成 worker 之前的发布数据形状，路径由构建产物清单提供，不手写生产文件名。

```html
<div>
  <section><h3>发布清单</h3><output data-release-id></output><ul data-assets></ul></section>
</div>
```

```javascript
function makeRelease(id,assets,offlinePath){
 if(!/^[a-zA-Z0-9_-]+$/.test(id))throw new Error('发布标识无效');
 return {id,assets:[...new Set([...assets,offlinePath])],offlinePath};
}
```

## 安装阶段必须等待预缓存成功

install 事件通过 waitUntil 延长生命周期，若核心资源的下载失败，应让安装失败而不是激活一个不完整的版本。Cache.addAll 会在一批请求失败时拒绝 Promise，但已创建缓存名可能仍存在，因此下面清理失败的候选缓存。release id 必须唯一且不会与当前活跃版本复用。这里的发布路径限定为同源公开资源。

```html
<div>
  <section><p role="status" data-install>正在准备新版本</p><p>核心文件下载完整后才可切换。</p></section>
</div>
```

```javascript
// sw.js 顶部由构建过程注入 RELEASE 对象。
const PREFIX='workspace-shell:';
const CACHE=PREFIX+RELEASE.id;
const ASSETS=new Set(RELEASE.assets.map(path=>new URL(path,self.location.origin).href));
self.addEventListener('install',event=>{
 event.waitUntil((async()=>{try{const cache=await caches.open(CACHE);await cache.addAll([...ASSETS].map(url=>new Request(url,{cache:'reload'})));}catch(error){await caches.delete(CACHE);throw error;}})());
});
```

## 只拦截需要处理的 GET 请求

不要使用一个无条件 cache-first 策略覆盖所有请求，尤其是个性化 API、登录和写入请求。公开资源采用 cache-first；页面导航使用 network-first，仅在网络失败时提供离线页。HTTP 404/500 与网络失败含义不同，示例保留服务器正常返回的错误响应，不以旧页面掩盖它们。

```html
<div>
  <section><h3>离线状态</h3><p>网络不可用，当前无法读取实时账户数据。</p><button type="button" data-retry>重新加载</button></section>
</div>
```

```javascript
self.addEventListener('fetch',event=>{
 const req=event.request;const url=new URL(req.url);
 if(req.method!=='GET'||url.origin!==self.location.origin)return;
 if(req.mode==='navigate'){
  event.respondWith((async()=>{try{return await fetch(req);}catch{const cache=await caches.open(CACHE);return await cache.match(new URL(RELEASE.offlinePath,self.location.origin).href)||Response.error();}})());return;
 }
 if(ASSETS.has(url.href)&&!req.headers.has('Range')){
  event.respondWith((async()=>{const cache=await caches.open(CACHE);return await cache.match(req)||fetch(req);})());
 }
});
```

## 为什么 waiting worker 不立即接管旧页面

浏览器默认让旧 worker 继续控制正在使用它的客户端，直到符合激活条件。waiting 状态可以防止旧 HTML 在运行中突然与不兼容的新缓存逻辑组合。直接在 install 中调用 skipWaiting，再在 activate 中 clients.claim，会改变这个默认边界。对于有未保存草稿的后台，通常需要明确的更新提示与用户确认，而不是静默切换。

```html
<div>
  <section><p role="status" data-update>发现新版本</p><button type="button" data-apply>保存工作后更新</button></section>
</div>
```

```javascript
self.addEventListener('message',event=>{
 if(event.data?.type==='ACTIVATE_RELEASE')event.waitUntil(self.skipWaiting());
});
```

## 在确认更新时监控 controllerchange

页面注册 worker 后，如果发现 waiting，展示更新提示；用户确认且已处理草稿后通知等待中的 worker。只有实际 controller 变化才刷新，并且每个页面最多刷新一次。首次安装也可能发生 controllerchange，因此不能把所有 controllerchange 无条件作为升级刷新触发。跨标签页升级仍需兼容旧页面和未保存状态。

```html
<div>
  <section><p data-release-notice hidden>新版已准备好</p><button type="button" data-update-button>立即更新</button><p role="alert" data-update-error></p></section>
</div>
```

```javascript
async function bindUpdate(root,canReload){
 const notice=root.querySelector('[data-release-notice]'),button=root.querySelector('[data-update-button]');const life=new AbortController();let requested=false,reloaded=false;
 const reg=await navigator.serviceWorker.register('/sw.js',{updateViaCache:'none'});
 function show(){notice.hidden=!reg.waiting;button.disabled=!reg.waiting;}
 function watchInstalling(){const worker=reg.installing;worker?.addEventListener('statechange',show,{signal:life.signal});}
 reg.addEventListener('updatefound',watchInstalling,{signal:life.signal});watchInstalling();show();
 button.addEventListener('click',()=>{if(reg.waiting&&canReload()){requested=true;reg.waiting.postMessage({type:'ACTIVATE_RELEASE'});}},{signal:life.signal});
 navigator.serviceWorker.addEventListener('controllerchange',()=>{if(requested&&!reloaded&&canReload()){reloaded=true;location.reload();}},{signal:life.signal});
 return ()=>life.abort();
}
```

```javascript
// 在 activate 中接管已在 scope 内的客户端；旧页面必须能够继续读取其旧版哈希资源。
self.addEventListener('activate',event=>{event.waitUntil(self.clients.claim());});
```

## 清理旧缓存需要考虑跨标签页资源依赖

若新版激活立即删除所有旧缓存，而仍运行旧脚本的另一个标签页稍后请求旧 chunk，就可能失去离线资源。服务器应保留兼容窗口内的历史哈希产物；应用还可以保留一定数量的旧缓存，或在确认旧客户端退出后清理。以下函数只删除已由发布管理器明确判定过期的本应用缓存，不删除整个域的其他应用数据。

```html
<div>
  <section><h3>缓存维护</h3><p>仅清理确认淘汰的应用版本。</p><output data-deleted></output></section>
</div>
```

```javascript
async function deleteRetiredCaches(retiredIds,currentId){
 const allowed=new Set(retiredIds.filter(id=>id!==currentId).map(id=>PREFIX+id));
 const result=[];for(const key of await caches.keys()){if(allowed.has(key)&&await caches.delete(key))result.push(key);}return result;
}
```

## 发布顺序决定旧入口是否仍能加载资源

可靠的部署应先上传新版哈希资源，再发布匹配的 HTML 和 worker，旧哈希资源在过渡期内保留。若 HTML 已引用新 chunk 但新资源还未上传，worker 再完善也无法保证成功加载。服务端 worker 路径和入口文件应采用可重新验证的缓存头；哈希资源才适合不可变缓存。验证真实响应头而不是只观察本地开发环境。

```html
<div>
  <section><h3>发布阶段</h3><ol><li>上传新静态资源</li><li>校验资源可访问</li><li>发布入口与 worker</li><li>过渡期后清理旧资源</li></ol></section>
</div>
```

```javascript
async function verifyReleaseAssets(urls){
 const results=await Promise.allSettled(urls.map(async url=>{const res=await fetch(url,{cache:'reload'});if(!res.ok)throw new Error(`${url}: ${res.status}`);return url;}));
 return results.every(result=>result.status==='fulfilled');
}
```

## 通过浏览器覆盖安装失败与离线回退

测试必须使用真实的 Service Worker 环境。首次访问后确认控制状态；部署第二版时检查等待中的 worker；让一个核心资源返回 404，验证新安装失败且旧版仍工作。再打开两个标签，保存其中一个的草稿后激活新版本，检查另一标签的旧 chunk 能否继续加载。切换离线模式验证导航返回明确的离线页，而不是缓存个人账户响应。

```html
<div>
  <section><h3>升级验收</h3><ul><li>失败版本不接管</li><li>确认更新后刷新</li><li>离线页不含私有数据</li></ul></section>
</div>
```

```javascript
async function currentVersionState(){const registration=await navigator.serviceWorker.getRegistration();return {active:registration?.active?.state,waiting:registration?.waiting?.state,controlled:Boolean(navigator.serviceWorker.controller)};}
```

## 区分故障恢复和普通版本更新

开发人员可以在测试环境注销 registration 并删除测试缓存来恢复初始状态，但不应要求所有生产用户执行这种破坏性操作。普通更新应依靠发布协议和用户可理解的确认界面。若必须紧急修复，仍要验证旧页面兼容以及未完成写入的处理。Service Worker 的目标是提高应用可用性，缓存版本和生命周期必须与服务器发布约定一起设计。

```html
<div>
  <section><h3>测试环境恢复</h3><button type="button" data-reset>注销测试 worker</button><p>仅用于隔离测试站点。</p></section>
</div>
```

```javascript
async function resetTestRegistration(){const reg=await navigator.serviceWorker.getRegistration();if(reg)await reg.unregister();for(const key of await caches.keys())if(key.startsWith(PREFIX))await caches.delete(key);}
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

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<!-- publisher:github-format=3 -->
