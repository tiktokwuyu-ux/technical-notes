# Vue 3 插槽实战：作用域插槽、可复用表格与组件 API 设计

业务后台中的表格、卡片和列表常拥有相同结构，但每个页面的字段展示和操作按钮不同。若组件为每一种业务细节增加布尔属性，通用接口很快变得复杂。Vue 插槽可以把结构责任交给容器，把局部展示交给使用者。本文围绕一个数据表格讲解插槽契约。

## 1. 先建立固定的语义结构

表格组件应保留 table、thead 和 tbody 的正确层级。插槽用于替换具体内容，而不是把整张表的语义交给无法预测的外部代码。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <table><thead><tr><th scope="col">名称</th><th scope="col">状态</th></tr></thead><tbody><slot /></tbody></table>
</div>
```

## 2. 默认插槽负责通用内容

默认插槽适合容器中的主体区域。没有传入内容时，可通过后备内容展示空状态或通用提示。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <section class="table-panel"><slot><p>暂无内容</p></slot></section>
</div>
```

## 3. 命名插槽区分组件区域

将工具栏、表格正文和分页区分为具名区域，允许使用者仅替换必要位置。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <section class="table-shell">
    <header><slot name="toolbar" /></header>
    <slot />
    <footer><slot name="footer" /></footer>
  </section>
</div>
```

## 4. 作用域插槽传递行数据

插槽内容在父组件的作用域中执行。子组件通过 slot props 将当前记录传给使用者，而不是假设父组件能直接访问子组件局部变量。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <table><tbody><tr v-for="row in rows" :key="row.id">
    <td><slot name="name" :row="row">{{ row.name }}</slot></td>
    <td><slot name="status" :row="row">{{ row.status }}</slot></td>
  </tr></tbody></table>
</div>
```

## 5. 在父组件定制字段展示

同一表格可以在订单页面渲染状态标签，在用户页面展示普通文本。保持 slot props 的数据结构稳定，使使用者不用了解组件内部 DOM 查询方式。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <DataTable :rows="orders">
    <template #status="{ row }"><StatusBadge :status="row.status" /></template>
    <template #name="{ row }"><strong>{{ row.name }}</strong></template>
  </DataTable>
</div>
```

## 6. 使用 defineSlots 描述类型契约

Vue 3.3 及以上支持 defineSlots 宏，为 TypeScript 工具提供插槽类型信息。该宏主要服务于类型检查，不是运行时数据验证。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0fb7e47d9217cda8c2c7870940b65285219a2f1a">
  <slot name="actions" :row="row" :disabled="readonly" />
</div>
```

```vue
<script setup lang="ts">
type Row = { id: string; name: string; status: string };
defineSlots<{
  name(props: { row: Row }): any;
  status(props: { row: Row }): any;
  actions(props: { row: Row; disabled: boolean }): any;
}>();
</script>
```

## 7. 动态列名与动态插槽

当列结构来自配置时，可使用动态插槽名称。但列 key 应来自受控配置，不能直接把任意外部字段当成组件扩展接口。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  <table><tbody><tr v-for="row in rows" :key="row.id">
    <td v-for="column in columns" :key="column.key">
      <slot :name="`cell-${column.key}`" :row="row">{{ row[column.key] }}</slot>
    </td>
  </tr></tbody></table>
</div>
```

## 8. 组件负责空状态和错误状态

空列表和请求失败属于不同业务状态。允许使用者自定义文案，但容器应明确决定当前应该展示哪一种状态。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <section>
    <slot v-if="error" name="error" :error="error"><p role="alert">读取失败</p></slot>
    <slot v-else-if="rows.length === 0" name="empty"><p>暂无记录</p></slot>
    <slot v-else />
  </section>
</div>
```

## 9. 操作回调保持所有权清晰

使用者可以通过作用域插槽渲染编辑按钮，但删除、保存等业务操作应由拥有数据的一方发起。不要同时在父子两层修改同一个集合。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <DataTable :rows="rows">
    <template #actions="{ row, disabled }"><button :disabled="disabled" @click="editRow(row.id)">编辑</button></template>
  </DataTable>
</div>
```

## 10. 用真实使用方式测试插槽

除了检查默认渲染，还应挂载带自定义插槽的组件，验证行数据、空状态和事件是否与契约一致。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <DataTable :rows="[]"><template #empty><p role="status">当前没有匹配数据</p></template></DataTable>
</div>
```

若表格采用虚拟滚动，额外检查插槽中的组件身份和焦点行为。不要通过随机 key 强制重建每个单元格来修复状态问题。

## 总结

插槽是 Vue 组件公开 API 的一部分。固定结构、明确命名、类型化 slot props 与业务操作所有权共同决定组件的可维护性。适度开放展示扩展点，比为每种业务情况持续增加组件属性更有效。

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

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<!-- publisher:github-format=3 -->
