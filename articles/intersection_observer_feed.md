# IntersectionObserver 加载更多实战：游标分页、重复触发与请求恢复

信息流页面常在用户接近列表尾部时加载下一页。若仅监听滚动事件并计算高度，可能产生大量重复查询；但 IntersectionObserver 也不会自动保证分页请求只有一次。下面实现游标分页的记录列表，观察器负责触发时机，分页控制器负责请求身份、结束条件、失败恢复和页面销毁。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先定义游标而不是依赖列表长度

服务端返回 items 和 nextCursor，null 表示没有下一页。游标是服务端生成的不透明值，不能由前端将列表长度转成下一页参数。在数据持续变化的列表中，服务端需定义排序和稳定分页规则，例如时间戳加唯一 ID，避免偏移分页因插入记录产生遗漏。

```html
<div>
  <section><h2>最新记录</h2><ol id="feed"></ol><p id="sentinel" aria-hidden="true"></p></section>
</div>
```

```javascript
function validatePage(page,current){
  return Array.isArray(page?.items)&&page.items.every(x=>typeof x?.title==='string')&&
    (page.nextCursor===null||typeof page.nextCursor==='string'&&page.nextCursor!==current);
}
```

## 2. 观察列表末尾的稳定标记

在列表之后放置独立 sentinel，不要每次追加一项就给该项注册新的观察器。root 为 null 时使用视口；如果列表位于可滚动区域，应传入真正的滚动根节点。rootMargin 可扩大触发范围，提前加载是交互优化，而非服务端分页规则。

```html
<div>
  <section data-feed-panel><ol data-items></ol><span data-sentinel aria-hidden="true"></span><button type="button" data-more>加载更多</button></section>
</div>
```

```javascript
const observer=new IntersectionObserver(entries=>{
  if(entries.some(entry=>entry.isIntersecting))void loadMore();
},{root:null,rootMargin:'0px 0px 200px 0px'});
```

## 3. 使用请求锁处理观察器和按钮同时触发

同一个 sentinel 可能经历多次进入和离开，用户也可能同时点击加载按钮。在发送请求前同步设置 loading，不能等 await 后才加锁。请求失败时释放锁，但不立即无限重试；保留明确的手动恢复入口。结束状态应独立于 loading。

```html
<div>
  <section><button id="more" type="button">加载更多</button><p id="status" role="status"></p></section>
</div>
```

```javascript
let loading=false,ended=false;
function canLoad(){return !loading&&!ended;}
```

## 4. 安全追加数据并限制重复记录

追加 DOM 时使用 textContent，不把接口文字拼成 HTML。若服务器协议提供稳定 id，可按 id 去重；去重集合需要与保留的数据范围一致，不能无限增长。游标应该在本页数据成功处理后才推进，否则解析或渲染失败会跳过页面。

```html
<div>
  <ol data-feed-items aria-label="已加载记录"></ol>
</div>
```

```javascript
function appendItems(list,items){
  const fragment=document.createDocumentFragment();
  for(const item of items){const li=document.createElement('li');li.textContent=item.title;fragment.append(li);}
  list.append(fragment);
}
```

## 5. 组合观察、分页与生命周期

下面基础控制器使用 cursor、loading 和 ended 组织请求。请求期间取消观察 sentinel，成功后才重新观察；失败保留按钮供重试。验证接口响应后再写入 DOM，卸载时取消网络读取和观察器。若列表可能重置筛选条件，应创建独立控制器或增加查询世代。

```html
<div>
  <section><ol id="feed"></ol><p id="sentinel" aria-hidden="true"> </p><button id="more" type="button">加载更多</button><p id="status" role="status"></p></section>
</div>
```

