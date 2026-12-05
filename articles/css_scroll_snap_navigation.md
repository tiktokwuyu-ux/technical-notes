# CSS Scroll Snap 实战：构建原生滑动卡片与分页导航

移动端产品卡片、图片浏览和教程步骤常需要在滑动结束时对齐到明确的位置。手写触摸事件和滚动偏移不仅复杂，还容易破坏键盘和触控板行为。Scroll Snap 让浏览器负责吸附位置，JavaScript 只在必要时处理导航与状态反馈。本文实现一个横向卡片浏览区，并讨论纵向吸附、尺寸变化及无障碍边界。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 建立真正的滚动容器

吸附规则必须应用于实际发生滚动的元素。如果父容器并未溢出，设置 scroll-snap-type 不会产生滑动效果。以下卡片使用横向 Grid 自动列，并限制每列宽度。

```html
<div>
  <section class="snap-track" aria-label="产品功能" tabindex="0">
    <article>项目管理</article><article>成员协作</article><article>数据报告</article>
  </section>
</div>
```

```css
.snap-track { display: grid; grid-auto-flow: column; grid-auto-columns: min(85%, 24rem); gap: 1rem; overflow-x: auto; }
.snap-track > article { padding: 1rem; background: #f0f3f5; }
```

## 2. 设置吸附轴与对齐点

scroll-snap-type 决定容器在哪个轴吸附以及吸附严格程度。scroll-snap-align 决定子元素的位置。采用 inline 可跟随书写方向，以下示例使用默认横向书写模式。

```html
<div>
  <section class="snap-track snap-start" aria-label="功能卡片" tabindex="0">
    <article>消息通知</article><article>权限配置</article><article>审计记录</article>
  </section>
</div>
```

```css
.snap-start { scroll-snap-type: inline mandatory; }
.snap-start > article { scroll-snap-align: start; }
```

## 3. 长内容优先使用 proximity

mandatory 会使浏览器更强制地寻找吸附位置。当单个内容区超过可视范围时，严格吸附可能影响用户停在想看的位置。对于高度不同的阅读段落，优先评估 proximity。

```html
<div>
  <section class="chapters" aria-label="使用说明" tabindex="0">
    <article><h2>安装</h2><p>检查运行环境和所需权限。</p></article>
    <article><h2>配置</h2><p>依次完成连接配置和数据目录设置。</p></article>
  </section>
</div>
```

```css
.chapters { max-block-size: 16rem; overflow: auto; scroll-snap-type: block proximity; }
.chapters > article { scroll-snap-align: start; padding-block: 1rem; }
```

## 4. 使用 scroll-padding 避开固定区域

当滚动视口边缘存在遮挡或留白时，scroll-padding 可以调整用于吸附和滚动定位的最佳可视区域。它不会自动创建实际布局空间，需要与容器 padding 或其他布局设计配合。

```html
<div>
  <section class="snap-track snap-start padded-track" aria-label="工作区" tabindex="0">
    <article>默认工作区</article><article>测试工作区</article><article>归档工作区</article>
  </section>
</div>
```

```css
.padded-track { padding-inline: 1rem; scroll-padding-inline: 1rem; }
```

## 5. 为特定元素增加定位余量

scroll-margin 扩大元素的滚动吸附区域，适合为某个章节或焦点项保留独立空间。它不等同于 CSS margin，不负责改变普通布局中元素之间的距离。

```html
<div>
  <section class="chapters" tabindex="0" aria-label="配置步骤">
    <article class="chapter"><h2>第一步：创建项目</h2></article>
    <article class="chapter"><h2>第二步：添加成员</h2></article>
  </section>
</div>
```

```css
.chapter { scroll-margin-block-start: .75rem; }
```

## 6. 提供可操作的前后导航

滑动不应是唯一操作方式。可以用按钮在一组卡片中按索引导航，通过 scrollIntoView 让浏览器处理目标位置。下面函数接收已有容器及索引，并将索引限制到实际范围。

```html
<div>
  <section class="browser">
    <button type="button" data-prev>上一项</button><button type="button" data-next>下一项</button>
    <div class="snap-track snap-start" tabindex="0"><article>概览</article><article>配置</article><article>帮助</article></div>
  </section>
</div>
```

```javascript
function goToCard(track, index) {
  const cards = [...track.children];
  if (!cards.length) return;
  const target = cards[Math.max(0, Math.min(index, cards.length - 1))];
  target.scrollIntoView({ block: 'nearest', inline: 'start', behavior: 'auto' });
}
```

## 7. 不要把滚动偏移当作固定页码

卡片宽度、间距和书写方向都可能变化。用 scrollLeft 除以某个固定宽度容易出现舍入和 RTL 问题。对于等宽且水平 LTR 的卡片，可以比较真实矩形；更复杂布局应明确吸附基准。下面示例选择最靠近容器左边缘的项，不声称获得浏览器内部吸附状态。

```html
<div>
  <section class="snap-track snap-start" data-measure-track tabindex="0" aria-label="文件预览">
    <article>配置文件</article><article>构建日志</article><article>测试报告</article>
  </section>
</div>
```

```javascript
function nearestLeftCard(track) {
  const left = track.getBoundingClientRect().left + track.clientLeft;
  return [...track.children].reduce((best, card) => {
    const distance = Math.abs(card.getBoundingClientRect().left - left);
    return !best || distance < best.distance ? { card, distance } : best;
  }, null)?.card ?? null;
}
```

## 8. 尊重减少动态效果的系统偏好

平滑滚动不应该强制应用于每位用户。将动画偏好交给 CSS 媒体查询，程序调用滚动时使用 auto 以继承容器的 scroll-behavior。

```html
<div>
  <section class="snap-track snap-start smooth-track" tabindex="0" aria-label="课程步骤">
    <article>基础概念</article><article>实践练习</article><article>检查结果</article>
  </section>
</div>
```

```css
.smooth-track { scroll-behavior: smooth; }
@media (prefers-reduced-motion: reduce) {
  .smooth-track { scroll-behavior: auto; }
}
```

## 9. 在动态增删卡片时保留语义身份

浏览器可能在布局变化后重新吸附到原有目标，但业务选择不能完全依赖这种行为。数据更新时保持稳定的记录标识，删除当前项后明确选择邻近记录，而不是无条件跳回第一项。

```html
<div>
  <section class="snap-track snap-start" tabindex="0" aria-label="最近项目">
    <article data-key="project-alpha">项目 Alpha</article>
    <article data-key="project-beta">项目 Beta</article>
  </section>
</div>
```

```javascript
function restoreCard(track, key) {
  const card = [...track.children].find(item => item.dataset.key === key);
  card?.scrollIntoView({ block: 'nearest', inline: 'start' });
}
```

## 10. 验证可访问性和浏览器差异

测试应包含键盘 Tab、方向键滚动、触控板、缩放、长文本和窄屏。滚动区域保留可见焦点，所有内容在禁用吸附时仍然可以访问。若业务必须阻止快速越过某项，可评估 scroll-snap-stop，但不应默认对所有阅读区域启用。

```html
<div>
  <section class="snap-track snap-start" tabindex="0" aria-label="操作说明">
    <article><h2>检查配置</h2><button>查看详情</button></article>
    <article><h2>保存结果</h2><button>查看记录</button></article>
  </section>
</div>
```

```css
.snap-track:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
```

## 总结

Scroll Snap 将滑动定位交给浏览器，减少手写拖动和位置修正。实际设计时要明确滚动轴、吸附严格程度、键盘操作和尺寸变化后的状态恢复，并保持不支持吸附时的基础可用性。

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

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<!-- publisher:github-format=3 -->
