# React useReducer 实战：复杂组件状态转换与可测试的业务流程

当一个上传面板同时维护文件、进度、错误、取消和重试时，多个 useState 很容易产生互相矛盾的值。useReducer 可以把状态转换集中为纯函数，使事件与界面状态之间的关系更清楚。本文以导入任务为例，采用 TypeScript 判别联合描述业务状态。

## 1. 确定状态而不是布尔变量数量

不要分别维护 isLoading、isSuccess 和 isError 等可能同时为真的变量。导入任务可以处于 idle、running、success 或 error 中的一个状态。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <section aria-label="导入任务">
    <h2>批量导入</h2>
    <p>选择数据文件后开始处理</p>
  </section>
</div>
```

```ts
type State =
  | { status: 'idle' }
  | { status: 'running'; id: string; progress: number }
  | { status: 'success'; count: number }
  | { status: 'error'; message: string };
```

## 2. 为状态转换建立事件协议

事件应表达发生了什么，而非直接描述需要设置哪几个字段。异步进度事件携带任务 ID，使 reducer 能判断它是否仍属于当前操作。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  <button type="button" onClick={startImport}>开始导入</button>
</div>
```

```ts
type Action =
  | { type: 'start'; id: string }
  | { type: 'progress'; id: string; value: number }
  | { type: 'success'; id: string; count: number }
  | { type: 'error'; id: string; message: string }
  | { type: 'reset' };
```

## 3. 编写纯 reducer

reducer 不发送请求、不生成随机值，也不操作 DOM。对旧任务的响应直接返回原状态，可以防止过期事件破坏新流程。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <output aria-live="polite">{state.status}</output>
</div>
```

```ts
function reducer(state: State, action: Action): State {
  if (action.type === 'reset') return { status: 'idle' };
  if (action.type === 'start') return { status: 'running', id: action.id, progress: 0 };
  if (state.status !== 'running' || state.id !== action.id) return state;
  switch (action.type) {
    case 'progress': return { ...state, progress: Math.max(state.progress, Math.min(100, action.value)) };
    case 'success': return { status: 'success', count: action.count };
    case 'error': return { status: 'error', message: action.message };
  }
}
```

## 4. 把状态接入组件

使用 useReducer 初始化状态，视图从 state.status 派生。事件的处理时机和异步请求依旧由组件或业务服务决定。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <button disabled={state.status === 'running'} onClick={startImport}>
    {state.status === 'running' ? '处理中' : '开始'}
  </button>
</div>
```

```tsx
const [state, dispatch] = useReducer(reducer, { status: 'idle' } satisfies State);
```

## 5. 在事件处理器中启动异步操作

请求发生于用户明确点击开始时，通常不必依赖 effect 监听状态再启动。业务服务接收进度回调和取消信号。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <label>选择文件 <input type="file" onChange={selectFile} /></label>
  <button onClick={startImport}>导入文件</button>
</div>
```

```tsx
async function runImport(file: File, signal: AbortSignal) {
  const id = crypto.randomUUID();
  dispatch({ type: 'start', id });
  try {
    const count = await importFile(file, { signal, onProgress: value => dispatch({ type: 'progress', id, value }) });
    dispatch({ type: 'success', id, count });
  } catch (error) {
    if (!signal.aborted) dispatch({ type: 'error', id, message: '导入失败' });
  }
}
```

## 6. 让进度只在运行状态可见

判别联合能够帮助 TypeScript 缩小类型范围，避免在空闲状态读取不存在的进度属性。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  {state.status === 'running' && (
    <progress value={state.progress} max={100} aria-label="导入进度" />
  )}
</div>
```

进度的单位要与服务端或本地任务统一。网络上传完成不一定表示服务端已经解析并写入数据。

## 7. 取消任务并区分本地与远程状态

取消读取后可重置本地视图，但远程任务如果已经开始，可能需要独立取消接口。不要将 abort 当成业务回滚。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  {state.status === 'running' && <button onClick={cancelImport}>取消</button>}
</div>
```

```tsx
function cancelImport() {
  controllerRef.current?.abort();
  dispatch({ type: 'reset' });
}
```

## 8. 错误重试应创建新任务身份

失败状态保留错误信息；重试使用上次选择的文件并生成新的任务标识。是否可以重复提交由接口幂等契约决定。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4f9a787a218b40a582497a6234eb752663a6306b">
  {state.status === 'error' && (
    <section role="alert"><p>{state.message}</p><button onClick={retry}>重试</button></section>
  )}
</div>
```

重试不能复用可能已经过期的 AbortSignal。对于写入请求，服务端应有独立的任务身份或幂等键。

## 9. 独立测试 reducer

纯函数适合做表驱动测试。重点验证非法转换、不同任务的响应和边界进度，而不仅是正常成功流程。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <dl><dt>任务状态</dt><dd>{state.status}</dd></dl>
</div>
```

```ts
const running: State = { status: 'running', id: 'current', progress: 40 };
expect(reducer(running, { type: 'success', id: 'old', count: 10 })).toBe(running);
expect(reducer(running, { type: 'progress', id: 'current', value: 80 })).toEqual({ ...running, progress: 80 });
```

## 10. 明确组件与服务的边界

一个 reducer 适合一个具有内聚性的业务流程，不必把文件读取、列表查询和全局权限都揉进同一状态机。组件卸载时还要取消请求并释放资源。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  {state.status === 'success' && <p role="status">已导入 {state.count} 条记录</p>}
</div>
```

测试界面时验证状态变化、错误信息和取消后的重新开始。React 开发模式可能额外调用纯 reducer 来帮助发现副作用，所以不要在 reducer 里执行一次性动作。

## 总结

useReducer 的核心价值是显式表达状态转换规则。保持 reducer 纯净，将网络操作放到事件或业务服务中，再使用任务身份处理竞态，复杂交互就能具备清晰的数据流与可测试性。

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

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<!-- publisher:github-format=3 -->
