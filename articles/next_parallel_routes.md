# Next.js Parallel Routes 实战：多区域布局、独立导航与页面状态恢复

复杂工作台通常需要同时展示主业务页面、统计侧栏和通知区域。单纯在同一个组件中用多个布尔变量管理区域切换，难以与浏览器导航配合。Next.js App Router 的 Parallel Routes 可以让多个插槽由路由系统分别管理。本文采用 Next.js 16 的显式 default 文件约定，构建多区域工作台。

## 1. 决定哪些区域需要独立路由

固定页眉不必成为并行路由插槽。只有当区域具有独立页面状态、加载或错误边界，才值得把它拆成路由插槽。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <main className="workspace"><section>{children}</section><aside>{insights}</aside></main>
</div>
```

## 2. 建立目录结构

以工作台统计区域为例，@insights 是具名插槽，不会成为 URL 的路径部分。它与普通页面共享所在布局。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <header><h1>项目工作台</h1><p>任务与统计信息并行展示</p></header>
</div>
```

```text
app/workspace/
  layout.tsx
  page.tsx
  default.tsx
  @insights/
    page.tsx
    default.tsx
    reports/page.tsx
  reports/page.tsx
```

## 3. 通过 layout 接收具名插槽

布局将 children 和 insights 作为独立内容传入。这个结构是由目录约定生成的，而不是通过客户端动态查询节点。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/7cd950c7ae4dbe0fcf4eed58d3136e3d39070abb">
  <section className="workspace-grid"><article>{children}</article><aside aria-label="统计">{insights}</aside></section>
</div>
```

```tsx
export default function Layout({ children, insights }: { children: React.ReactNode; insights: React.ReactNode }) {
  return <main><section>{children}</section><aside>{insights}</aside></main>;
}
```

## 4. 为硬刷新建立默认内容

客户端软导航可以保留未匹配插槽的活跃状态，但完整刷新无法总是恢复该状态。Next.js 16 要为并行插槽显式提供 default 文件，必要时也为隐式 children 插槽提供默认页。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  <section aria-label="统计默认状态"><p>选择报表以查看详细统计。</p></section>
</div>
```

```tsx
// @insights/default.tsx
export default function Default() {
  return <p>当前没有选择统计报表</p>;
}
```

## 5. 分别组织加载状态

独立区域可以拥有自己的 loading 文件。统计接口较慢时，主页面仍可以展示已完成的部分。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <section aria-busy="true"><h2>统计数据</h2><p role="status">正在读取报表</p></section>
</div>
```

在 `@insights/loading.tsx` 返回统计占位组件。占位尺寸应接近实际内容，避免数据到达后出现明显布局变化。

## 6. 把错误限制在对应区域

插槽的 error.tsx 可以处理该路由子树的异常。错误组件需要是 Client Component，reset 用于尝试重新渲染对应边界。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <section role="alert"><p>统计模块读取失败</p><button onClick={reset}>重新加载统计</button></section>
</div>
```

```tsx
'use client';
export default function Error({ reset }: { error: Error; reset: () => void }) {
  return <button onClick={reset}>重试统计模块</button>;
}
```

## 7. 通过真实路径执行导航

具名插槽本身不是地址片段。导航目标是普通 URL，由路由匹配决定各插槽对应的页面。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <nav aria-label="工作台功能"><Link href="/workspace">概览</Link><Link href="/workspace/reports">报表</Link></nav>
</div>
```

测试软导航与直接刷新两种路径，确认 @insights/reports 与主 reports 页都具有预期内容。

## 8. 读取特定插槽的选中状态

客户端标签页可通过 useSelectedLayoutSegment 的 parallelRoutesKey 参数读取指定插槽状态。不要通过解析内部 DOM 判断当前页面。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <Link href="/workspace/reports" aria-current={segment === 'reports' ? 'page' : undefined}>统计报表</Link>
</div>
```

```tsx
'use client';
import { useSelectedLayoutSegment } from 'next/navigation';
const segment = useSelectedLayoutSegment('insights');
```

## 9. 分别管理业务权限和请求

每个区域的数据读取都必须验证当前会话及资源访问权限。布局中隐藏某个插槽，并不能代替对直接地址和服务端数据函数的授权。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <section><h2>团队报表</h2>{allowed ? <ReportTable /> : <p>当前没有查看权限</p>}</section>
</div>
```

不要将含有个人信息的统计响应存入跨用户共享缓存。并行区域可复用同一请求级会话数据，避免重复验证开销。

## 10. 验收软导航与硬刷新差异

依次验证初始进入、不同区域切换、浏览器返回、直接访问子路径、整页刷新及某个区域接口失败。检查是否存在意外保留的旧插槽内容。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <ul aria-label="工作台验收"><li>主区和统计区可独立加载</li><li>刷新后有明确默认内容</li><li>单区故障不覆盖整页</li></ul>
</div>
```

## 总结

Parallel Routes 适合确实具有独立导航状态的多个区域。明确插槽目录、默认页面和错误边界，再以软导航与硬刷新测试实际行为，能避免复杂工作台中的状态残留和加载冲突。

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

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<!-- publisher:github-format=3 -->
