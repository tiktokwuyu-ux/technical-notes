# JavaScript WebSocket 实战：实时消息连接、断线重连与数据恢复

实时任务面板和协作应用需要持续接收服务器事件。WebSocket 可以建立双向长连接，但不会自动提供业务级消息确认、重放和断线恢复。本文以任务通知面板为例，将连接生命周期、重连策略和消息一致性分别设计。示例使用与页面同源的相对接口地址，具体消息协议由应用服务端定义。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 把连接状态与任务状态分开

连接断开只能说明当前传输不可用，不能推断任务已经失败。界面分别展示连接状态和最后确认的业务数据，避免把网络问题错误显示成任务执行结果。

```html
<div>
  <section class="live-panel"><h2>任务通知</h2><p data-connection role="status">尚未连接</p><ul data-events></ul></section>
</div>
```

```javascript
function showConnection(panel, text) {
  panel.querySelector('[data-connection]').textContent = text;
}
```

## 2. 建立连接并正确管理事件

从当前页面生成同源 WebSocket 地址。浏览器 WebSocket 支持 ws 与 wss；HTTPS 页面应使用安全连接。这里的 /api/events 是应用示例路径，实际部署需要服务端实现升级握手及认证。

```html
<div>
  <div class="connection-actions"><button type="button" data-connect>连接消息服务</button><button type="button" data-disconnect>断开连接</button></div>
</div>
```

```javascript
function openSocket(path) {
  const endpoint = new URL(path, location.origin);
  if (endpoint.origin !== location.origin) throw new Error('unexpected origin');
  endpoint.protocol = location.protocol === 'https:' ? 'wss:' : 'ws:';
  return new WebSocket(endpoint);
}
```

## 3. 解析消息并验证业务结构

网络输入不能直接视为可信对象。即使 JSON.parse 成功，字段也可能缺失或类型不符。下面的示例协议约定 task.updated 包含安全整数序号和字符串任务标识；不符合协议的消息应丢弃或记录诊断。

```html
<div>
  <section class="message-preview"><h2>最近事件</h2><output data-event-title></output><p data-event-error role="alert"></p></section>
</div>
```

```javascript
function parseTaskEvent(data) {
  if (typeof data !== 'string') return null;
  try {
    const msg = JSON.parse(data);
    if (msg?.type !== 'task.updated' || !Number.isSafeInteger(msg.seq) || msg.seq < 1 || typeof msg.taskId !== 'string') return null;
    return msg;
  } catch { return null; }
}
```

## 4. 使用指数退避与随机抖动

断网后所有客户端如果同时每秒重连，会对恢复中的服务造成压力。采用有上限的指数退避并加入随机抖动。参数是策略配置，不代表固定的最佳时间；服务端要求停止连接时不应继续尝试。

```html
<div>
  <section class="reconnect-status"><p role="status" data-retry-state>等待连接</p><button type="button" data-stop-retry>停止重连</button></section>
</div>
```

```javascript
function retryDelay(attempt, { baseMs, maxMs }) {
  const ceiling = Math.min(maxMs, baseMs * 2 ** Math.min(attempt, 30));
  return Math.floor(Math.random() * ceiling);
}
```

## 5. 建立可停止的重连控制器

把 socket 和定时器放在同一生命周期管理。主动停止时先关闭重连开关，再清理定时器并关闭连接。旧连接的回调需要通过实例身份判断，防止它在新连接建立后修改状态。以下控制器接收业务定义的可重试判断和状态回调。

```html
<div>
  <section class="live-control"><button type="button" data-start-live>开始实时更新</button><button type="button" data-stop-live>停止实时更新</button><p data-live-state role="status"></p></section>
</div>
```

```javascript
function createLiveClient({ path, retry, shouldRetry, onMessage, onState }) {
  let socket = null, timer = null, active = false, attempts = 0;
  function connect() {
    if (!active || socket) return;
    let ws;
    try { ws = openSocket(path); } catch (error) { active = false; onState('error'); return; }
    socket = ws;
    onState('connecting');
    ws.onopen = () => { if (socket === ws) onState('open'); };
    ws.onmessage = event => { if (active && socket === ws) { attempts = 0; onMessage(event.data); } };
    ws.onclose = event => {
      if (socket !== ws) return;
      socket = null;
      onState('closed');
      if (!active || !shouldRetry(event)) { active = false; return; }
      timer = setTimeout(() => { timer = null; connect(); }, retryDelay(attempts++, retry));
    };
  }
  return {
    start() { if (!active) { active = true; attempts = 0; connect(); } },
    stop() { active = false; clearTimeout(timer); timer = null; const ws = socket; socket = null; ws?.close(1000); onState('closed'); }
  };
}
```

## 6. 通过序号识别重复与缺失

若服务端协议为单一事件流提供连续递增序号，客户端可以忽略重复事件并识别缺口。多主题流需要独立序号。检测缺口后暂停增量应用，重新取得快照或请求补发，而不是直接跳到最新序号。

```html
<div>
  <section class="sync-summary"><p>最后确认序号：<output data-last-sequence>0</output></p><p data-gap-warning role="status"></p></section>
</div>
```

```javascript
function classifySequence(last, incoming) {
  if (incoming <= last) return 'duplicate';
  if (incoming !== last + 1) return 'gap';
  return 'next';
}
```

## 7. 重连后恢复业务数据

