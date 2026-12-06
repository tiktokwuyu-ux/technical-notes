# JavaScript 批量请求并发控制实战：任务池、失败隔离、取消与结果对账

后台批量校验商品时，用户可能一次选择几百条记录。如果直接对数组执行 map(fetch)，请求会集中发出；逐条 await 又会把所有网络等待串行化。本文实现一个带并发上限的任务池，业务接口定义为 POST /api/products/check，返回单条商品校验结果。接口为示例契约，需要由实际服务端实现。各节 HTML 是独立界面片段，JavaScript 实现按函数逐步组合。

## 1. 区分并发上限与请求速率

并发限制描述尚未完成的任务数量，并不能直接限制一秒钟发送多少次请求。若接口瞬间完成，即使并发上限为二，也可能产生很高的请求速率。先明确服务端的并发容量、限流策略与批量接口能力；这里假定每条校验都有独立结果，并要求保持输入顺序。不要把浏览器的连接池当成业务调度器，因为 HTTP/2 多路复用与应用层资源占用是不同问题。

```html
<div>
  <form data-batch-form>
    <label>并发上限 <input name="limit" type="number" min="1" max="10" value="3" required></label>
    <button type="submit">开始校验</button>
  </form>
</div>
```

```javascript
function validateLimit(value) {
  if (!Number.isInteger(value) || value < 1 || value > 10) {
    throw new RangeError('并发上限必须在 1 到 10 之间');
  }
  return value;
}
```

## 2. 为每个任务保留独立身份

不能把商品编号同时作为任务唯一键，用户可能重复选中同一编号，或者同一商品需要验证多个版本。任务以数组下标保存本次输入位置，另保留商品编号供业务查询。校验结果需要区分成功、失败和取消；成功是传输与协议层完成，不代表商品本身符合规则。后续导出与重试以任务身份进行关联，不依赖界面排序。

```html
<div>
  <table>
    <caption>批次明细</caption>
    <thead><tr><th>序号</th><th>商品编号</th><th>校验状态</th></tr></thead>
    <tbody data-task-rows></tbody>
  </table>
</div>
```

```typescript
type Task = { index: number; productId: string };
type Outcome<T> =
  | { task: Task; status: 'fulfilled'; value: T }
  | { task: Task; status: 'rejected'; reason: string }
  | { task: Task; status: 'cancelled' };
```

## 3. 固定数量的 worker 领取下一项

任务池不需要为每个输入提前创建等待中的 Promise。创建至多 limit 个异步循环，每次取走一个下标并等待该项完成。JavaScript 在同一线程中运行同步语句，领取下标的操作在首次 await 前完成，因此不会有两个循环取到相同位置。该实现针对单个执行环境，不应直接推导出多个 Worker 或多个标签页共享内存也具备相同安全性。

```html
<div>
  <section aria-label="任务池状态">
    <p>运行中：<output data-running>0</output></p>
    <p>等待中：<output data-queued>0</output></p>
  </section>
</div>
```

```javascript
async function runPool(ids, limit, check, { signal, onProgress = () => {} }) {
  validateLimit(limit);
  const tasks = ids.map((productId, index) => ({ index, productId }));
  const results = new Array(tasks.length);
  let cursor = 0;
  let active = 0;
  let finished = 0;
  const report = () => {
    try { onProgress({ active, finished, total: tasks.length }); }
    catch (error) { console.error('进度回调失败', error); }
  };
  async function worker() {
    while (!signal.aborted && cursor < tasks.length) {
      const task = tasks[cursor++];
      active++;
      report();
      try {
        const value = await check(task.productId, signal);
        results[task.index] = signal.aborted
          ? { task, status: 'cancelled' }
          : { task, status: 'fulfilled', value };
      } catch (error) {
        results[task.index] = signal.aborted
          ? { task, status: 'cancelled' }
          : { task, status: 'rejected', reason: String(error) };
      } finally {
        active--;
        finished++;
        report();
      }
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, tasks.length) }, worker));
  for (const task of tasks) {
    results[task.index] ??= { task, status: 'cancelled' };
  }
  return results;
}
```

## 4. 将 HTTP 与业务结果分层

fetch 收到 400 或 503 时通常仍然返回 Response，并不是所有 HTTP 错误都进入 catch。如果不判断 response.ok，任务池会把错误页面解析失败或错误 JSON 当作普通数据。这里约定响应对象包含 boolean 类型的 valid 和字符串数组 issues。服务端业务拒绝与网络失败在界面中应该分别展示，否则运营人员会误把网络故障解释为商品资料不合格。

