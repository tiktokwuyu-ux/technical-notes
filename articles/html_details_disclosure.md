# 原生 details 折叠面板实战：互斥展开、异步内容与状态恢复

设置帮助页通常包含多个可展开的说明面板。传统实现手写点击、键盘和展开属性，容易让视觉状态与辅助技术状态不一致。HTML details 和 summary 已经提供原生 disclosure 行为。本文以帮助中心为例，处理单组互斥、按需读取内容、失败重试、深链接及历史恢复。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 使用 summary 作为原生展开控制

summary 是 details 的摘要标签，应作为第一个 summary 子元素。用户通过鼠标或键盘激活它即可切换 open 状态。不要再为 summary 添加 role=button 或额外模拟 Enter，避免一次操作切换两次。摘要应简洁描述内容，复杂编辑控件放在可展开正文内部。

```html
<div>
  <details><summary>如何修改通知偏好？</summary><p>打开账户设置后选择通知渠道并保存。</p></details>
</div>
```

## 2. 通过 open 属性读取真实展开状态

open 是布尔属性，出现即表示真，open="false" 仍然展开。JavaScript 可以读取或设置 details.open。toggle 事件在状态改变后通知，短时间连续变化可能被合并，因此处理器应读取当前 open，而不是把每个 toggle 当作一次精确计数。

```html
<div>
  <details open data-panel="account"><summary>账户相关设置</summary><p>当前账户偏好保存在服务端。</p></details>
</div>
```

```javascript
function setExpanded(details,expanded){details.open=Boolean(expanded);}
```

## 3. 对单组互斥使用明确的分组规则

支持 details name 分组的浏览器可以让相同 name 的元素最多一个展开。同名分组可能跨不相邻的元素，所以不同帮助区域应使用不同名称。需要兼容未支持该行为的目标浏览器时，可在组内监听 toggle，展开某项时关闭其他项；不要把所有页面上的 details 混成一组。

```html
<div>
  <section data-faq-group><details name="billing-faq"><summary>如何查看账单？</summary><p>进入账单列表。</p></details><details name="billing-faq"><summary>如何下载发票？</summary><p>选择已完成账单。</p></details></section>
</div>
```

```javascript
function bindExclusive(group){
  const life=new AbortController();
  const panels=[...group.querySelectorAll(':scope > details')];
  for(const panel of panels)panel.addEventListener('toggle',()=>{
    if(panel.open)for(const other of panels)if(other!==panel)other.open=false;
  },{signal:life.signal});
  return ()=>life.abort();
}
```

## 4. 将按需读取状态与展开状态分离

首次展开可能需要从同源接口读取帮助详情。展开不代表已经加载，关闭也不一定要删除已取得的内容。使用 idle、loading、ready、error 描述读取状态，避免重复请求。内容应在用户明确展开后获取；标题和基本说明仍应在初始文档中存在。

```html
<div>
  <details data-topic="export"><summary>如何导出报表？</summary><p role="status" data-state></p><section data-content></section><button type="button" data-retry hidden>重试</button></details>
</div>
```

```javascript
async function loadTopic(id,signal){
  const response=await fetch('/api/help/'+encodeURIComponent(id),{signal});
  if(!response.ok)throw new Error(`HTTP ${response.status}`);
  const result=await response.json();if(typeof result?.text!=='string')throw new Error('帮助内容格式无效');
  return result.text;
}
```

## 5. 建立单面板加载控制器

下面实现只在第一次展开时加载，失败后允许显式重试。即使读取期间面板被关闭，已返回的帮助文本仍可保留供再次打开；卸载才终止请求。状态和内容使用 textContent，若需要富文本，应采用明确的安全渲染策略而不是把接口字符串直接赋给 innerHTML。

```html
<div>
  <details data-topic="reports"><summary>报表权限说明</summary><p role="status" data-state></p><section data-content></section><button type="button" data-retry hidden>重新读取</button></details>
</div>
```

```javascript
function bindHelp(panel,load=loadTopic){
  const life=new AbortController();let phase='idle';
  const state=panel.querySelector('[data-state]');
  const content=panel.querySelector('[data-content]');
  const retry=panel.querySelector('[data-retry]');
  async function start(){
    if(!panel.open||phase==='loading'||phase==='ready')return;
    phase='loading';state.textContent='读取中';retry.hidden=true;
    try{const text=await load(panel.dataset.topic,life.signal);if(life.signal.aborted)return;
      content.textContent=text;phase='ready';state.textContent='';
    }catch{if(life.signal.aborted)return;phase='error';state.textContent='读取失败';retry.hidden=false;}
  }
  panel.addEventListener('toggle',()=>{if(panel.open&&phase==='idle')void start();},{signal:life.signal});
  retry.addEventListener('click',start,{signal:life.signal});
  if(panel.open)void start();return ()=>life.abort();
}
```

## 6. 从深链接打开对应帮助主题

通过 URL fragment 可以定位帮助主题，但不能把未经处理的 fragment 直接拼进 CSS 选择器。使用 getElementById 或从受控数据映射中查找节点。若目标 details 在折叠状态，显式设置 open 后再定位，确保内容可见；页面初次打开不必自动改变用户键盘焦点。

```html
<div>
  <nav aria-label="帮助索引"><a href="#billing-topic">账单说明</a></nav><details id="billing-topic"><summary>账单说明</summary><p>账单按结算周期显示。</p></details>
</div>
```

