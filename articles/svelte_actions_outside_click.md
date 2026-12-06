# Svelte 点击外部关闭面板的 action 实战：事件路径、动态更新与清理

管理后台的列选择菜单、筛选面板和日期选择器常需要在用户点击其他区域时关闭。只监听 document.click 再判断 element.contains，容易在点击触发按钮时误关闭，也可能在 Shadow DOM、多个弹层或组件销毁后出现异常。本文采用 Svelte action 的经典契约（适用于 Svelte 4 和 Svelte 5 兼容场景），实现一个范围明确的外部指针事件工具。键盘关闭和焦点恢复仍由调用方负责。

## 先区分触发器、面板与关闭策略

触发按钮在面板外部，但通常应该被视为受保护区域。若用户点击触发按钮，按钮自身负责切换状态，外部监听器不应抢先关闭。面板以外的指针按下可用于轻量选择器；模态对话框不宜套用同样逻辑，因为模态有焦点约束和可能的确认流程。这里仅实现非模态面板。

```html
<div>
  <section><button type="button" aria-expanded="false" data-trigger>选择列</button><section hidden data-panel><label><input type="checkbox">订单编号</label></section></section>
</div>
```

```typescript
interface OutsideOptions {enabled:boolean;protectedNodes?:readonly (Node|null)[];onOutside:(event:PointerEvent)=>void;}
```

## 使用 composedPath 判断真实事件传播路径

event.target 在 Shadow DOM 中可能被重定向为宿主元素，简单 contains 判断会忽略实际路径信息。composedPath 返回事件传播路径，普通 DOM 和开放 Shadow DOM 中都可用于判断保护节点是否位于路径上。对于 closed shadow root，外部无法查看隐藏内部节点，应将可见宿主视为保护区域，或在相应根内注册逻辑。

```html
<div>
  <section><h3>保护区域</h3><button type="button" data-main>菜单</button><section data-menu><button type="button">内部操作</button></section></section>
</div>
```

```typescript
function isProtected(event:Event,nodes:readonly (Node|null)[]){
 const path=event.composedPath();const target=event.target;
 return nodes.some(node=>node!==null&&(path.includes(node)||(target instanceof Node&&node.contains(target))));
}
```

## pointerdown 和 click 的时机不同

pointerdown 在实际点击动作开始时触发，支持鼠标、触摸和笔。它可能发生在拖动开始时，因此对需要完成 click 才关闭的组件，应选择 click 策略。capture 阶段监听可以在子元素 stopPropagation 之前观察事件，但不应调用 preventDefault 阻止正常焦点行为。这里仅处理主指针及鼠标主键，避免右键菜单无意关闭面板。

```html
<div>
  <section><p>单击面板外区域关闭，内部选项正常处理。</p><label><input type="checkbox">包含已完成记录</label></section>
</div>
```

```typescript
function acceptedPointer(event:PointerEvent){return event.isPrimary&&event.button===0;}
```

## 实现可更新、可销毁的 Svelte action

Svelte action 接收元素及参数，返回 update 和 destroy。监听器只安装在当前 ownerDocument，不依赖全局 document，便于在 iframe 或不同文档使用。参数改变后更新闭包引用，避免每次更新注册重复监听器。销毁时用同一函数与 capture 选项解除绑定。action 不会在 SSR 阶段操作浏览器 DOM。

```html
<div>
  <section data-action-target><h3>列选择器</h3><label><input type="checkbox" name="customer">客户名称</label><label><input type="checkbox" name="amount">订单金额</label></section>
</div>
```

```typescript
export function outsidePointer(node:HTMLElement,initial:OutsideOptions){
 let options=initial;const doc=node.ownerDocument;
 const listener=(event:PointerEvent)=>{
  if(!options.enabled||!acceptedPointer(event))return;
  if(!isProtected(event,[node,...(options.protectedNodes??[])]))options.onOutside(event);
 };
 doc.addEventListener('pointerdown',listener,true);
 return {update(next:OutsideOptions){options=next;},destroy(){doc.removeEventListener('pointerdown',listener,true);}};
}
```

## Svelte 组件传递稳定保护区域

下面使用经典 Svelte 组件语法。触发按钮通过 bind:this 获取元素引用，参数变化时 action 的 update 接收最新值。条件渲染关闭面板后，action 随节点销毁；如果使用隐藏而非销毁，enabled 必须与实际打开状态同步。按钮类型设为 button，防止嵌入表单后意外提交。

```html
<div>
  <section><button type="button" aria-expanded="true" aria-controls="order-fields">订单列</button><section id="order-fields"><label><input type="checkbox">金额</label></section></section>
</div>
```

```svelte
<script lang="ts">
 import {outsidePointer} from './outsidePointer';
 export let panelId:string;let open=false;let trigger:HTMLButtonElement|null=null;
 function close(){open=false;}
</script>
<button type="button" bind:this={trigger} aria-expanded={open} aria-controls={open?panelId:undefined} on:click={()=>open=!open}>选择列</button>
{#if open}<section id={panelId} use:outsidePointer={{enabled:open,protectedNodes:[trigger],onOutside:close}} aria-label="选择列"><label><input type="checkbox">订单金额</label><label><input type="checkbox">客户名称</label></section>{/if}
```