```html
<div>
  <section aria-label="校验详情">
    <p data-product-result></p>
    <ul data-validation-issues></ul>
  </section>
</div>
```

```javascript
class HttpError extends Error {
  constructor(status, retryAfter) {
    super(`HTTP ${status}`);
    this.status = status;
    this.retryAfter = retryAfter;
  }
}
async function checkProduct(productId, signal) {
  const response = await fetch('/api/products/check', {
    method: 'POST', signal,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ productId })
  });
  if (!response.ok) throw new HttpError(response.status, response.headers.get('Retry-After'));
  const data = await response.json();
  if (typeof data?.valid !== 'boolean' || !Array.isArray(data.issues) ||
      !data.issues.every(x => typeof x === 'string')) {
    throw new Error('响应格式错误');
  }
  return data;
}
```

## 5. 重试必须受接口契约约束

网络中断时客户端不一定知道服务端是否已经完成操作，因此不能对所有 POST 无条件重试。本例仅在服务端明确校验接口无副作用时允许对 429、503 有限重试。Retry-After 可能是秒数或 HTTP 日期，不应只按整数解析。退避等待也占用一个任务槽位，能够避免失败任务持续冲击接口；更复杂的调度可以把等待任务移入专门的延迟队列。

```html
<div>
  <fieldset>
    <legend>临时故障处理</legend>
    <label><input type="checkbox" data-retry-enabled> 允许有限重试</label>
    <output data-retry-status></output>
  </fieldset>
</div>
```

```javascript
function delay(ms, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) return reject(signal.reason);
    const abort = () => { clearTimeout(timer); reject(signal.reason); };
    const timer = setTimeout(() => {
      signal.removeEventListener('abort', abort);
      resolve();
    }, ms);
    signal.addEventListener('abort', abort, { once: true });
  });
}
function retryDelay(header, attempt) {
  if (header !== null) {
    const seconds = Number(header);
    const ms = header.trim() && Number.isFinite(seconds)
      ? seconds * 1000 : Date.parse(header) - Date.now();
    if (Number.isFinite(ms)) return Math.max(0, ms);
  }
  return 500 * 2 ** attempt + Math.random() * 250;
}
async function checkWithRetry(id, signal) {
  for (let attempt = 0; ; attempt++) {
    try { return await checkProduct(id, signal); }
    catch (error) {
      if (signal.aborted || attempt >= 2 || ![429, 503].includes(error.status)) throw error;
      const wait = retryDelay(error.retryAfter, attempt);
      if (wait > 60_000) throw error;
      await delay(wait, signal);
    }
  }
}
```

## 6. 取消正在运行和等待中的任务

取消按钮不仅要阻止新任务领取，还需要把 AbortSignal 传到当前的请求和退避等待。任务池会等待所有 worker 退出后统一产生结果，因此取消发出和取消完成是两个不同的时间点。业务操作可能早已在服务器上结束，取消客户端读取不能作为远程事务回滚的证据。需要真正撤销远程操作时，必须让服务端提供独立的取消协议。

```html
<div>
  <button type="button" data-cancel disabled>取消批次</button>
  <p role="status" data-cancel-state></p>
</div>
```

```javascript
let currentController = null;
function cancelBatch() {
  if (!currentController) return;
  currentController.abort();
  document.querySelector('[data-cancel-state]').textContent = '正在停止领取新任务';
}
document.querySelector('[data-cancel]').addEventListener('click', cancelBatch);
```

## 7. 按完成数量显示进度而非发送数量

发送请求的次数不适合做进度分母，因为重试会增加实际请求总数。任务池以输入任务数量为分母，每条任务只在终态记录一次。取消后未领取的任务直接归为 cancelled，最终对账时也计入已归档数量；运行过程中不应宣称它们已经完成。空数组应展示无需处理的状态，而不是将 progress 设置为 max 等于零。

```html
<div>
  <label>已处理任务 <progress data-batch-progress max="1" value="0"></progress></label>
  <output data-batch-count aria-live="polite"></output>
</div>
```

```javascript
function updateProgress({ finished, total }) {
  const progress = document.querySelector('[data-batch-progress]');
  progress.max = Math.max(1, total);
  progress.value = finished;
  document.querySelector('[data-batch-count]').textContent = `${finished}/${total}`;
}
```