连接成功不是数据完整的证明。可设计 resume 消息传递最后确认的序号，由服务端返回可重放事件或要求重新获取快照。恢复阶段的新事件应有缓冲与顺序处理规则；浏览器自身不会提供这一协议。

```html
<div>
  <section class="resume-panel"><h2>数据恢复</h2><progress data-resume-progress aria-label="同步进度"></progress><p data-resume-status role="status">正在恢复任务状态</p></section>
</div>
```

```javascript
function requestResume(socket, lastSequence) {
  if (socket.readyState !== WebSocket.OPEN) return false;
  socket.send(JSON.stringify({ type: 'resume', after: lastSequence }));
  return true;
}
```

## 8. 限制发送积压和界面日志数量

传统 WebSocket API 不提供接收侧自动背压控制；发送侧可以查看 bufferedAmount，超过配置上限时暂停非必要发送。接收侧应限制队列与渲染频率，必要时由服务端节流或重建同步。

```html
<div>
  <section class="traffic-status"><h2>消息传输</h2><output data-queued-bytes>0</output><p data-queue-warning role="status"></p></section>
</div>
```

```javascript
function trySend(socket, payload, maxBufferedBytes) {
  if (socket.readyState !== WebSocket.OPEN) return false;
  const message = JSON.stringify(payload);
  const bytes = new TextEncoder().encode(message).byteLength;
  if (socket.bufferedAmount + bytes > maxBufferedBytes) return false;
  socket.send(message);
  return true;
}
```

## 9. 心跳与认证失效要单独处理

浏览器不能直接发送 WebSocket 协议层 ping 帧，应用若需要主动心跳，应与服务端约定消息类型和超时。后台标签页定时器可能被节流，因此不要仅凭单次延迟就判定用户永久离线。认证失效应停止盲目重试并触发重新登录流程。

```html
<div>
  <section class="session-notice"><h2>连接会话</h2><p data-session-state>连接状态待确认</p><button type="button" data-relogin>重新登录</button></section>
</div>
```

## 10. 测试断线、重复和关闭时机

至少测试服务端重启、网络中断、连接建立前停止、断线时卸载页面、重复序号和历史事件无法重放等情况。页面重新可见时可以检查连接状态，但不能在每次 visibilitychange 都创建新连接。

```html
<div>
  <section class="connection-diagnostics"><h2>连接验证</h2><ul><li>主动关闭后不重连</li><li>重复事件只应用一次</li><li>序号缺失时恢复快照</li><li>重连时不清除已确认数据</li></ul></section>
</div>
```

## 总结

可靠的实时应用需要把传输状态、消息协议和业务恢复独立设计。WebSocket 提供连接能力，退避、序号、确认、权限失效及数据重放都必须由应用与服务端共同约定。

- 从党性入手 抓住作风问题本质
- 暴雨暴雪来了！大降温
- 小区禁止外卖上楼 机器人送1次0.99元
- 世界最快高铁列车完成设计定型
- 甲亢哥现身上海跳闪身步
- 国乒将与日本争冠
- “山野系男明星”越来越多
- L-15E高级教练机“回娘家”
- 独居女孩遇害：房东2天后发现异常报警
- 国务院安委会对福建隧道火灾挂牌督办
- 女明星不一定要穿裙子一样漂亮
- 日常接触购物小票会致癌？谣言
- “大巴司机开小门逃跑 没通知乘客”
- 王楚钦爆冲名场面
- 7岁女童叼风车摔倒 木棍直插脖颈
- 重卡女司机在长沙开嗓 唱进全国十强
- 娜扎被裙子勒红了
- 南京通报“女子怀疑大爷偷拍”
- 陆军特战队超萌小摩托全网求同款
- 李乃文：我算计朱瞻基 我是计算基
- 甲亢哥现身上海外滩打太极
- 田曦薇红毯造型像把丝巾裹身上
- 卡卡现身重庆 球迷扛20多斤相框追星
- 这些证书能抵个税
- 娜扎红毯被喊全名的反应
- 物业费涨价 业主该不该交
- 小区飘下大量百元钞票 目击者发声
- 比尔盖茨炮轰马斯克
- 长沙气温狂飙至30℃ 12月穿短袖
- 王楚钦神仙球
- 尖叫之夜田曦薇姜珮瑶撞衫
- 22岁男生爬山失联28天家属发声
- 国乒8-1击败德国队
- 80孃孃团：把生活过成自己喜欢的样子
- 盖茨：AI抢饭碗不是危言耸听
- 已有车主收到特斯拉FSD推送
- 浙江发现万年云湖遗址
- 林允造型被调侃像扑棱蛾子
- 赛前张雪儿子宣誓忘词 台下欢呼打气
- 遇害华人厨师家属发声：捐献其器官
- 薛之谦确诊单耳疲劳性失聪
- 张雨霏打破100米蝶泳短池亚洲纪录
- 22岁男子网购石膏粉自制牙套被卡
- 沈腾和白鹿像过年来串亲戚的
- 尖叫之夜杨紫C位
- 我们可能低估了周杰伦的赚钱能力
- 田曦薇尖叫之夜第三套造型
- 曾加价也要买的国产大众CC正式停产
- 林诗栋蒯曼3比0横扫德国组合
- 美国今年麻疹确诊病例接近7000例

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<!-- publisher:github-format=3 -->
