# Vue 3 Composables 实战：组合式函数、响应式参数与资源释放

在多个 Vue 页面中复用交互逻辑时，直接复制 watch、事件监听和组件生命周期代码会使修复成本不断上升。Composables 将有状态的逻辑封装为函数，并让调用组件继续拥有独立的展示界面。本文以浏览器媒体查询和窗口尺寸相关能力为例，介绍可复用组合式函数的接口、生命周期及测试。

## 1. 明确组合式函数的职责

函数可以封装响应式状态及外部资源，但不应决定调用者必须渲染什么样的界面。两个组件可以使用相同函数而拥有不同的展示结构。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  <section aria-label="布局偏好">
    <h2>当前布局</h2>
    <p>{{ compact ? '紧凑模式' : '标准模式' }}</p>
  </section>
</div>
```

## 2. 以 ref 保存当前观测值

先实现媒体查询读取。浏览器对象仅在客户端生命周期中访问，避免服务端执行时遇到不存在的 window。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/7cd950c7ae4dbe0fcf4eed58d3136e3d39070abb">
  <p role="status">{{ matches ? '满足媒体条件' : '未满足媒体条件' }}</p>
</div>
```

```js
import { ref, onMounted, onUnmounted } from 'vue';
export function useMediaQuery(query) {
  const matches = ref(false);
  let media;
  const sync = () => { matches.value = media.matches; };
  onMounted(() => { media = window.matchMedia(query); sync(); media.addEventListener('change', sync); });
  onUnmounted(() => media?.removeEventListener('change', sync));
  return matches;
}
```

## 3. 让调用方自由组合展示

组合式函数只返回值或方法，不需要将 HTML 字符串交给调用者。模板可以将同一数据用于不同的布局和辅助说明。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <aside v-if="compact" aria-label="快捷操作">
    <button type="button" @click="openMenu">菜单</button>
  </aside>
  <nav v-else aria-label="主导航"><slot name="navigation" /></nav>
</div>
```

```vue
<script setup>
import { useMediaQuery } from './useMediaQuery';
const compact = useMediaQuery('(max-width: 768px)');
</script>
```

## 4. 支持响应式参数

调用方传入 ref 或 getter 时，组合式函数不应只读取一次初始值。Vue 3.3 及以上可以用 toValue 统一读取普通值、ref 和 getter。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <label>自定义媒体条件 <input v-model="query" /></label>
  <p>当前条件：{{ query }}</p>
</div>
```

```js
import { toValue, watch } from 'vue';
watch(() => toValue(query), next => { reconnect(next); });
```

## 5. 用 watchEffect 清理旧订阅

当媒体查询参数变化，旧 MediaQueryList 的监听必须移除。清理回调既处理重新运行也处理 watcher 停止。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <output aria-live="polite">{{ matches ? '匹配' : '不匹配' }}</output>
</div>
```

```js
import { watchEffect, toValue, ref, onMounted } from 'vue';
const matches = ref(false);
const mounted = ref(false);
onMounted(() => { mounted.value = true; });
watchEffect(onCleanup => {
  if (!mounted.value) return;
  const media = window.matchMedia(toValue(query));
  const sync = () => { matches.value = media.matches; };
  sync(); media.addEventListener('change', sync);
  onCleanup(() => media.removeEventListener('change', sync));
});
```

## 6. 通过 readonly 限制状态修改

如果值完全由外部系统决定，调用者不应直接修改它。返回 readonly ref 可以清晰表达状态所有权。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4f9a787a218b40a582497a6234eb752663a6306b">
  <section><h3>系统偏好</h3><p>{{ prefersDark ? '深色偏好' : '浅色偏好' }}</p></section>
</div>
```

```js
import { readonly } from 'vue';
return { matches: readonly(matches) };
```

## 7. 区分实例独立与全局共享

每次调用 useMediaQuery 都会创建自己的响应式值和监听。多数页面数量有限，这种方式简单；当大量组件共享同一个外部资源时，再评估应用级共享和引用计数。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <section><LayoutToolbar /><LayoutPreview /></section>
</div>
```

不要在支持 SSR 的项目中无条件创建跨请求共享的用户状态。共享浏览器监听应有明确的初始化与销毁策略。

## 8. 给初始化状态建立语义

服务端不能知道客户端实际媒体条件。若必须区分尚未测量与不匹配，应提供 ready 状态，而不是把初始 false 当成真实结果。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <p v-if="!ready" role="status">正在读取设备偏好</p>
  <p v-else>{{ matches ? '启用紧凑布局' : '启用默认布局' }}</p>
</div>
```

客户端挂载前保留确定性结构，有助于避免水合阶段不一致。纯样式响应式问题仍然优先使用 CSS。

## 9. 测试监听与清理

使用模拟 matchMedia 的测试环境，检查初始读取、change 回调和组件卸载。模拟对象需要支持 addEventListener 与 removeEventListener。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <button type="button" @click="showPreview = !showPreview">切换预览</button>
  <PreviewPanel v-if="showPreview" />
</div>
```

测试中可以记录订阅数量：挂载后增加，卸载后恢复。参数变化后触发旧对象的回调，应当不再影响当前组件。

## 10. 统一组合式函数 API 风格

推荐返回具名 ref 和操作方法，调用方解构后仍保留响应性。将参数默认值、支持范围及错误行为写入函数契约。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <section><p>{{ matches ? '当前符合条件' : '当前不符合条件' }}</p><small v-if="!ready">尚未完成初始化</small></section>
</div>
```

在组件 setup 或有效作用域内调用依赖生命周期的 composable；不要在随意的异步回调中首次注册组件生命周期钩子。

## 总结

Composables 的价值在于复用状态与生命周期逻辑，而不是增加组件间隐式依赖。明确响应式输入、输出所有权以及资源清理，可以让同一能力在多个 Vue 组件中稳定复用。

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

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<!-- publisher:github-format=3 -->
