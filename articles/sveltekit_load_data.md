# SvelteKit load 实战：服务端数据读取、页面依赖与失效更新

在 SvelteKit 应用中，页面数据可能来自数据库、认证会话或公共接口。直接把所有请求放进组件挂载回调，会让页面导航、错误处理和数据复用变得复杂。load 函数提供明确的数据读取边界。本文使用支持 Svelte 5 的 SvelteKit 页面结构，构建工作区详情。

## 1. 组织页面与数据读取文件

服务端专用逻辑放进 +page.server.ts；需要在服务器和浏览器都运行的通用逻辑可放在 +page.ts。组件主要负责呈现返回的数据。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <main><h1>工作区详情</h1><section aria-label="工作记录"></section></main>
</div>
```

```text
src/routes/workspaces/[id]/
  +page.server.ts
  +page.svelte
  +error.svelte
```

## 2. 在 server load 中验证权限

数据库连接和私人配置只能留在服务端。读取工作区时，以服务端会话确定用户身份，并检查请求路径中的资源 ID。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <section><h2>{data.workspace.name}</h2><p>{data.workspace.description}</p></section>
</div>
```

```ts
import { error } from '@sveltejs/kit';
import type { PageServerLoad } from './$types';
export const load: PageServerLoad = async ({ params, locals }) => {
  if (!locals.user) error(401, '请先登录');
  const workspace = await findVisibleWorkspace(locals.user.id, params.id);
  if (!workspace) error(404, '工作区不存在');
  return { workspace: toPublicWorkspace(workspace) };
};
```

## 3. 使用生成的 PageData 类型

SvelteKit 为路由生成类型。Svelte 5 组件通过 $props 读取 data，并利用类型检查避免模板访问不存在的字段。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  <article><h2>{data.workspace.name}</h2><p>{data.workspace.description}</p></article>
</div>
```

```svelte
<script lang="ts">
  import type { PageData } from './$types';
  let { data }: { data: PageData } = $props();
</script>
```

## 4. 布局数据适合共享会话信息

多个子页面共同需要工作区名称、用户摘要和菜单配置时，可将通用数据移到 +layout.server.ts。返回值仍应限制为前端需要的公开字段。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <header><strong>{data.account.displayName}</strong></header>
  <nav aria-label="工作区导航">{@render children()}</nav>
</div>
```

新项目可以使用 Svelte 5 的 children snippet 组织布局内容。不要把完整会话 Token 或数据库记录传给客户端。

## 5. 在通用 load 中使用事件 fetch

通用 load 接收框架提供的 fetch，与服务器渲染及客户端导航协作。避免对本可直接读取的服务端数据库再绕行 HTTP。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/9230820adc2173383c177b3abd09fd51a5c65e47">
  <ul>{#each data.publicNotices as notice (notice.id)}<li>{notice.title}</li>{/each}</ul>
</div>
```

```ts
import type { PageLoad } from './$types';
export const load: PageLoad = async ({ fetch }) => {
  const response = await fetch('/api/public-notices');
  if (!response.ok) throw new Error('读取公告失败');
  return { publicNotices: await response.json() };
};
```

## 6. 避免无必要的父子读取瀑布

只有子级真正依赖父级数据时才调用 parent。可独立执行的请求应尽早开始，避免先等待不相关的布局数据再查询列表。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <section><h2>工作记录</h2><RecordList items={data.records} /><NoticeList items={data.notices} /></section>
</div>
```

```ts
const [records, notices] = await Promise.all([
  readRecords(workspaceId), readNotices(workspaceId)
]);
```

## 7. 为自定义数据建立失效标识

服务端数据变化后，需要通知页面重新读取。load 中声明 depends，可通过对应的 invalidate 精确更新依赖，而不是无条件重新加载整个应用。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <button onclick={refresh}>刷新工作记录</button>
</div>
```

```ts
// load 函数中
depends('workspace:records');
// 客户端组件中
import { invalidate } from '$app/navigation';
async function refresh() { await invalidate('workspace:records'); }
```

## 8. 让错误页面保留有效导航

预期业务错误通过 error 声明，最近的 +error.svelte 负责对应页面的错误反馈。避免向用户展示内部异常堆栈。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <section role="alert"><h2>无法读取工作区</h2><p>请返回工作区列表后重试。</p></section>
</div>
```

根布局错误与普通页面错误的边界并不完全相同。部署测试需要覆盖直接访问、导航中出错和根数据加载失败。

## 9. 区分数据刷新与完整页面导航

同一路由的参数变化可能复用组件实例，因此组件不能假设只在挂载时收到 data。派生展示应随 data 更新，不要将初始数据复制到不会再同步的变量。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <p>当前工作区：{data.workspace.name}</p><p>记录数：{data.records.length}</p>
</div>
```

```svelte
<script lang="ts">
  let { data } = $props();
  let recordCount = $derived(data.records.length);
</script>
```

## 10. 验收真实请求和数据泄漏边界

验证登录状态、资源权限、参数变化、数据失效和网络故障。检查浏览器接收的数据是否包含不必要的私人字段，并确认快速导航不会误显示旧工作区。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/097eae212646aab4eb3f7216f9e635b589692066">
  <ul aria-label="数据加载验收"><li>参数变化后显示对应工作区</li><li>更新后列表及时刷新</li><li>错误页面保留恢复入口</li></ul>
</div>
```

## 总结

SvelteKit load 将数据读取与页面生命周期连接起来。通过服务端权限边界、合理的布局共享和细粒度失效机制，能够减少重复请求及组件内部的数据同步代码。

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

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<!-- publisher:github-format=3 -->
