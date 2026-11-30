# JavaScript History API 实战：单页导航、前进后退与滚动恢复

单页应用的导航不仅是替换页面内容，还要维护浏览器历史、处理返回按钮、恢复滚动和避免旧请求覆盖新页面。本文使用原生 History API 组织一个小型文档管理界面，说明路由器背后的基本机制。示例使用固定路由表描述业务契约，生产环境应将路径定义集中维护。

## 1. 设计语义化导航

普通导航应保留真实的锚点和可访问名称。JavaScript 只增强站内可处理的导航，不应阻止打开新标签页等浏览器原生操作。

```html
<div>
  <nav aria-label="主导航">
    <a href="/workspace">工作台</a>
    <a href="/workspace/settings">设置</a>
  </nav>
</div>
```

## 2. 建立路由匹配入口

将路径匹配与渲染逻辑分开。对于未知路径返回明确的未找到视图，避免根据任意输入动态执行模块。

```html
<div>
  <main data-route-view tabindex="-1">
    <h1>工作台</h1>
  </main>
</div>
```

```js
const routes = new Map([
  ['/workspace', renderWorkspace],
  ['/workspace/settings', renderSettings]
]);
function matchRoute(url) { return routes.get(url.pathname) ?? renderNotFound; }
```

## 3. 使用 pushState 提交导航

pushState 修改地址并新增历史记录，但不会自动加载页面，也不会触发 popstate。应用必须主动执行对应的渲染。

```html
<div>
  <button type="button" data-open-settings>打开设置</button>
</div>
```

```js
function navigate(path) {
  const url = new URL(path, location.href);
  if (url.origin !== location.origin) throw new Error('跨源路径');
  history.pushState({}, '', url);
  return renderCurrentRoute();
}
```

## 4. 正确拦截站内链接

只处理正常左键点击、无修饰键、同源且路由器能够识别的链接。带 download、外部地址和非默认 target 的链接交给浏览器。

```html
<div>
  <nav data-router-links>
    <a href="/workspace/settings">账户设置</a>
    <a href="/workspace" target="_blank">新窗口打开工作台</a>
  </nav>
</div>
```

```js
document.querySelector('[data-router-links]').onclick = e => {
  const a = e.target.closest('a[href]');
  if (!a || e.defaultPrevented || e.button !== 0 || e.metaKey || e.ctrlKey || e.shiftKey || e.altKey) return;
  const url = new URL(a.href);
  if (a.hasAttribute('download') || (a.target && a.target !== '_self') || url.origin !== location.origin || !routes.has(url.pathname) || url.hash) return;
  e.preventDefault(); void navigate(url.href);
};
```

## 5. 监听浏览器返回与前进

popstate 通知应用当前历史项发生切换。处理该事件时不要再次 pushState，否则返回操作会创建新的记录。

```html
<div>
  <p role="status" data-navigation-state>当前位置</p>
</div>
```

```js
window.addEventListener('popstate', () => { void renderCurrentRoute(); });
```

## 6. 取消过时的路由数据请求

快速切换路由时，较早请求可能更晚返回。使用 AbortController 取消旧读取，同时通过独立请求标识过滤已经无法取消的结果。

```html
<div>
  <section data-route-loading aria-live="polite">正在加载页面</section>
</div>
```

```js
let active;
async function renderCurrentRoute() {
  active?.abort();
  const request = active = new AbortController();
  try {
    const view = await matchRoute(new URL(location.href))(request.signal);
    if (active === request && !request.signal.aborted) mountView(view);
  } catch (error) {
    if (active === request && !request.signal.aborted) renderError(error);
  }
}
```

## 7. 用 replaceState 保存当前历史项

筛选条件或滚动位置变化不一定需要新增历史记录。replaceState 可以替换当前记录，写入时保留其他模块已经存储的字段。

```html
<div>
  <label>列表密度
    <select name="density"><option>紧凑</option><option>舒展</option></select>
  </label>
</div>
```

```js
function saveScroll() {
  history.replaceState({ ...history.state, scrollY: window.scrollY }, '', location.href);
}
```

## 8. 恢复滚动位置

选择手动滚动恢复时，应在离开当前历史项前记录位置，并在新页面内容渲染完成后恢复。避免浏览器自动恢复与应用恢复互相竞争。

```html
<div>
  <section data-scroll-content>
    <h2>历史文档</h2>
    <ul data-document-list></ul>
  </section>
</div>
```

```js
history.scrollRestoration = 'manual';
function restorePosition(state) {
  window.scrollTo({ top: Number.isFinite(state?.scrollY) ? state.scrollY : 0, behavior: 'instant' });
}
```

## 9. 导航后的焦点与标题

单页导航不会自动提供完整的新文档焦点体验。更新 document.title，并在合适时机将焦点移动到新页面主标题；返回操作应避免不必要的焦点抢占。

```html
<div>
  <main data-page>
    <h1 tabindex="-1" data-page-title>账户设置</h1>
    <p>管理应用偏好。</p>
  </main>
</div>
```

```js
function announcePage(title) {
  document.title = title;
  document.querySelector('[data-page-title]')?.focus({ preventScroll: true });
}
```

## 10. 服务器刷新与异常处理

浏览器刷新会重新向服务器请求当前路径。客户端路由需要部署层正确处理已知路径，并保留静态资源与 API 的独立响应逻辑。

```html
<div>
  <section role="alert" data-route-error>
    <h2>页面加载失败</h2>
    <button type="button" data-retry-route>重试</button>
  </section>
</div>
```

验收时覆盖直接访问深层路径、连续返回、网络失败和滚动恢复。真实系统也要校验权限，客户端路由并不能代替服务端授权。

## 总结

History API 负责浏览器历史记录，路由匹配、数据加载和交互恢复则是应用职责。把这几个环节分离，可以减少导航过程中常见的历史污染、过期请求和页面状态丢失。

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

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<!-- publisher:github-format=3 -->
