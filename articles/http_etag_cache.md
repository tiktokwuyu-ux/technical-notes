# 前端列表 ETag 条件请求实战：304 响应、缓存隔离与并发刷新

订单后台每隔一段时间刷新列表，若每次都传输整份数据，不仅增加网络开销，还可能导致列表重新渲染。HTTP ETag 为响应表示提供验证器；客户端可使用 If-None-Match 询问表示是否仍有效。下面建立一个显式的内存快照缓存，与浏览器自动 HTTP 缓存区分开来，并处理首次访问、并发刷新和账户切换。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先确认服务器提供的验证器

ETag 是不透明字符串，由服务端生成。它不是更新时间的简单替代，也不需要客户端解析内部哈希。弱验证器带有 W/ 前缀，适用于语义等价的表示验证；不能把它直接用作要求强比较的 If-Match 写入保护。查询列表时应原样保留响应头。

```html
<div>
  <section><h2>订单列表</h2><output data-etag-state></output><button data-refresh type="button">刷新</button></section>
</div>
```

```javascript
function readSnapshot(response,data) {
  return {etag:response.headers.get('ETag'),data,receivedAt:Date.now()};
}
```

## 2. 根据完整查询范围建立缓存键

不同页码、筛选条件和账户可能对应不同表示。仅使用路径 /api/orders 作为缓存键会让第一页数据覆盖第二页，甚至产生账户间的数据泄露。以下键包含账户和规范化参数；对于同一参数的多值顺序具有业务含义的接口，不要随意排序值。

```html
<div>
  <label>订单状态<select data-filter><option value="open">待处理</option><option value="closed">已结束</option></select></label>
</div>
```

```javascript
function orderKey(account,params) {
  const query=new URLSearchParams(params);
  query.sort();
  return JSON.stringify([account,'/api/orders',query.toString()]);
}
```

## 3. 正确区分 304 与 HTTP 错误

Fetch 的 response.ok 只包含 200 到 299。304 不应走普通错误分支，也不能调用 response.json，因为它没有新表示正文。先判断 304，确认存在可复用的旧快照，再返回缓存内容。没有快照时应重新执行不带条件头的请求，或报告协议不一致。

```html
<div>
  <p role="status" data-cache-status>正在检查列表是否变化</p><ul data-orders></ul>
</div>
```

```javascript
async function conditionalRead(url,old,signal) {
  const headers=old?.etag?{'If-None-Match':old.etag}:{};
  const res=await fetch(url,{headers,cache:'no-store',signal});
  if(res.status===304){
    if(!old)throw new Error('304 缺少对应快照');
    return {...old,etag:res.headers.get('ETag')??old.etag};
  }
  if(!res.ok)throw new Error(`HTTP ${res.status}`);
  return readSnapshot(res,await res.json());
}
```

## 4. 不把浏览器缓存和应用缓存混用

普通 fetch 可能通过 HTTP 缓存自动验证资源，脚本看到的是浏览器合并后的有效响应，不一定能直接观察网络中的 304。本文使用 cache:no-store 加显式条件头，便于演示应用缓存逻辑。如果采用浏览器原生缓存，应让 HTTP Cache-Control 和 Vary 管理复用范围，不再维护一份重复快照。

```html
<div>
  <section><h3>缓存诊断</h3><dl><dt>响应来源</dt><dd data-source></dd><dt>列表版本</dt><dd data-version></dd></dl></section>
</div>
```

```javascript
function isOrderList(data){
  return Array.isArray(data?.items)&&data.items.every(item=>typeof item?.number==='string'&&typeof item?.status==='string');
}
```

## 5. 合并同一键的并发刷新

多个组件同时请求同一份列表时，应该共享正在执行的 Promise，而不是分别发送条件请求。以下基础实现使用 URL 作为同一账户生命周期内的键，实际多账户场景须换成上一节的完整键。成功解析后更新缓存，失败时保留原快照供界面明确显示旧数据。

```html
<div>
  <section><button type="button" data-refresh>手动刷新</button><p data-auto-refresh>自动刷新已开启</p><ol id="orders"></ol></section>
</div>
```