```javascript
const feed = document.querySelector('#feed');
const sentinel = document.querySelector('#sentinel');
const more = document.querySelector('#more');
const status = document.querySelector('#status');
const lifetime = new AbortController();
let cursor = ''; // 首次请求约定
let loading = false, ended = false;

const observer = new IntersectionObserver(entries => {
  if (entries.some(entry => entry.isIntersecting)) void loadMore();
}, {root: null, rootMargin: '0px 0px 240px 0px'});

async function loadMore() {
  if (loading || ended || lifetime.signal.aborted) return;
  loading = true;
  more.disabled = true;
  observer.unobserve(sentinel);
  status.textContent = '加载中';
  let succeeded = false;
  try {
    const r = await fetch('/api/feed?' + new URLSearchParams({cursor}), {
      signal: lifetime.signal
    });
    if (!r.ok) throw new Error('加载失败');
    const page = await r.json();
    if (lifetime.signal.aborted) return;
    if (!Array.isArray(page.items) ||
        !page.items.every(item => typeof item?.title === 'string') ||
        !(page.nextCursor === null || typeof page.nextCursor === 'string') ||
        (page.nextCursor !== null && page.nextCursor === cursor))
      throw new Error('分页响应无效');
    const fragment = document.createDocumentFragment();
    for (const item of page.items) {
      const row = document.createElement('div');
      row.textContent = item.title;
      fragment.append(row);
    }
    feed.append(fragment);
    cursor = page.nextCursor;
    ended = cursor === null;
    succeeded = true;
    status.textContent = ended ? '已到底部' : '';
  } catch (error) {
    if (!lifetime.signal.aborted) status.textContent = '加载失败，请点击重试';
  } finally {
    loading = false;
    more.disabled = ended || lifetime.signal.aborted;
    if (succeeded && !ended && !lifetime.signal.aborted)
      observer.observe(sentinel);
  }
}
more.addEventListener('click', loadMore, {signal: lifetime.signal});
observer.observe(sentinel);

function dispose() {
  lifetime.abort();
  observer.disconnect();
}
```

## 6. 处理第一页不足一屏的情况

第一页记录较少时 sentinel 可能始终可见。重新观察通常会产生初始交叉通知，从而继续加载后续页。应设置合理的自动预加载预算，避免异常接口连续返回空 items 和非空新游标时快速遍历整个数据集。协议允许空页时也应明确是否继续扫描。

```html
<div>
  <section><output data-auto-pages></output><p>达到自动加载预算后可手动继续。</p></section>
</div>
```

```javascript
function autoBudget(maxPages){let pages=0;return ()=>pages++<maxPages;}
```

## 7. 更换筛选条件时清除旧查询身份

用户切换分类后，不应将之前分类的异步响应追加到新列表。销毁旧控制器、清空列表、重置游标，再为新查询创建观察器。即使旧请求在取消前已经返回，写入前仍应验证 controller 或 generation。分页缓存可独立存在，不代表当前视图可以直接追加。

```html
<div>
  <label>记录分类<select data-category><option value="all">全部</option><option value="system">系统</option></select></label>
</div>
```

```javascript
let disposeFeed=()=>{};
function resetFeed(list,create,query){disposeFeed();list.replaceChildren();disposeFeed=create(query);}
```

## 8. 保留键盘可操作的加载入口

自动加载不是唯一操作方式。按钮可在观察器不支持、网络失败或自动加载预算用完时继续工作。新增内容后不应无条件移动焦点；如果加载操作改变结果数量，使用简洁状态提示。页面需要访问底部操作时，不能让无限追加不断将底部推远。

```html
<div>
  <button type="button" data-more>加载下一页</button><p role="status" data-count>尚未加载</p><footer><a href="/archive">查看归档列表</a></footer>
</div>
```

```javascript
if(typeof IntersectionObserver!=='function'){
  document.querySelector('[data-more]').hidden=false;
  // 手动按钮继续调用同一分页函数。
}
```

## 9. 用人工触发测试请求锁和终止

测试使用延迟响应：同时触发观察回调和按钮，应只有一个在途请求。随后返回 nextCursor=null，观察器不再请求；失败时保持旧游标。测试重复游标、无效响应、筛选切换后旧响应晚到以及组件销毁。服务器日志或网络请求计数可验证实际发出的请求数量。

```html
<div>
  <section><h3>分页验收</h3><ol><li>并发触发只发一次</li><li>失败后仍可重试</li><li>最后一页不再请求</li></ol></section>
</div>
```

```javascript
// 使用可控 Promise 的 fetch mock，在第一次请求未完成时调用两次 loadMore。
// 断言 mock.calls.length === 1，再返回 nextCursor: null。
```

## 10. 评估长时间使用的列表保留成本

IntersectionObserver 解决触发检测，不会自动减少 DOM 或内存占用。数千条历史记录仍可能影响交互；可设置分页保留上限、归档入口或按需卸载旧页面，同时考虑焦点与用户回看需求。根据真实数据规模选择方案，不把分页触发 API 等同于完整的列表性能优化。

```html
<div>
  <section><p data-retained-count></p><button type="button" data-archive>查看更早记录</button></section>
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

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<!-- publisher:github-format=3 -->
