# Vue Router 4 实战：导航守卫、权限路由与离开页面确认

后台系统在切换页面时不仅要改变路由，还要验证会话、判断访问权限并保护未保存的编辑内容。Vue Router 4 提供多个导航守卫，可以将这些逻辑放在适当的阶段。本文讨论客户端路由控制，不把它当成服务端权限检查的替代品。

## 1. 定义路由及元信息契约

使用 meta 表达页面访问要求，而不是在各个组件中分别判断路径字符串。页面名称和访问规则集中定义。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <nav aria-label="后台导航"><RouterLink :to="{ name: 'dashboard' }">工作台</RouterLink></nav>
</div>
```

```ts
const routes = [
  { path: '/login', name: 'login', component: LoginPage },
  { path: '/dashboard', name: 'dashboard', component: DashboardPage, meta: { requiresAuth: true } }
];
```

## 2. 创建全局前置守卫

beforeEach 适合跨页面通用的会话检查。Vue Router 4 可以通过返回 false 取消导航，或者返回新的路由位置进行重定向。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4f9a787a218b40a582497a6234eb752663a6306b">
  <main><RouterView /></main>
</div>
```

```ts
router.beforeEach(async to => {
  if (!to.meta.requiresAuth) return true;
  await session.ensureInitialized();
  return session.authenticated || { name: 'login', query: { returnTo: to.fullPath } };
});
```

## 3. 合并会话初始化请求

用户可能快速点击多个路由。如果每次守卫都发起独立会话请求，会造成重复网络访问。会话服务可以共享尚未完成的初始化 Promise，并在失败后释放它。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <p v-if="session.initializing" role="status">正在确认登录状态</p>
</div>
```

```ts
let initialization: Promise<void> | undefined;
function ensureInitialized() {
  if (session.ready) return Promise.resolve();
  return initialization ??= readSession().finally(() => { initialization = undefined; });
}
```

## 4. 区分未登录和权限不足

认证成功不等于可以访问每个模块。角色规则可用于界面导航过滤，但 API 仍必须检查真实权限。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <section role="alert"><h2>没有访问权限</h2><p>请联系系统管理员确认权限。</p></section>
</div>
```

```ts
router.beforeEach(to => {
  const permission = to.meta.permission;
  if (typeof permission === 'string' && !session.can(permission)) return { name: 'forbidden' };
});
```

## 5. 安全处理登录后的返回路径

登录页接收 returnTo 时不能直接信任任意 URL。只接受本应用允许的站内路径，并通过路由解析和业务白名单验证。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <form @submit.prevent="signIn"><button type="submit">登录并继续</button></form>
</div>
```

```ts
function resolveReturnTo(input: unknown) {
  if (typeof input !== 'string' || !input.startsWith('/') || input.startsWith('//') || input.includes('\\')) return { name: 'dashboard' };
  const resolved = router.resolve(input);
  return resolved.matched.length && resolved.name !== 'login' ? resolved.fullPath : { name: 'dashboard' };
}
```

## 6. 阻止离开尚未保存的页面

onBeforeRouteLeave 适合局部编辑页面。应只在确实有未保存更改时弹出确认，并在保存成功后更新基准状态。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  <section><textarea v-model="draft" aria-label="编辑备注" /><p v-if="dirty">尚未保存</p></section>
</div>
```

```ts
import { onBeforeRouteLeave } from 'vue-router';
onBeforeRouteLeave(async () => {
  if (!dirty.value) return true;
  return await confirmDiscardChanges();
});
```

## 7. 处理同一路由参数变化

从一个详情 ID 切换到另一个 ID 时，Vue Router 可能复用同一组件实例。仅依赖 onMounted 加载数据会展示旧记录。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <article><h2>记录详情</h2><p>{{ record?.title }}</p></article>
</div>
```

```ts
watch(() => route.params.id, (id, _, onCleanup) => {
  const controller = new AbortController();
  onCleanup(() => controller.abort());
  void loadRecord(String(id), controller.signal);
}, { immediate: true });
```

## 8. 识别导航取消与真正错误

router.push 的 Promise 可以返回导航失败对象。正常取消不应被当成服务端错误弹出。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/9230820adc2173383c177b3abd09fd51a5c65e47">
  <button type="button" @click="goToSettings">打开设置</button>
  <p v-if="navigationMessage" role="status">{{ navigationMessage }}</p>
</div>
```

```ts
import { isNavigationFailure, NavigationFailureType } from 'vue-router';
const failure = await router.push({ name: 'settings' });
if (isNavigationFailure(failure, NavigationFailureType.aborted)) navigationMessage.value = '已取消页面切换';
```

## 9. 在导航完成后执行展示更新

afterEach 不能再阻止导航，但可以用于更新页面标题或清理界面提示。接收 failure 参数，避免在失败时误报页面已经切换。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <header><h1>{{ route.meta.title ?? '工作台' }}</h1></header>
</div>
```

```ts
router.afterEach((to, _from, failure) => {
  if (!failure && typeof to.meta.title === 'string') document.title = to.meta.title;
});
```

## 10. 验证守卫顺序与恢复行为

测试未登录访问、会话失效、权限不足、保存失败后离开及快速切换。用户关闭浏览器或刷新页面不是普通路由导航，需要单独考虑浏览器的离开确认机制。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <ul aria-label="导航验收"><li>登录后恢复合法路径</li><li>未保存时可取消导航</li><li>权限不足时展示独立页面</li></ul>
</div>
```

## 总结

导航守卫应按照职责分层：全局会话、权限规则和局部编辑保护分别管理。结合明确的导航失败语义、可取消的数据读取以及服务端授权，才能让复杂后台导航保持一致。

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

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<!-- publisher:github-format=3 -->
