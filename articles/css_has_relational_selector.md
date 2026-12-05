# CSS :has() 实战：基于子元素状态构建声明式界面

表单错误、卡片选中态、导航展开态经常需要 JavaScript 为父容器增删 class。对于完全由 DOM 状态决定的视觉变化，关系伪类 :has() 可以把部分逻辑移到 CSS 中。本文讨论其匹配范围、选择器权重、动态状态、可访问性以及兼容降级，避免把样式判断误用成业务状态管理。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 让包含选中项的卡片改变外观

复选框的 checked 状态由浏览器维护，外层卡片无需额外维护一个 selected 类。直接子元素关系明确时，用 > 限定匹配范围，避免嵌套其他复选框时误触发。

```html
<div>
  <label class="choice-card">
    <input type="checkbox" name="features" value="backup">
    <span>开启自动备份</span>
  </label>
</div>
```

```css
.choice-card { display: flex; gap: .5rem; border: 1px solid #aaa; padding: 1rem; }
.choice-card:has(> input:checked) { border-color: #1769aa; background: #eef6ff; }
```

## 2. 显示用户交互后的字段错误

普通 :invalid 可能在用户尚未输入时就匹配 required 字段。支持 :user-invalid 的浏览器可以在用户产生校验交互后展示反馈。错误提示仍应与输入关联，服务端也必须独立校验。

```html
<div>
  <div class="field">
    <label for="billing-email">账单邮箱</label>
    <input id="billing-email" type="email" required aria-describedby="billing-error">
    <p id="billing-error" class="error">请输入有效邮箱地址。</p>
  </div>
</div>
```

```css
.field .error { display: none; }
.field:has(input:user-invalid) .error { display: block; color: #b42318; }
```

## 3. 有图片的卡片采用双栏布局

卡片内容可能来自不同接口，有些记录缺少图片。默认单栏，有媒体节点时才切换为双栏；布局规则不需要依赖 JavaScript 复制是否存在图片这一事实。

```html
<div>
  <article class="media-card">
    <img src="preview.webp" alt="项目界面预览" width="120" height="80">
    <div><h2>项目预览</h2><p>查看配置结果。</p></div>
  </article>
</div>
```

```css
.media-card { display: grid; gap: 1rem; }
.media-card:has(> img) { grid-template-columns: auto minmax(0, 1fr); }
.media-card img { max-inline-size: 100%; height: auto; }
```

## 4. 根据相邻元素调整分隔线

:has() 的参数可以包含相对选择器，包括 + 和 ~。例如，只为后面仍有条目的列表项增加分隔线。不改变 DOM 顺序，也不必提前计算最后一项。此处 :not(:last-child) 也可以实现类似效果，选择表达意图最清晰的方式。

```html
<div>
  <ul class="settings-list">
    <li>账户设置</li><li>安全设置</li><li>通知设置</li>
  </ul>
</div>
```

```css
.settings-list > li:has(+ li) { border-block-end: 1px solid #ddd; padding-block-end: .75rem; }
```

## 5. 识别展开中的原生折叠区域

details 的 open 属性直接表达展开状态。容器可以根据这一状态改变标题区样式，而不用监听 toggle 事件再同步一个纯视觉变量。

```html
<div>
  <section class="faq-card">
    <details><summary>如何恢复历史版本？</summary><p>在版本管理界面选择目标记录。</p></details>
  </section>
</div>
```

```css
.faq-card:has(> details[open]) { background: #f3f5f8; }
.faq-card:has(> details[open]) summary { font-weight: 700; }
```

## 6. 用 :focus-within 处理焦点边界

如果需求只是任意后代得到焦点时强调区域，:focus-within 通常比 :has(:focus) 更直接。需要区分具体输入与其他按钮时，再用关系选择器细化条件。不要删除原生焦点轮廓。

```html
<div>
  <form class="search-box" role="search">
    <label for="query-text">搜索项目</label>
    <input id="query-text" type="search">
    <button type="submit">查询</button>
  </form>
</div>
```

```css
.search-box:focus-within { outline: 1px solid #6688aa; }
.search-box:has(> input:focus-visible) button { font-weight: 600; }
```

## 7. 避免选择器权重不断增长

:has() 的权重由其参数列表中最高权重的选择器决定。若在参数中使用 ID，会提高覆盖成本。对于可复用组件，可以用 :where() 将条件的权重归零，让业务层能够正常覆盖。

```html
<div>
  <article class="notice-card">
    <p class="notice-text" data-level="warning">存储空间接近容量限制。</p>
  </article>
</div>
```

```css
.notice-card:has(> :where([data-level="warning"])) { border-inline-start: .25rem solid #b86c00; }
.notice-card { padding: 1rem; }
```

## 8. 不要用 CSS 推导真实权限

隐藏管理按钮只影响外观，不代表用户没有权限访问相关接口。服务器必须独立判断授权。CSS 可根据按钮是否禁用改变提示区，但不能替代业务检查。

```html
<div>
  <section class="permission-card">
    <button type="button" disabled>删除项目</button>
    <p class="permission-note">当前角色没有删除权限。</p>
  </section>
</div>
```

```css
.permission-card .permission-note { display: none; }
.permission-card:has(> button:disabled) .permission-note { display: block; }
```

## 9. 兼容旧环境时使用渐进增强

默认样式应保证内容可读，随后通过 @supports 检查关系选择器支持情况。不要在不支持的浏览器中使关键信息依赖新选择器才能出现。

```html
<div>
  <fieldset class="plan-group">
    <legend>订阅方案</legend>
    <label class="choice-card"><input type="radio" name="plan" value="basic" checked> 基础版</label>
    <label class="choice-card"><input type="radio" name="plan" value="team"> 团队版</label>
  </fieldset>
</div>
```

```css
@supports selector(.choice-card:has(> input:checked)) {
  .choice-card:has(> input:checked) { outline: 2px solid #1769aa; }
}
```

## 10. 限制匹配范围并检查动态更新

大规模动态 DOM 中，宽泛的祖先选择器可能增加样式失效范围。优先限定到具体组件和直接子元素，并使用浏览器性能工具观察实际变化。不能仅凭使用 :has 就认定页面更快或更慢。

```html
<div>
  <section class="task-row">
    <input type="checkbox" aria-label="标记任务完成">
    <span class="task-name">检查构建结果</span>
  </section>
</div>
```

```css
.task-row:has(> input:checked) > .task-name { text-decoration: line-through; }
.task-row { display: flex; gap: .75rem; }
```

## 总结

:has() 最适合把已有 DOM 状态映射为视觉表现。限制匹配范围、控制选择器权重并提供可读的降级样式，能够减少不必要的状态同步代码。网络结果、用户授权和业务流程仍应由应用逻辑负责。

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

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<!-- publisher:github-format=3 -->
