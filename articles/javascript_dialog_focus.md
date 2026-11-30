# 原生 JavaScript 弹窗开发实战：Dialog、焦点管理与无障碍交互

复杂后台经常同时包含确认弹窗、编辑弹窗和帮助面板。自行维护遮罩、层级和键盘行为容易产生焦点丢失。原生 dialog 提供模态展示机制，本文围绕一个资料编辑弹窗说明如何正确打开、提交、关闭和测试。示例均为局部结构，可按需要组合。

## 1. 定义弹窗语义

dialog 的模态打开方式是 showModal，而不是手动切换 display。标题通过 aria-labelledby 关联，输入字段继续使用正常的 label。

```html
<div>
  <dialog data-editor aria-labelledby="editor-title">
    <h2 id="editor-title">编辑资料</h2>
    <label>名称 <input name="name" required></label>
  </dialog>
</div>
```

## 2. 控制打开入口

重复调用打开操作前先检查状态。对于同一个组件，缓存节点引用比每次点击重新搜索整页更清晰。

```html
<div>
  <button type="button" data-open-editor>编辑资料</button>
</div>
```

```js
const dialog = document.querySelector('[data-editor]');
const opener = document.querySelector('[data-open-editor]');
opener.addEventListener('click', () => {
  if (!dialog.open) dialog.showModal();
});
```

## 3. 选择初始焦点

表单弹窗通常把焦点放在第一个必要字段；复杂提示弹窗可以先让用户阅读标题或说明。不要每次状态更新都强行聚焦输入框。

```html
<div>
  <dialog aria-label="修改显示名称">
    <label>显示名称 <input name="displayName" autofocus required></label>
    <button type="button" data-close>取消</button>
  </dialog>
</div>
```

## 4. 使用原生关闭语义

method="dialog" 的表单提交会关闭所在弹窗，并设置 returnValue；它并不向服务器发送 HTTP 请求。适合纯本地确认。

```html
<div>
  <dialog data-confirm>
    <form method="dialog">
      <p>是否放弃尚未保存的修改？</p>
      <button value="cancel">继续编辑</button>
      <button value="discard">放弃修改</button>
    </form>
  </dialog>
</div>
```

```js
const confirmDialog = document.querySelector('[data-confirm]');
confirmDialog.addEventListener('close', () => {
  if (confirmDialog.returnValue === 'discard') resetDraft();
});
```

## 5. 区别关闭事件与取消事件

Escape 通常触发 cancel，随后可能关闭弹窗。若业务确实需要阻止放弃草稿，可在 cancel 时调用 preventDefault；不要无条件禁用所有键盘关闭方式。

```html
<div>
  <p data-unsaved-notice role="status">修改尚未保存</p>
  <button type="button" data-discard>放弃修改</button>
</div>
```

```js
dialog.addEventListener('cancel', event => {
  if (hasUnsavedChanges()) {
    event.preventDefault();
    showDiscardConfirmation();
  }
});
```

## 6. 异步保存不等于原生提交关闭

需要服务器确认的编辑表单不应使用 method="dialog" 自动关闭。应先阻止默认导航，再等待业务保存成功。

```html
<div>
  <form data-save-form>
    <label>备注 <textarea name="note"></textarea></label>
    <button type="submit">保存</button>
    <p role="alert" data-save-error></p>
  </form>
</div>
```

```js
async function submitEditor(event) {
  event.preventDefault();
  const form = event.currentTarget;
  const button = event.submitter;
  if (form.dataset.saving === 'true') return;
  const data = new FormData(form);
  form.dataset.saving = 'true';
  if (button) button.disabled = true;
  try { await saveProfile(data); dialog.close('saved'); }
  catch { form.querySelector('[data-save-error]').textContent = '保存失败'; }
  finally { delete form.dataset.saving; if (button) button.disabled = false; }
}
```

## 7. 关闭后恢复焦点

浏览器有原生焦点恢复行为，但触发按钮可能在异步列表更新中被移除。准备一个合理的后备焦点目标，避免键盘用户丢失位置。

```html
<div>
  <h2 tabindex="-1" data-list-heading>资料列表</h2>
  <button type="button" data-edit-row>编辑选中记录</button>
</div>
```

```js
let previousFocus;
function openEditor() {
  previousFocus = document.activeElement;
  dialog.showModal();
}
dialog.addEventListener('close', () => {
  const target = previousFocus?.isConnected
    ? previousFocus : document.querySelector('[data-list-heading]');
  target?.focus();
});
```

## 8. 通过 backdrop 管理遮罩样式

模态弹窗位于浏览器的顶层，其遮罩可通过 ::backdrop 定义。普通容器的 z-index 无法等价替代顶层机制。

```html
<div>
  <dialog class="editor-modal" aria-label="编辑信息">
    <p>此处展示编辑表单。</p>
  </dialog>
</div>
```

```css
.editor-modal { max-inline-size: min(36rem, 90vw); border: 0; border-radius: .75rem; }
.editor-modal::backdrop { background: rgb(0 0 0 / 45%); }
```

## 9. 处理移动端可滚动内容

弹窗内容较长时，限制弹窗自身高度，并让正文内部滚动。固定高度表单可能在软键盘弹出后遮挡关键操作。

```html
<div>
  <dialog class="long-dialog">
    <header><h2>详细设置</h2></header>
    <section class="dialog-body">设置项</section>
    <footer><button type="button">完成</button></footer>
  </dialog>
</div>
```

```css
.long-dialog { max-block-size: 85dvh; }
.dialog-body { max-block-size: 60dvh; overflow: auto; }
```

## 10. 验证交互边界

使用真实键盘检查 Tab、Shift+Tab、Escape 和提交行为。还要测试保存失败、打开多个弹窗以及触发按钮被移除的情况。

```html
<div>
  <ul aria-label="弹窗验收项目">
    <li>初始焦点正确</li><li>关闭后焦点可恢复</li>
    <li>网络错误不丢失输入</li>
  </ul>
</div>
```

自动化测试应检查可访问名称及实际焦点，而不仅是断言 open 属性。对于不支持 dialog 的运行环境，再根据兼容要求安排降级。

## 总结

原生 dialog 可以减少许多重复的模态交互实现，但业务保存状态和草稿恢复仍需要应用负责。清晰的关闭协议、合理的焦点管理和实际键盘测试比单纯调整遮罩样式更重要。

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

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<!-- publisher:github-format=3 -->
