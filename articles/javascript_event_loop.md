# JavaScript 事件循环实战：微任务、渲染时机与长任务拆分

前端卡顿并不总是网络问题。一个请求已经返回，按钮却迟迟不能响应，往往与主线程上的任务调度有关。本文从浏览器事件循环出发，设计一个可以逐步观察任务执行顺序的实验页面，再讨论如何拆分耗时计算。各节示例为独立实验或可组合的局部代码，不依赖特定框架。

## 1. 先建立可观察的实验面板

控制台适合确认执行顺序，页面状态则能观察实际反馈。使用一个输出区域记录事件，不要把日志的 DOM 写入本身当作性能基准。

```html
<div>
  <button type="button" data-run>运行实验</button>
  <pre data-trace aria-live="polite"></pre>
</div>
```

```js
const output = document.querySelector('[data-trace]');
const log = text => { output.textContent += `${text}\n`; };
```

## 2. 同步调用为何先完成

事件处理函数进入调用栈后，会执行完当前同步代码才交出控制权。即使定时器的延迟为零，它的回调也只能等待后续任务机会。

```html
<div>
  <button type="button" data-sync>比较同步与定时器</button>
  <output data-sync-result></output>
</div>
```

```js
document.querySelector('[data-sync]').onclick = () => {
  log('A');
  setTimeout(() => log('C'), 0);
  log('B');
};
// 输出 A、B、C
```

## 3. 微任务如何参与调度

Promise 回调和 queueMicrotask 都可以排入微任务队列。当前任务结束后的微任务检查点会处理已经排队的微任务，通常早于下一次定时器回调。

```html
<div>
  <button type="button" data-micro>比较微任务</button>
  <pre data-micro-result></pre>
</div>
```

```js
document.querySelector('[data-micro]').onclick = () => {
  setTimeout(() => log('timer'), 0);
  Promise.resolve().then(() => log('promise'));
  queueMicrotask(() => log('microtask'));
  log('sync');
};
```

## 4. await 并不意味着新线程

await 暂停的是当前 async 函数的后续执行，而不是自动把同步计算送到其他线程。等待已完成的 Promise 也会让后续代码通过异步调度恢复。

```html
<div>
  <button type="button" data-await>观察 await</button>
  <output data-await-state>尚未运行</output>
</div>
```

```js
async function demo() {
  log('before');
  await Promise.resolve();
  log('after');
}
demo();
log('outside');
```

## 5. 为什么状态已经修改却没有绘制

设置文本或类名会改变 DOM 状态，但浏览器未必立刻完成绘制。如果后面紧跟耗时同步循环，用户可能看不到刚刚设置的处理中提示。

```html
<div>
  <button type="button" data-heavy>执行计算</button>
  <p data-heavy-state role="status">空闲</p>
</div>
```

应把耗时计算拆分或移出主线程，而不是在更新提示后直接执行长循环。仅等待 `Promise.resolve()` 不能保证获得新的绘制机会。

## 6. requestAnimationFrame 的用途

动画帧回调通常在浏览器准备下一次绘制时运行，适合合并视觉更新。它不是后台计算接口，回调太重同样会阻塞该帧。

```html
<div>
  <progress data-frame-progress max="100" value="0"></progress>
  <output data-frame-text>0%</output>
</div>
```

```js
function paint(value) {
  requestAnimationFrame(() => {
    document.querySelector('[data-frame-progress]').value = value;
    document.querySelector('[data-frame-text]').textContent = `${value}%`;
  });
}
```

## 7. 按时间预算拆分计算

分批处理比固定每批条数更容易适应不同设备。用 performance.now 测量一批的时间，超出预算后通过新的任务继续执行。下面的预算由调用方提供。

```html
<div>
  <p>分批计算</p>
  <progress data-batch-progress max="1" value="0"></progress>
</div>
```

```js
async function processBatch(items, consume, budgetMs, onProgress) {
  let i = 0;
  while (i < items.length) {
    const start = performance.now();
    do { consume(items[i++]); }
    while (i < items.length && performance.now() - start < budgetMs);
    onProgress(i, items.length);
    if (i < items.length) await new Promise(r => setTimeout(r, 0));
  }
}
```

## 8. 支持用户主动停止

