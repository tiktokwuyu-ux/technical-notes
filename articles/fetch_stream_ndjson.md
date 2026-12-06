# Fetch 读取 NDJSON 流：UTF-8 分片、半行解析、背压与断流恢复

日志查看器希望在后台不断产生事件时逐条显示，而不是等待整个响应体结束。普通 response.json 需要完整 JSON 文档；NDJSON 约定每行是一个 JSON 值，适合增量读取。本文以同源日志接口为例，处理网络分片、文本解码、记录上限及取消行为。服务端需要采用对应流式协议并实际刷新输出。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 确认传输格式和数据契约

HTTP chunk、ReadableStream 的 chunk 与业务记录不是同一单位。一条 JSON 可能跨多个 chunk，也可能一个 chunk 包含十条记录；不能按网络分片直接 JSON.parse。约定每条记录使用 UTF-8、换行结尾，包含 eventId、level、message，连接结束时允许最后一行没有换行。

```html
<div>
  <section aria-label="流式日志"><h2>实时日志</h2><ol data-log-list></ol><p role="status" data-connection></p></section>
</div>
```

```javascript
function validRecord(value) {
  return value && typeof value.eventId==='string' && typeof value.message==='string' &&
    ['debug','info','warn','error'].includes(value.level);
}
```

## 2. 检查响应状态与可读流

Fetch 在 HTTP 404 时通常不会拒绝 Promise，因此必须检查 response.ok。响应体可能为空，且 body 一旦被 reader 锁定，就不能同时调用 response.text 或 response.json。明确这个函数拥有 reader 直至退出，并保证在 finally 释放锁。

```html
<div>
  <section><button type="button" data-connect>建立日志连接</button><output data-http-state></output></section>
</div>
```

```javascript
async function openStream(signal) {
  const response=await fetch('/api/logs/stream',{signal,headers:{Accept:'application/x-ndjson'}});
  if (!response.ok || !response.body) throw new Error(`流不可用：${response.status}`);
  return response.body;
}
```

## 3. 增量解码避免中文字符损坏

UTF-8 多字节字符可能恰好跨越两个 chunk。为每条连接创建一个 TextDecoder，对每次数据使用 stream:true，让解码器保留尚未完成的字节序列；读完时调用不带参数的 decode 刷新。fatal:true 用于明确拒绝无效编码，不能把乱码静默当成正常日志。

```html
<div>
  <p data-decoder-status>UTF-8 文本解码</p><output data-invalid-records></output>
</div>
```

```javascript
const encoder=new TextEncoder();
const bytes=encoder.encode('日志');
const decoder=new TextDecoder('utf-8',{fatal:true});
const result=decoder.decode(bytes.slice(0,1),{stream:true})+
  decoder.decode(bytes.slice(1),{stream:true})+decoder.decode();
console.assert(result==='日志');
```

## 4. 为尚未结束的行设置容量限制

每次解码后只解析完整行，余下的文本留待下一次读取。应限制单行长度，防止异常接口无限发送没有换行的数据；示例限制以 JavaScript 字符串长度为单位，不是网络字节数。生产中还应在网关和服务端限制记录字节大小。忽略空行，但格式错误记录应明确触发协议错误。

```html
<div>
  <section><h3>解析状态</h3><dl><dt>已解析记录</dt><dd data-parsed></dd><dt>协议错误</dt><dd data-errors></dd></dl></section>
</div>
```

```javascript
function parseLine(line, maxLength) {
  if (line.length>maxLength) throw new Error('日志记录过长');
  if (!line.trim()) return null;
  const value=JSON.parse(line);
  if (!validRecord(value)) throw new Error('日志记录格式无效');
  return value;
}
```

## 5. 用异步生成器实现记录读取

生成器在 yield 时暂停，因此调用方可以逐条消费，而不是让解析层创建无界记录队列。下面将读取、解码、分行及释放资源组合为一个函数。每个 chunk 的完整行在 yield 之后继续处理，最后一行按协议解析；读者提前退出时 finally 会尝试取消 reader 并释放锁。

```html
<div>
  <section><h3>记录消费</h3><ol data-log-list aria-label="接收到的事件"></ol></section>
</div>
```

```javascript
async function* readRecords(stream,{maxLine=256*1024}={}) {
  const reader=stream.getReader();
  const decoder=new TextDecoder('utf-8',{fatal:true});
  let pending='';
  function* drain(final=false) {
    const lines=pending.split('\n');
    pending=lines.pop() ?? '';
    if (pending.length>maxLine) throw new Error('未结束的行过长');
    if (final && pending) {lines.push(pending);pending='';}
    for (const line of lines) {
      const value=parseLine(line,maxLine);
      if(value!==null) yield value;
    }
  }
  try {
    while(true) {
      const {value,done}=await reader.read();
      if(done) break;
      pending+=decoder.decode(value,{stream:true});
      yield* drain();
    }
    pending+=decoder.decode(); yield* drain(true);
  } finally {
    try {await reader.cancel();} catch { /* 已关闭或出错 */ }
    reader.releaseLock();
  }
}
```

