# React useId 与无障碍组件实战：表单关联、提示信息与组件复用

可复用输入组件经常出现在多个弹窗或设置面板中。如果每个组件都使用相同的 id，label、错误提示及辅助技术关联就可能指向错误元素。React useId 能生成适合组件实例的标识。本文讨论如何把它用于可复用的表单与信息面板，并说明它与列表 key 的区别。

## 1. 明确需要稳定标识的地方

HTML id 主要用于文档内唯一标识及元素关联。表单标签、帮助说明和错误信息是典型场景；不是所有节点都需要 id。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <label htmlFor={inputId}>显示名称</label>
  <input id={inputId} name="displayName" />
</div>
```

## 2. 用 useId 生成组件实例标识

useId 应在组件顶层调用。用户复制两份字段组件时，每个实例都拥有独立标识，不需要全局自增变量。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <label htmlFor={id}>{label}</label>
  <input id={id} name={name} />
</div>
```

```tsx
import { useId } from 'react';
function Field({ label, name }: { label: string; name: string }) {
  const id = useId();
  return <label htmlFor={id}>{label}<input id={id} name={name} /></label>;
}
```

## 3. 使用同一前缀派生关联 ID

一个字段的帮助文字和错误信息可从同一个 useId 派生，避免为每个关联节点单独建立状态。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <label htmlFor={`${id}-input`}>邮箱</label>
  <input id={`${id}-input`} aria-describedby={`${id}-hint`} type="email" />
  <p id={`${id}-hint`}>用于接收业务通知</p>
</div>
```

## 4. 条件错误信息需要正确关联

只在错误元素存在时将其 ID 加入 aria-describedby。aria-invalid 描述字段是否无效，不应把所有初始必填字段立即标记为错误。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <input id={inputId} aria-invalid={Boolean(error)} aria-describedby={error ? `${hintId} ${errorId}` : hintId} />
  <p id={hintId}>请输入有效地址</p>
  {error && <p id={errorId} role="alert">{error}</p>}
</div>
```

## 5. 为面板标题建立可访问名称

有意义的区域可以通过 aria-labelledby 指向可见标题。不要把每个普通 div 都升级成 landmark，否则页面导航会变得拥挤。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <section aria-labelledby={titleId}>
    <h2 id={titleId}>通知设置</h2>
    <p>管理消息接收偏好</p>
  </section>
</div>
```

```tsx
const titleId = useId();
```

## 6. 折叠控件使用 aria-controls

展开按钮通过 aria-expanded 反映实际状态，aria-controls 指向内容区域。使用原生 button 获得键盘交互，不需要模拟点击行为。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <button aria-expanded={expanded} aria-controls={panelId} onClick={() => setExpanded(v => !v)}>高级设置</button>
  <section id={panelId} hidden={!expanded}>高级选项</section>
</div>
```

```tsx
const panelId = useId();
const [expanded, setExpanded] = useState(false);
```

## 7. useId 不是列表 key

列表 key 应来自业务数据稳定身份。数组重排时，数据身份必须跟随记录，而不是跟随当前渲染位置。不要在 map 循环中调用 Hook。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/7cd950c7ae4dbe0fcf4eed58d3136e3d39070abb">
  <ul>{fields.map(field => <li key={field.id}><Field label={field.label} name={field.name} /></li>)}</ul>
</div>
```

## 8. 避免客户端随机值造成水合差异

随机 ID 在服务端与客户端可能不同。useId 为相同组件树提供适合水合的标识；多个独立根需要使用匹配的 identifierPrefix 配置。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4f9a787a218b40a582497a6234eb752663a6306b">
  <section><Field label="联系人" name="contact" /><Field label="部门" name="department" /></section>
</div>
```

服务器与客户端组件树仍需一致；useId 不会修复条件渲染结构不同造成的水合问题。

## 9. 测试应面向用户可访问名称

测试不必断言 React 生成的具体 ID 字符串。通过 label 查询输入框、通过 role 查询按钮，并验证描述文本和错误状态。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <Field label="用户名称" name="username" />
</div>
```

```tsx
render(<Field label="用户名称" name="username" />);
expect(screen.getByLabelText('用户名称')).toBeInTheDocument();
```

## 10. 允许业务方显式传入标识

组件库可允许外部传入 id，用于与既有页面协议集成。但仍应无条件调用 useId，再选择传入值或生成值，避免违反 Hook 调用规则。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <label htmlFor={resolvedId}>{label}</label>
  <input id={resolvedId} name={name} />
</div>
```

```tsx
const generatedId = useId();
const resolvedId = providedId ?? generatedId;
```

## 总结

useId 的重点是正确建立可访问的元素关联，而不是给每个节点增加随机标识。配合语义化 HTML、稳定业务 key 和面向用户的测试，可复用组件才能在多实例、服务端渲染和复杂表单中保持可靠。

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

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<!-- publisher:github-format=3 -->