```javascript
function revealHash(){
  let id;try{id=decodeURIComponent(location.hash.slice(1));}catch{return;}
  const panel=document.getElementById(id);
  if(panel instanceof HTMLDetailsElement){panel.open=true;panel.scrollIntoView({block:'start'});}
}
```

## 7. 持久化展开状态时避免覆盖深链接

用户希望刷新后保持上次阅读位置，可以保存每组当前展开的主题 ID。优先处理明确的深链接，其次使用本地偏好，最后应用默认展开项。存储失败不应影响帮助页工作。恢复时只匹配组内已存在的主题，避免因内容升级引用不存在的节点。

```html
<div>
  <section data-group="help"><details data-topic="payment"><summary>支付方式</summary><p>在订单页查看支持的方式。</p></details></section>
</div>
```

```javascript
function restorePanel(group,saved){
  for(const panel of group.querySelectorAll(':scope > details[data-topic]'))panel.open=panel.dataset.topic===saved;
}
```

## 8. 处理关闭面板时的焦点

如果面板正文包含可聚焦的按钮，程序化关闭时可能让当前焦点落在不可见区域。关闭前判断活动元素是否处于正文，必要时将焦点移到对应 summary。用户自己点击 summary 关闭时通常已经聚焦控制器，不应无条件抢走其他位置的焦点。

```html
<div>
  <details><summary>高级说明</summary><section><p>可执行以下检查。</p><button type="button" data-check>检查连接</button></section></details>
</div>
```

```javascript
function closePanel(panel){
  const summary=panel.querySelector(':scope > summary');
  if(panel.contains(document.activeElement)&&document.activeElement!==summary)summary?.focus();
  panel.open=false;
}
```

## 9. 验证原生交互和异步恢复

测试键盘打开与关闭、同组互斥、不同组独立、直接设置 open 和重复 toggle。异步加载使用可控 Promise，验证关闭后重新展开不重复读取，首次失败后可重试。还要测试深链接与历史偏好冲突，以及销毁组件后异步完成不修改旧节点。

```html
<div>
  <section><h3>帮助面板验收</h3><ol><li>原生键盘操作</li><li>同组仅展开一项</li><li>失败后重试保留主题</li></ol></section>
</div>
```

```javascript
// 在浏览器测试中聚焦 summary，发送 Enter，检查 details.open；
// 对异步帮助服务计数，成功后关闭再打开不应增加读取次数。
```

## 10. 选择 disclosure 而不是把所有内容改成弹窗

details 适合页面内逐步披露说明，不适合作为要求用户必须完成的模态任务，也不应代替具有复杂导航模式的控件。关键错误和必须阅读的安全提示不应默认藏在折叠正文中。保留原生语义，只在分组、数据加载与状态恢复这些业务层面增加必要逻辑。

```html
<div>
  <section><h2>需要立即处理的错误</h2><p role="alert" data-required-action></p><details><summary>更多排查信息</summary><p>附加诊断说明。</p></details></section>
</div>
```

- 从张居正法之必行看总书记用典考量
- 四连冠！国乒8比1力克日本
- 杭州12月气温31°C 西湖边上演乱穿衣
- 蓝天上的答卷
- 你在南方艳阳高照 我在北方大雪纷飞
- 王楚钦打崩张本智和
- 机器狼狼窝将展出
- 浪琴向赵丽颖道歉
- 特鲁姆普vs吴宜泽
- 大同强降雪 红墙飞檐美如水墨画
- 斯诺克要成我们的新国球了吗
- 中国科协辟谣新病害会致香蕉灭绝
- 36岁妈妈满头白发去墓地看望孩子
- 纽约华人社区已为梁杰才募集300万元
- 王楚钦2比1张本智和
- 王楚钦倒地爆冲救球
- 孙颖莎3比0横扫张本美和
- 1岁4个月娃乘车偶遇满车人民子弟兵
- 南京零元面馆沿街店铺均关店
- 记者登寒光乙驾驶舱自嘲太胖坐不下
- 北京大雪被外卖员的背影戳中了
- 李在明回忆戒严：妻子哭着开车送他
- 天安门武警雪中站成最美风景
- 新郎被挤到里面 主持人高情商救场
- 男子怂恿他人喝农药身亡被控故意杀人
- 宁波一高中生跑出世界冠军
- 刘亦菲阿布扎比观赛F1
- 林诗栋蒯曼混双完胜日本
- 人民日报评大结果成流行语
- 17岁英国女孩不来月经查出颅内肿瘤
- 法拉第未来被纳斯达克通知退市
- 时隔1672天 韩国总统重返青瓦台官邸
- 高铁一等座乘客脱鞋将脚放小桌板上
- 现场感受王楚钦的爆冲美学
- 刘亦菲发文为唐嫣庆生
- 孙颖莎回应国乒夺冠
- 顾客打碎酒店窗玻璃遭索赔4万多元
- 本届混团世界杯国乒夺冠之路
- 波兰总理德国外长为何同时访华
- 北京7.4万人备勤扫雪铲冰
- 上海马拉松30年迎“热”考
- 伴檀健次歌声赏故宫唯美雪景
- 本轮雨雪为何范围广持续时间长
- 徐冬冬：将退出演员行业 免费代言椰树
- 特朗普考虑恢复打击伊朗
- 汪明荃回应在酒店开音乐会被指降格
- MH370搜寻公司签7000万美元对赌协议
- 中国篮球名宿陈道宏逝世
- 王楚钦：中国队整体水平世界最强
- 北京山区积雪可达15厘米

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<!-- publisher:github-format=3 -->
