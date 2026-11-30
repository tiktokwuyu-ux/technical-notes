# Svelte 动画实战：transition、animate 与列表重排交互

在任务列表或消息面板中，元素突然出现、消失或移动，容易让用户失去对当前操作的感知。Svelte 提供 transition 与 animate 指令，可以在数据变化时为界面提供明确的视觉反馈。本文使用 Svelte 5 的模板语法说明进入、退出、重排和无障碍动画设计。

## 1. 先确认动画服务于什么交互

动画应帮助用户理解状态变化，而不是延迟业务结果。例如通知被关闭时淡出，排序后记录平滑移动。状态本身仍由业务数据决定。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <section><h2>消息面板</h2><button onclick={() => visible = !visible}>切换消息</button></section>
</div>
```

```svelte
<script>
  let visible = $state(true);
</script>
```

## 2. 使用 transition 实现进入和退出

transition 指令可以同时管理元素进入与离开。元素在条件块中被移除时，框架会协调退出动画及 DOM 移除。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  {#if visible}<p transition:fade={{ duration }}>已保存最新设置</p>{/if}
</div>
```

```svelte
<script>
  import { fade } from 'svelte/transition';
  let duration = $state(180);
</script>
```

## 3. 分别配置进入与退出效果

in 和 out 可以定义不同的动画。例如面板进入时小幅移动，退出时仅淡出，使离开操作更轻量。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  {#if expanded}
    <section in:fly={{ y: 8, duration }} out:fade={{ duration }}><h3>详细信息</h3><p>更多业务数据</p></section>
  {/if}
</div>
```

`fly` 与 `fade` 均来自 `svelte/transition`。实际持续时间应由统一的动效规范管理。

## 4. 理解局部与全局过渡

默认过渡只在直接相关的控制流变化时触发。嵌套区域整体被移除时，如果确实需要内部节点执行过渡，可以使用 global 修饰符。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  {#if showPanel}
    <section>{#if showMessage}<p transition:fade|global>操作通知</p>{/if}</section>
  {/if}
</div>
```

全局过渡不适合无条件用于所有子组件，否则页面切换时可能同时触发过多动画。

## 5. 使用稳定业务 ID 管理列表

列表重排需要保持每个记录的身份。 keyed each 使用稳定 ID，而不是当前下标。这样排序时节点能与对应数据保持一致。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <ul>{#each messages as message (message.id)}<li>{message.title}</li>{/each}</ul>
</div>
```

```js
let messages = $state([]);
function sortMessages() {
  messages = [...messages].sort((a, b) => a.title.localeCompare(b.title));
}
```

## 6. 通过 animate:flip 表达位置变化

flip 适合已存在列表项的重排。使用 animate 指令的元素应是 keyed each 块的直接且唯一子元素；新增删除则通过 transition 处理。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <ul>{#each messages as message (message.id)}<li animate:flip={{ duration }} transition:fade={{ duration }}>{message.title}</li>{/each}</ul>
</div>
```

```svelte
<script>
  import { flip } from 'svelte/animate';
  import { fade } from 'svelte/transition';
</script>
```

## 7. 避免在动画期间重复提交

业务删除与动画退出是两件事。用户触发删除后应立即记录对应操作状态，动画不承担服务端确认职责。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <button disabled={deleting} onclick={removeMessage}>{deleting ? '正在删除' : '删除通知'}</button>
</div>
```

如果删除失败，重新展示原记录并提示原因。不要在 outroend 中才启动关键业务写入，否则动画配置会意外影响业务执行。

## 8. 尊重减少动态效果的系统偏好

对移动、缩放和长距离变换敏感的用户，应减少非必要动效。可以在客户端读取 prefers-reduced-motion，并将可选动画持续时间设为零。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  {#if visible}<section transition:fade={{ duration: reducedMotion ? 0 : duration }}>当前任务状态</section>{/if}
</div>
```

```svelte
<script>
  import { onMount } from 'svelte';
  let reducedMotion = $state(true);
  onMount(() => {
    const media = matchMedia('(prefers-reduced-motion: reduce)');
    const sync = () => { reducedMotion = media.matches; };
    sync(); media.addEventListener('change', sync);
    return () => media.removeEventListener('change', sync);
  });
</script>
```

## 9. 观察真实的动画性能

大量列表项同时重排会增加布局测量开销。应限制一次变化的范围，并优先使用 transform 与 opacity 等适合动画的属性，而不是持续读取和修改布局。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <section><h3>消息排序</h3><button onclick={sortMessages}>按标题排序</button><output>{messages.length} 条消息</output></section>
</div>
```

在低性能设备与真实数据量下比较动画前后的主线程负载。对数千条记录，应考虑分页或虚拟列表，而非为每条记录增加过渡。

## 10. 覆盖快速反向操作和焦点恢复

用户可能在退出动画尚未结束时重新展开。测试快速切换、同时删除多个条目及键盘焦点所在项被移除。

```svelte
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/9230820adc2173383c177b3abd09fd51a5c65e47">
  <p role="status" aria-live="polite">{statusMessage}</p><button onclick={restoreFocus}>返回列表</button>
</div>
```

状态通知不依赖动画结束才能出现。焦点恢复应基于实际元素是否仍在文档中，并提供合理的备用目标。

## 总结

Svelte 的过渡与重排动画适合表达已有状态变化。使用稳定的列表身份、独立业务操作和可关闭的动效配置，能让动画改善理解与反馈，而不是成为新的状态管理负担。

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

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<!-- publisher:github-format=3 -->
