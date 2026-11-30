# Vue 3 provide 与 inject 实战：跨层组件依赖和类型安全设计

当一个设置页面包含多层布局、分组和输入组件时，逐层传递不属于中间组件的 props 会使接口越来越复杂。Vue 的 provide 与 inject 可以将上下文提供给后代组件。本文以局部配置编辑器为例，讨论如何保持依赖范围、状态所有权和 TypeScript 类型一致。

## 1. 识别真正的上下文依赖

上下文适合由某个业务子树共同使用的能力，例如表单配置、当前编辑对象和只读权限。不适合把所有全局状态都藏进依赖注入。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <SettingsProvider><SettingsToolbar /><SettingsGroups /></SettingsProvider>
</div>
```

## 2. 定义类型安全的注入键

字符串键可能与其他模块冲突。使用 Symbol 配合 InjectionKey，让提供者和消费者共享同一类型契约。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <section aria-label="设置上下文"><h2>工作区设置</h2></section>
</div>
```

```ts
import type { InjectionKey, Ref } from 'vue';
export interface SettingsContext {
  readonly disabled: Readonly<Ref<boolean>>;
  update: (key: string, value: boolean) => void;
}
export const settingsKey: InjectionKey<SettingsContext> = Symbol('settings');
```

## 3. 由提供者维护响应式状态

provide 可以直接提供 ref。将修改方法也由提供者暴露，使后代组件不必直接操作整份对象。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  <section><slot /></section>
</div>
```

```vue
<script setup lang="ts">
import { provide, ref, readonly } from 'vue';
import { settingsKey } from './settings-context';
const disabled = ref(false);
const options = ref<Record<string, boolean>>({});
function update(key: string, value: boolean) {
  if (!disabled.value) options.value = { ...options.value, [key]: value };
}
provide(settingsKey, { disabled: readonly(disabled), update });
</script>
```

## 4. 封装必须存在的依赖

如果组件必须位于提供者内部，缺少依赖时应快速报告明确错误，而不是在后续模板渲染时出现 undefined。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <p v-if="disabled" role="status">当前设置为只读</p>
</div>
```

```ts
import { inject } from 'vue';
import { settingsKey } from './settings-context';
export function useSettings() {
  const context = inject(settingsKey);
  if (!context) throw new Error('SettingsProvider is required');
  return context;
}
```

## 5. 让叶子组件只发送操作意图

输入组件可以依赖当前上下文是否允许修改，再调用 update。当前值仍可通过 props 传入，从而保留明确的组件数据接口。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <label>
    <input type="checkbox" :checked="value" :disabled="disabled" @change="change" />
    {{ label }}
  </label>
</div>
```

```ts
const { disabled, update } = useSettings();
function change(event: Event) {
  update(props.optionKey, (event.target as HTMLInputElement).checked);
}
```

## 6. 正确处理嵌套提供者

同一个注入键可以在组件树中多次提供，消费者会获取最近的祖先提供者。这适合独立编辑两个工作区，但需要避免无意覆盖外层上下文。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <SettingsProvider>
    <SettingsGroup title="外层配置" />
    <SettingsProvider><SettingsGroup title="独立配置" /></SettingsProvider>
  </SettingsProvider>
</div>
```

## 7. 为可选能力提供合理默认值

不是所有依赖都需要强制存在。例如独立展示的组件可以拥有默认格式化函数。默认值应该满足类型契约，不应在多个实例间共享可变对象。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/097eae212646aab4eb3f7216f9e635b589692066">
  <p>{{ formatValue(displayValue) }}</p>
</div>
```

```ts
const formatValue = inject(formatterKey, (value: unknown) => String(value));
```

## 8. 避免隐式的跨层写入

注入值的响应式能力不会自动保证业务约束。若保存涉及权限或数据校验，提供者的方法必须遵循同一业务规则，服务端仍负责最终授权。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <button type="button" :disabled="disabled" @click="submitSettings">保存设置</button>
  <p v-if="error" role="alert">{{ error }}</p>
</div>
```

## 9. 使用测试提供者隔离外部依赖

测试叶子组件时可以注入模拟上下文，检查点击是否触发预期的 update，而不必挂载整个设置页面。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <SettingSwitch option-key="notifications" label="启用通知" :value="false" />
</div>
```

```ts
mount(SettingSwitch, {
  props: { optionKey: 'notifications', label: '启用通知', value: false },
  global: { provide: { [settingsKey as symbol]: { disabled: ref(false), update: vi.fn() } } }
});
```

## 10. 决定何时升级为全局状态

局部提供者随业务子树销毁，适合短生命周期配置。需要跨页面持久化的数据才考虑更高层的状态服务。不要因传递 props 经过两层就必然引入依赖注入。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <section><h2>高级配置</h2><SettingsProvider><AdvancedSettings /></SettingsProvider></section>
</div>
```

## 总结

provide 与 inject 适合表达组件树范围内的依赖。类型化注入键、只读状态和集中修改入口可以让这种跨层通信保持可读性，同时避免演变成难以定位的全局隐式状态。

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

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<!-- publisher:github-format=3 -->
