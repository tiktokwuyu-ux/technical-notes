# React Suspense 实战：组件按需加载、错误边界与交互等待

管理后台往往包含图表、富文本编辑器和大型配置面板。如果所有模块都在首屏引入，初始 JavaScript 体积和解析成本会增加。React lazy 与 Suspense 可以将部分组件延迟加载。本文关注客户端代码拆分及加载失败处理，不讨论服务端渲染。

## 1. 决定哪些模块值得拆分

拆分应围绕用户是否立即需要某项功能。首屏核心按钮不适合延迟；用户点击后才打开的图表配置面板更适合独立加载。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <section><h2>分析工作台</h2><button onClick={() => setShowChart(true)}>打开详细图表</button></section>
</div>
```

## 2. 在模块顶层声明 lazy 组件

lazy 接收返回模块 Promise 的函数。默认导出必须是 React 组件。不要在普通组件函数内部反复声明 lazy，否则组件身份可能变化并重置状态。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  {showChart && <LazyChart reportId={reportId} />}
</div>
```

```tsx
import { lazy } from 'react';
const LazyChart = lazy(() => import('./ChartPanel'));
```

## 3. 给延迟模块设置局部 Suspense 边界

Suspense 的 fallback 应尽量靠近需要等待的组件。将整个页面放在一个边界中，可能使原本可用的导航也被加载提示替换。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <section aria-label="图表区">
    <Suspense fallback={<p role="status">正在加载图表模块</p>}>
      <LazyChart reportId={reportId} />
    </Suspense>
  </section>
</div>
```

## 4. 正确设计加载占位

骨架屏应保留与实际组件相近的布局尺寸，避免模块加载后界面突然跳动。装饰骨架不应该被辅助技术当作大量真实内容朗读。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <section aria-busy="true" aria-label="加载图表">
    <div className="chart-skeleton" aria-hidden="true" />
    <span role="status">图表加载中</span>
  </section>
</div>
```

```css
.chart-skeleton { min-block-size: 18rem; background: #eef2f7; border-radius: .5rem; }
```

## 5. 模块加载失败需要错误边界

Suspense 负责等待，不负责渲染错误后的恢复。动态 import 拒绝时应由 Error Boundary 捕获，提供可理解的错误信息。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <ModuleErrorBoundary>
    <Suspense fallback={<p>加载配置模块</p>}><LazyChart reportId={reportId} /></Suspense>
  </ModuleErrorBoundary>
</div>
```

```tsx
class ModuleErrorBoundary extends React.Component<React.PropsWithChildren, { failed: boolean }> {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  render() {
    return this.state.failed ? <p role="alert">模块加载失败，请刷新页面后重试</p> : this.props.children;
  }
}
```

## 6. 不要假设重置边界就能重新下载模块

React lazy 会缓存加载 Promise 及其结果。若动态 import 已失败，仅切换组件 key 不保证重新发起网络请求。应根据部署策略提供重新加载页面或明确模块重试机制。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <section role="alert"><p>当前模块暂不可用</p><button onClick={() => location.reload()}>重新加载页面</button></section>
</div>
```

## 7. 适当预加载高概率使用的模块

当用户将鼠标移到展开按钮或键盘焦点进入时，可提前加载模块以缩短等待。但不要无条件预取所有功能。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/9230820adc2173383c177b3abd09fd51a5c65e47">
  <button onPointerEnter={preloadChart} onFocus={preloadChart} onClick={() => setShowChart(true)}>查看图表</button>
</div>
```

```ts
const loadChart = () => import('./ChartPanel');
const LazyChart = lazy(loadChart);
function preloadChart() { void loadChart().catch(() => {}); }
```

## 8. 使用独立边界保持其他交互

图表和报表编辑器可能相互独立，应该分别等待。多个边界可以让用户在一个区域加载时继续操作另一个区域。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <section>
    <Suspense fallback={<p>加载图表</p>}><LazyChart reportId={reportId} /></Suspense>
    <Suspense fallback={<p>加载编辑器</p>}><LazyEditor /></Suspense>
  </section>
</div>
```

Suspense 不会自动把 useEffect 中的 fetch 转换为可挂起数据源。普通异步请求依旧需要明确的加载状态，或使用支持 Suspense 的数据层。

## 9. 切换已显示内容时保持响应

如果状态切换可能导致已显示区域重新挂起，可以考虑 transition，让 React 区分紧急输入和非紧急视图更新。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/097eae212646aab4eb3f7216f9e635b589692066">
  <button onClick={() => startTransition(() => setReportId(nextReportId))}>切换报表</button>
  {isPending && <span role="status">正在切换</span>}
</div>
```

```tsx
const [isPending, startTransition] = useTransition();
```

## 10. 用构建结果和网络面板验证收益

仅使用 lazy 不代表拆包一定有效。检查生成的 chunk、请求时机、共享依赖和慢网下体验，避免把大模块的全部成本转移到首次点击。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <ul aria-label="验收项"><li>首次访问不下载非必要模块</li><li>打开功能时显示等待状态</li><li>加载失败有恢复提示</li></ul>
</div>
```

应在生产构建下进行验证，并覆盖旧页面引用新部署后已失效 chunk 的情况。保留合理的版本切换及资源缓存策略。

## 总结

lazy 负责组件模块的延迟加载，Suspense 负责等待期间的呈现，错误边界负责失败后的反馈。把三者与实际访问概率和构建结果结合，才能真正改善前端交互性能。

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

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<!-- publisher:github-format=3 -->