## 键盘关闭需要单独实现和焦点策略

外部 pointer 事件不能覆盖键盘用户。Escape 可以作为面板关闭命令，关闭后将焦点返回触发按钮；但点击外部时不应总是强行返回焦点，否则用户无法继续操作刚点击的其他输入框。下面的 Escape 处理函数只绑定到打开面板内部或触发器，不在全局吞掉所有 Escape。

```html
<div>
  <section><button type="button" data-open>筛选条件</button><section><label>关键词<input name="q"></label><button type="button" data-close>关闭</button></section></section>
</div>
```

```typescript
function escapeHandler(event:KeyboardEvent,close:()=>void,trigger:HTMLElement|null){
 if(event.key!=='Escape'||event.defaultPrevented||event.isComposing)return;
 event.preventDefault();event.stopPropagation();close();trigger?.focus();
}
```

## 嵌套面板需要明确谁拥有最上层关闭权

当列选择器内打开一个子面板时，父面板不应因为点击子面板的传送节点而关闭。若使用多个独立 action，可以把子面板根节点加入父面板 protectedNodes；更复杂的系统需要维护弹层栈，只允许最上层处理外部事件。下面的栈仅管理标识与关闭资格，不负责 DOM 或焦点，且在组件销毁时必须 unregister。

```html
<div>
  <section><h3>筛选面板</h3><button type="button">打开高级条件</button><section data-child-panel><label>最小金额<input type="number"></label></section></section>
</div>
```

```typescript
function createLayerStack(){
 const layers:symbol[]=[];
 return {register(){const id=Symbol();layers.push(id);return {isTop:()=>layers.at(-1)===id,unregister(){const i=layers.indexOf(id);if(i>=0)layers.splice(i,1);}};}};
}
```

## 动态参数更新时避免捕获旧回调

组件重新渲染后，onOutside 可能引用新的筛选范围或权限状态。如果 action 安装时直接解构初始回调，后续 update 仍可能调用旧函数。本文 listener 每次从 options 读取最新值。对于一个文档中数量很大的面板，只有打开状态才需要安装监听器，或者集中注册单个文档监听器；是否优化应根据真实数量与测量决定。

```html
<div>
  <section><p role="status" data-panel-state>当前筛选面板</p><button type="button" data-disable-outside>禁止外部关闭</button></section>
</div>
```

```typescript
function guardedOptions(open:boolean,dirty:boolean,trigger:HTMLElement|null,close:()=>void):OutsideOptions{
 return {enabled:open&&!dirty,protectedNodes:[trigger],onOutside:()=>close()};
}
```

## 测试内部、外部、更新与销毁四类事件

使用浏览器测试环境创建按钮、面板和外部目标，向各处派发具有 bubbles 与 composed 的 PointerEvent。测试需要支持 PointerEvent；若 jsdom 不完整，应在真实浏览器环境运行。先验证内部及触发器不会关闭，然后外部关闭一次，再调用 update 禁止关闭，最后 destroy 后确认无回调。

```html
<div>
  <section><h3>外部关闭验收</h3><button data-test-trigger>触发器</button><section data-test-panel>内部</section><button data-test-outside>外部目标</button></section>
</div>
```

```typescript
function verifyOutsideAction(trigger:HTMLElement,panel:HTMLElement,other:HTMLElement){
 let calls=0;const options={enabled:true,protectedNodes:[trigger],onOutside:()=>{calls++;}};
 const handle=outsidePointer(panel,options);
 const press=(node:HTMLElement)=>node.dispatchEvent(new PointerEvent('pointerdown',{bubbles:true,composed:true,isPrimary:true,button:0}));
 press(trigger);press(panel);console.assert(calls===0);press(other);console.assert(Number(calls)===1);
 handle.update({...options,enabled:false});press(other);console.assert(Number(calls)===1);
 handle.destroy();press(other);console.assert(Number(calls)===1);
}
```

## 不将 action 当成通用弹窗管理系统

外部点击只是一个输入事件。模态关闭、未保存修改、嵌套焦点管理和 Escape 优先级需要更高层协议。对于原生 popover 等具备 light dismiss 的组件，应先判断是否需要重复实现外部监听。验收时覆盖触摸、键盘、多个打开面板和组件反复挂载，确保 action 不影响其他正常交互，也不会在关闭之后继续持有组件资源。

```html
<div>
  <dl><dt>外部指针</dt><dd>请求关闭</dd><dt>Escape</dt><dd>关闭并恢复焦点</dd><dt>销毁</dt><dd>解除事件监听</dd></dl>
</div>
```

```typescript
type CloseReason='outside'|'escape'|'trigger';
function shouldRestoreFocus(reason:CloseReason){return reason==='escape';}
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

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<!-- publisher:github-format=3 -->
