# CSS Subgrid 实战：跨卡片内容对齐与多层网格布局

商品目录、套餐比较和后台数据卡片经常出现同一行标题、描述、按钮高度不一致的问题。固定高度会截断较长的文本，而在每个卡片中单独使用 Grid 又无法共享行尺寸。CSS Subgrid 可以让嵌套网格沿指定轴继承父网格的轨道，使内容参与同一个尺寸计算过程。本文从卡片目录出发，逐步处理轨道共享、间距、响应式布局和降级策略。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 先识别真正需要对齐的内容

卡片本身等高，并不意味着其内部标题、价格和操作区对齐。应把每个卡片的三个语义区块对应到共享的三条行轨道，而不是按照最长标题猜测一个固定像素高度。下面两张卡片采用相同的内部结构，描述长度则允许不同。

```html
<div>
  <section class="catalog">
    <article class="product"><h2>基础版</h2><p>适合个人使用</p><button type="button">选择基础版</button></article>
    <article class="product"><h2>团队协作专业版</h2><p>包含权限配置、审计记录及多人协作功能。</p><button type="button">选择专业版</button></article>
  </section>
</div>
```

```css
.catalog { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr)); gap: 1rem; }
.product { display: grid; grid-template-rows: auto 1fr auto; gap: .75rem; }
```

## 2. 通过 subgrid 共享行轨道

在父网格中，每个卡片跨越三行，再将卡片的行模板设为 subgrid。这使同一批卡片的对应行由父网格统一确定尺寸。这里按普通自动放置顺序排列；如果人为设置跨列或改变放置顺序，必须检查卡片是否仍处于同一行组。

```html
<div>
  <section class="catalog aligned">
    <article class="product"><h2>轻量版</h2><p>基础功能</p><button type="button">启用</button></article>
    <article class="product"><h2>企业版</h2><p>支持多个项目空间及独立访问控制。</p><button type="button">咨询</button></article>
  </section>
</div>
```

```css
@supports (grid-template-rows: subgrid) {
  .aligned .product { grid-row: span 3; grid-template-rows: subgrid; }
}
```

## 3. 控制内部元素的默认边距

标题和段落默认 margin 也会影响轨道尺寸。如果样式表没有统一重置，这些边距可能与 grid gap 叠加。对组件内部的直接子元素局部归零即可，不需要修改全站标题样式。

```html
<div>
  <article class="product">
    <h2>存储扩展</h2>
    <p>按需增加可用容量。</p>
    <button type="button">查看方案</button>
  </article>
</div>
```

```css
.product > :is(h2, p) { margin: 0; }
.product > button { align-self: end; justify-self: start; }
```

## 4. 列方向也可以继承轨道

对于名称、数量、状态组成的记录表，父容器定义列宽，嵌套记录组跨越全部列并继承列轨道。普通嵌套 Grid 的列宽彼此独立，subgrid 则能让不同组使用相同的对齐基准。表格数据若需要原生表格语义，应仍优先考虑 table；此处演示的是分组摘要布局。

```html
<div>
  <section class="record-grid" aria-label="库存摘要">
    <div class="record"><span>标准配件</span><span>24 件</span><span>充足</span></div>
    <div class="record"><span>扩展模块</span><span>3 件</span><span>待补充</span></div>
  </section>
</div>
```

```css
.record-grid { display: grid; grid-template-columns: minmax(0, 2fr) 1fr 1fr; gap: .75rem; }
.record { display: grid; grid-column: 1 / -1; grid-template-columns: minmax(0, 2fr) 1fr 1fr; }
@supports (grid-template-columns: subgrid) {
  .record { grid-template-columns: subgrid; }
}
```

## 5. 使用命名轨道表达布局意图

父网格命名线可以被 subgrid 使用。字段名、值、操作这样相对稳定的业务区域适合命名，而不必在所有子组件中记忆数字索引。以下每一行本身是一个跨三列的子网格。

```html
<div>
  <section class="settings-grid">
    <div class="settings-row"><span class="field-name">通知频率</span><span class="field-value">每日</span><button class="field-action">修改</button></div>
  </section>
</div>
```

```css
.settings-grid { display: grid; grid-template-columns: [label] minmax(0, 1fr) [value] 1fr [action] auto [end]; }
.settings-row { display: grid; grid-column: 1 / -1; grid-template-columns: subgrid; }
.field-name { grid-column: label / value; }
.field-value { grid-column: value / action; }
.field-action { grid-column: action / end; }
```

## 6. 为长文本保留可收缩空间

共享轨道也受内容固有尺寸影响。连续的订单编号、英文标识或长文件名可能撑大网格。对于可换行的文本，可以用 minmax(0, 1fr) 配合 overflow-wrap；不要默认对所有内容使用省略号，因为关键标识可能需要完整复制。

```html
<div>
  <section class="record-grid">
    <div class="record"><span class="record-key">build_artifact_customer_workspace_release_candidate</span><span>2 MB</span><span>可用</span></div>
  </section>
</div>
```

```css
.record-key { min-inline-size: 0; overflow-wrap: anywhere; }
```

## 7. 区分父网格与卡片内部间距