```javascript
const snapshots = new Map();
const inflight = new Map();

function refresh(url) {
  if (inflight.has(url)) return inflight.get(url);
  const task = (async () => {
    const old = snapshots.get(url);
    const headers = old?.etag ? {'If-None-Match': old.etag} : {};
    const response = await fetch(url, {headers, cache: 'no-store'});
    if (response.status === 304) {
      if (!old) throw new Error('缺少可复用的响应');
      return {data: old.data, changed: false};
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    snapshots.set(url, {etag: response.headers.get('ETag'), data});
    return {data, changed: true};
  })().finally(() => inflight.delete(url));
  inflight.set(url, task);
  return task;
}

async function updateOrders() {
  const {data, changed} = await refresh('/api/orders');
  if (!changed) return;
  const nodes = data.items.map(order => {
    const row = document.createElement('div');
    row.textContent = `${order.number} · ${order.status}`;
    return row;
  });
  document.querySelector('#orders').replaceChildren(...nodes);
}
```

## 6. 防止旧筛选条件的结果覆盖新页面

请求合并只针对同一缓存键，两个不同筛选项仍可能乱序完成。视图层应记录当前查询的 revision，在响应返回后确认身份。修改筛选时即失效旧视图请求，不能因为旧键命中快照就绕过校验。组件可以共享缓存服务，但其展示身份应当独立。

```html
<div>
  <fieldset><legend>筛选结果</legend><input type="search" data-order-query><output data-result-count></output></fieldset>
</div>
```

```javascript
function makeListView(render,load){
  let revision=0;
  return async function show(key){
    const current=++revision;
    const data=await load(key);
    if(current===revision)render(data);
  };
}
```

## 7. 缓存对象不得被展示代码随意修改

缓存快照可能被多个视图共享。若某个表格直接对 items 调用 sort，另一个视图会读到未经网络更新的排序结果。排序、筛选和格式化应派生新数组；对于复杂对象约定只读类型或显式复制。否则 304 复用旧数据时会带入客户端修改后的内容。

```html
<div>
  <section><h3>显示顺序</h3><button type="button" data-sort>按订单编号排序</button></section>
</div>
```

```javascript
const sorted=[...snapshot.data.items].sort((a,b)=>a.number.localeCompare(b.number));
```

## 8. 写操作后使受影响的读取缓存失效

修改订单状态后，列表、详情和统计接口都可能变化。不要仅删除当前页面的一个键；根据业务范围失效相关查询，并在下一次读取时重新验证。如果有正在执行的旧读请求，使用缓存世代或服务端版本防止其完成后重新写入已失效的数据。

```html
<div>
  <section><button type="button" data-update>更新订单状态</button><p role="status" data-save-state></p></section>
</div>
```

```javascript
function invalidateOrders(cache,account){
  for(const key of cache.keys()){
    const [owner,path]=JSON.parse(key);
    if(owner===account&&path==='/api/orders')cache.delete(key);
  }
}
```

## 9. 用 200、304、错误三种响应做测试

测试服务器先返回 200 和 ETag，再确认下一次请求携带同样的 If-None-Match，随后返回 304。第三次改变服务端内容并返回新的验证器。还要覆盖 500、无验证器的成功响应、无快照的 304 和跨账户切换。不要只看传输体积下降，要验证界面数据完整与正确。

```html
<div>
  <section><h3>条件请求验收</h3><ol><li>首次读取正文</li><li>未修改复用快照</li><li>修改后更新表示</li></ol></section>
</div>
```

```javascript
const cached={etag:'"v1"',data:{items:[]}};
console.assert(cached.etag==='"v1"');
// mock fetch 时断言第二个请求的 If-None-Match 完整保留引号。
```

## 10. 设置容量限制并处理退出登录

内存 Map 不会自动淘汰查询快照。对不断变化的搜索条件设置最大条目数和过期清理；退出登录立即丢弃该账户的缓存和在途请求，防止旧响应进入新会话。条件请求的价值在于减少未变化数据的传输，但它依赖服务端验证器正确、缓存键完整以及视图层的身份保护。

```html
<div>
  <section><h3>缓存范围</h3><output data-cache-count></output><button type="button" data-clear-cache>清除当前列表缓存</button></section>
</div>
```

```javascript
function trimCache(cache,maxEntries){
  while(cache.size>maxEntries)cache.delete(cache.keys().next().value);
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

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<!-- publisher:github-format=3 -->