## 8. 统一输出与对账

Promise 完成的先后顺序不能代表输入顺序。任务池返回固定下标的数组，导出时可直接依据 task.index 恢复用户选择的顺序。统计成功任务时还需要区分 valid 为 true 与 false；失败任务只有明确原因才便于人工补偿。不要用一个过滤条件把所有非成功项都删除，这会使任务数无法与原始输入进行核对。

```html
<div>
  <dl>
    <dt>符合规则</dt><dd data-pass></dd>
    <dt>不符合规则</dt><dd data-invalid></dd>
    <dt>请求失败</dt><dd data-failed></dd>
    <dt>取消</dt><dd data-cancelled></dd>
  </dl>
</div>
```

```javascript
function summarize(results) {
  const summary = { pass: 0, invalid: 0, failed: 0, cancelled: 0 };
  for (const result of results) {
    if (result.status === 'fulfilled') summary[result.value.valid ? 'pass' : 'invalid']++;
    else if (result.status === 'rejected') summary.failed++;
    else summary.cancelled++;
  }
  return summary;
}
```

## 9. 把批次接入页面事件

开始按钮应在整个批次活动期间保持禁用，不能等第一条请求返回才建立运行状态。否则连续两次点击会创建两个独立任务池，每个池都遵守自身限制但总请求数量翻倍。下面的绑定函数接受输入数据获取与渲染函数，实际页面应把它们注入，而非让任务池直接依赖表格组件。finally 中恢复控件，避免错误导致按钮永久不可用。

```html
<div>
  <form data-run-form>
    <label>并行任务数 <input name="limit" type="number" value="3" min="1" max="10" required></label>
    <button type="submit">执行</button>
  </form>
</div>
```

```javascript
function bindBatch(form, getIds, renderResults) {
  const start = form.querySelector('button[type=submit]');
  const cancel = document.querySelector('[data-cancel]');
  form.addEventListener('submit', async event => {
    event.preventDefault();
    if (currentController) return;
    const limit = validateLimit(Number(new FormData(form).get('limit')));
    const controller = new AbortController();
    currentController = controller;
    start.disabled = true;
    cancel.disabled = false;
    try {
      const results = await runPool(getIds(), limit, checkProduct, {
        signal: controller.signal, onProgress: updateProgress
      });
      updateProgress({ finished: results.length, total: results.length });
      renderResults(results, summarize(results));
    } catch (error) {
      document.querySelector('[data-cancel-state]').textContent = String(error);
    } finally {
      currentController = null;
      start.disabled = false;
      cancel.disabled = true;
    }
  });
}
```

## 10. 用可控的异步任务验证并发上限

测试不能只观察网络面板中的请求数量，因为请求可能由缓存、连接复用或代理合并。直接注入一个可控的 check，统计进入与退出时的 active 值，可验证任务池本身。还应覆盖空数组、失败任务不影响后续任务、提前取消、活动任务取消以及结果顺序。下面是可在支持 AbortController 的 JavaScript 环境运行的最小断言示例，使用已定义的 runPool 与 delay，不依赖线上服务。

```html
<div>
  <section aria-label="验收项目">
    <ul><li>最大运行数不超过配置</li><li>单条失败不会丢失其他结果</li><li>取消后停止领取</li></ul>
  </section>
</div>
```

```javascript
async function testPool() {
  let active = 0, peak = 0;
  const controller = new AbortController();
  const fake = async (id, signal) => {
    peak = Math.max(peak, ++active);
    try {
      await delay(id === 'a' ? 30 : 5, signal);
      if (id === 'b') throw new Error('fixture failure');
      return { valid: true, issues: [] };
    } finally { active--; }
  };
  const results = await runPool(['a', 'b', 'c'], 2, fake, { signal: controller.signal });
  if (peak !== 2 || results.length !== 3 || results[1].status !== 'rejected' ||
      results[2].task.productId !== 'c') throw new Error('任务池验收失败');
  controller.abort();
  const cancelled = await runPool(['d'], 2, fake, { signal: controller.signal });
  if (cancelled[0].status !== 'cancelled') throw new Error('取消验收失败');
}
```

## 总结

批量任务的可维护性取决于并发资源、任务身份和终态结果能否被独立验证。先用固定 worker 数量解决请求洪峰，再按服务端契约决定是否重试，最后通过对账结果和测试确保取消或失败不会丢失记录。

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

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<!-- publisher:github-format=3 -->