## 6. 控制页面保留的记录和渲染开销

实时日志如果每秒持续追加 DOM 节点，数小时后可能使界面明显变慢。先限定保留条目数，再根据实际吞吐决定是否批量渲染。以下消费函数每次只保留最近 N 条，使用 textContent 输出；页面需要记录全部历史时，应由服务器提供独立分页查询，不把无限列表留在浏览器中。

```html
<div>
  <ol data-log-list aria-label="最近日志"></ol><p data-retention>仅展示最近记录</p>
</div>
```

```javascript
function appendRecord(list, record, limit) {
  const row=document.createElement('li');
  row.dataset.eventId=record.eventId;
  row.textContent=`[${record.level}] ${record.message}`;
  list.append(row);
  while(list.childElementCount>limit) list.firstElementChild.remove();
}
```

## 7. 取消连接与组件身份保护

用户点击停止时终止 fetch 的 signal，读流可能拒绝。旧连接的 finally 不应修改新连接的状态，尤其是用户连续点击停止、启动。下面使用 session 对象引用判断当前连接，主动停止显示明确状态；自然结束与错误退出分别记录，不把正常结束伪装成一直在线。

```html
<div>
  <section><button type="button" data-start>开始监听</button><button type="button" data-stop>停止监听</button><p role="status" data-state></p></section>
</div>
```

```javascript
function makeLogSession(list,status) {
  let current;
  function stop() {const old=current;current=undefined;old?.abort();status.textContent='已停止';}
  async function start() {
    stop(); const controller=current=new AbortController();
    status.textContent='连接中';
    try {
      const stream=await openStream(controller.signal);
      if(current!==controller)return;
      status.textContent='接收中';
      for await(const record of readRecords(stream)) {
        if(current!==controller)break;
        appendRecord(list,record,500);
      }
      if(current===controller)status.textContent='流已结束';
    } catch {
      if(current===controller)status.textContent='连接或解析失败';
    } finally {if(current===controller)current=undefined;}
  }
  return {start,stop};
}
```

## 8. 断流后的恢复由服务端游标决定

重新请求流接口并不自动恢复未接收记录。若业务要求不丢事件，服务器需支持 after 游标或其他明确的恢复机制，并定义游标过期后的补偿查询。客户端按事件身份去重时仍要限制集合大小。显示最后已处理的事件标识，不能用本地到达时间替代服务端顺序。

```html
<div>
  <section><dl><dt>最后处理事件</dt><dd data-last-event></dd></dl><button type="button" data-resume>重新连接</button></section>
</div>
```

```javascript
function streamPath(after) {
  const query=new URLSearchParams();
  if(after)query.set('after',after);
  return '/api/logs/stream?'+query;
}
```

## 9. 用人工分片测试解析器

构造 ReadableStream，不依赖真实网络，就可以在每个字节位置切分样本，包括中文、换行和 JSON 转义。检查一块多行、最后一行无换行、空行、无效编码和超长未结束行。提前 break 后还需确认 reader 已解除锁；不要只测试一次正常完整响应。

```html
<div>
  <section><h3>分片验收</h3><output data-test-state>等待执行解析测试</output></section>
</div>
```

```javascript
const sample=new TextEncoder().encode('{"eventId":"1","level":"info","message":"中文"}\n');
const testStream=new ReadableStream({start(controller){
  for(const byte of sample)controller.enqueue(Uint8Array.of(byte));
  controller.close();
}});
const received=[];
for await(const item of readRecords(testStream))received.push(item);
console.assert(received.length===1 && received[0].message==='中文' && !testStream.locked);
```

## 10. 排查浏览器迟迟收不到首条日志

如果服务端持续产生事件但浏览器直到连接关闭才收到内容，先检查服务端是否刷新响应、反向代理是否缓冲以及压缩层是否累积数据。客户端 read 调用本身不能强制代理立即转发字节。选择 NDJSON、SSE 或 WebSocket 应由交互方向与恢复语义决定；本例只实现单向 HTTP 流，并明确由调用方负责重连策略。

```html
<div>
  <section><h3>连接诊断</h3><dl><dt>首条记录时间</dt><dd data-first-record></dd><dt>连接状态</dt><dd data-state></dd></dl></section>
</div>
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

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<!-- publisher:github-format=3 -->