分批循环需要取消机制，否则切换页面后旧计算仍可能继续。将 AbortSignal 传给业务函数，并在每批和必要的内部步骤检查。

```html
<div>
  <button type="button" data-cancel>取消计算</button>
  <p data-cancel-state aria-live="polite"></p>
</div>
```

```js
const controller = new AbortController();
document.querySelector('[data-cancel]').onclick = () => controller.abort();
function checkCancellation() {
  controller.signal.throwIfAborted();
}
```

## 9. 识别微任务饥饿

如果每个微任务都继续创建下一个微任务，浏览器可能长期无法进入下一任务及渲染阶段。批量操作不应该使用无界的递归 queueMicrotask 链。

```html
<div>
  <section aria-label="调度诊断">
    <p>记录每批处理时间和待处理数量</p>
    <output data-queue-size></output>
  </section>
</div>
```

性能面板中重点检查长任务和主线程空档；不要把定时器延迟当成执行耗时。背景标签页的定时器节流也会影响实验。

## 10. 建立可重复的性能测试

使用相同数据规模分别测试同步循环和分批循环。记录总耗时、最长单批耗时及用户输入响应，避免只追求吞吐量而忽略交互体验。

```html
<div>
  <dl>
    <dt>总耗时</dt><dd data-total-ms></dd>
    <dt>最长批次</dt><dd data-max-ms></dd>
    <dt>是否取消</dt><dd data-aborted></dd>
  </dl>
</div>
```

可在测试中注入时间预算和数据处理函数。对于真正 CPU 密集且难以拆分的算法，后台 Worker 是更适合的下一步。

## 总结

事件循环优化的目标不是让每个任务都变成异步，而是控制单次占用主线程的时间。区分微任务、后续任务和渲染机会，再配合测量及取消能力，才能实现稳定的交互反馈。

- 保护好传承好利用好非物质文化遗产
- 中国人真是“走到哪种到哪”
- 05后女大学生反向代购月入6万多
- 圆满成功！神舟二十三号返回全记录
- 3名游客误入婚宴随礼300元入席
- 美国家长骑中国产三蹦子接孩子放学
- 金正恩将访华
- 李在明登山鞋底突然掉了
- “小蓝姐姐”谈美琪扮演者离世
- 黄景瑜800多万点赞神图
- 张杰：我洋气不了
- 谣言扰人心 正道定前程
- “日中永不再战之碑”最该立在东京
- 武汉市委书记调整
- 短剧男主角讨薪2000元
- 路人借吴磊自行车拍照未认出本人
- 女孩模仿男同学只能说一模一样
- 震撼画面！神二十三带回一条金色星河
- 免疫力长期低下 癌症风险会升高
- 今年前冬冷后冬暖
- 美国通胀的火烧到黄金身上
- 向鹏黄友政加盟德甲联赛
- 张本智和27拍极限对轰
- 为何推销电话总能“精准”打来
- 31名工人苯中毒24年后陷工伤认定困局
- 青稚白小纯 沙漠否认火锅局承认
- 世界第1松岛领衔日乒对阵埃及
- 何洁曾说艺人赚钱并不多
- 大城市正在拼命建机场
- 中国男篮不慌不行了
- 混团世界杯勒布伦兄弟出战
- 王楚钦：相信队友但不依赖队友
- 航天员在太空连摸鼻子都可能出错
- 杜特尔特将受审 已记不得家人名字
- IG官宣Assum离队
- 巴航天员吟诵“更上一层楼”获回应
- 航天员着陆后的第一顿热饭菜单
- 坏回暖真来了 南方多省将达30度
- 外国游客砍价 假装离开再求抹零
- 干部“卧底”送外卖 重点在真跑真干
- 混团世界杯：美国vs罗马尼亚
- 广州通报半挂车被拦司机攻击执法人员
- 考编培训乱象调查
- 金价反弹 有人一犹豫多掏近3000元
- 乘客静音车厢打掼蛋 乘务员未制止
- 手游《愤怒的小鸟》将重返中国大陆市场
- 中缅跨国马拉松要求选手须戴定位器
- 明星带货不一定真的是明星带货
- 十余家轮胎企业集体涨价
- 超5亿人爱上 户外运动为何如此火热

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<!-- publisher:github-format=3 -->