子网格默认沿共享轴沿用父网格的 gap，但可以在子网格上覆盖。不同 gap 会改变内容在轨道中的相对位置，因此对齐要求严格的卡片最好沿共享轴使用一致的间距，另一个轴可以独立设置。

```html
<div>
  <section class="catalog aligned compact">
    <article class="product"><h2>备份服务</h2><p>保留历史版本。</p><button>配置</button></article>
  </section>
</div>
```

```css
.compact { row-gap: .5rem; column-gap: 1.25rem; }
.compact .product { row-gap: inherit; }
```

## 8. 在窄屏中取消不必要的共享

单列卡片之间没有横向比较关系，可以恢复卡片内部独立布局，避免维护多行分组。媒体断点仅是示例，真实项目应根据实际卡片最小宽度选择。

```html
<div>
  <section class="catalog aligned">
    <article class="product"><h2>移动端设置</h2><p>调整提醒和显示模式。</p><button>打开</button></article>
  </section>
</div>
```

```css
@media (max-width: 32rem) {
  .catalog { grid-template-columns: minmax(0, 1fr); }
  .aligned .product { grid-row: auto; grid-template-rows: auto 1fr auto; }
}
```

## 9. 处理可选字段与轨道占位

如果一张卡片缺少描述，自动放置可能把按钮移到第二行。应明确指定各业务块的位置，或者保留有意义的空状态。不要为了对齐增加可聚焦的空控件。

```html
<div>
  <section class="catalog aligned">
    <article class="product"><h2>试用版</h2><button type="button">开始试用</button></article>
    <article class="product"><h2>标准版</h2><p>包含常用配置。</p><button type="button">选择</button></article>
  </section>
</div>
```

```css
.aligned .product > h2 { grid-row: 1; }
.aligned .product > p { grid-row: 2; }
.aligned .product > button { grid-row: 3; }
```

## 10. 用真实内容验证对齐效果

验证时应改变文字长度、系统字号、按钮文案和容器宽度，并检查卡片的 DOM 阅读顺序。浏览器的 Grid 调试工具能展示父级轨道与子网格线，便于定位是哪一项内容撑高了共享行。

```html
<div>
  <section class="catalog aligned">
    <article class="product"><h2>长期维护支持与团队管理</h2><p>包含完整的配置说明和历史记录查询能力。</p><button>查看完整支持范围</button></article>
    <article class="product"><h2>个人版</h2><p>单人使用。</p><button>查看</button></article>
  </section>
</div>
```

## 总结

Subgrid 解决的是跨组件轨道协调，而非所有自适应布局问题。优先明确需要共享的轴，保持结构和轨道数量一致，再用常规 Grid 作为降级。对于纯粹的等高卡片，普通 Grid 或 Flexbox 可能已经足够。

- 从党性入手 抓住作风问题本质
- 暴雨暴雪来了！大降温
- 小区禁止外卖上楼 机器人送1次0.99元
- 世界最快高铁列车完成设计定型
- 甲亢哥现身上海跳闪身步
- 国乒将与日本争冠
- “山野系男明星”越来越多
- L-15E高级教练机“回娘家”
- 独居女孩遇害：房东2天后发现异常报警
- 国务院安委会对福建隧道火灾挂牌督办
- 女明星不一定要穿裙子一样漂亮
- 日常接触购物小票会致癌？谣言
- “大巴司机开小门逃跑 没通知乘客”
- 王楚钦爆冲名场面
- 7岁女童叼风车摔倒 木棍直插脖颈
- 重卡女司机在长沙开嗓 唱进全国十强
- 娜扎被裙子勒红了
- 南京通报“女子怀疑大爷偷拍”
- 陆军特战队超萌小摩托全网求同款
- 李乃文：我算计朱瞻基 我是计算基
- 甲亢哥现身上海外滩打太极
- 田曦薇红毯造型像把丝巾裹身上
- 卡卡现身重庆 球迷扛20多斤相框追星
- 这些证书能抵个税
- 娜扎红毯被喊全名的反应
- 物业费涨价 业主该不该交
- 小区飘下大量百元钞票 目击者发声
- 比尔盖茨炮轰马斯克
- 长沙气温狂飙至30℃ 12月穿短袖
- 王楚钦神仙球
- 尖叫之夜田曦薇姜珮瑶撞衫
- 22岁男生爬山失联28天家属发声
- 国乒8-1击败德国队
- 80孃孃团：把生活过成自己喜欢的样子
- 盖茨：AI抢饭碗不是危言耸听
- 已有车主收到特斯拉FSD推送
- 浙江发现万年云湖遗址
- 林允造型被调侃像扑棱蛾子
- 赛前张雪儿子宣誓忘词 台下欢呼打气
- 遇害华人厨师家属发声：捐献其器官
- 薛之谦确诊单耳疲劳性失聪
- 张雨霏打破100米蝶泳短池亚洲纪录
- 22岁男子网购石膏粉自制牙套被卡
- 沈腾和白鹿像过年来串亲戚的
- 尖叫之夜杨紫C位
- 我们可能低估了周杰伦的赚钱能力
- 田曦薇尖叫之夜第三套造型
- 曾加价也要买的国产大众CC正式停产
- 林诗栋蒯曼3比0横扫德国组合
- 美国今年麻疹确诊病例接近7000例

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<!-- publisher:github-format=3 -->
