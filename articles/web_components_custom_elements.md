# Web Components 自定义元素实战：属性反射、事件协议和生命周期

跨框架使用的设备状态控件不应依赖某个特定状态管理库。Custom Elements 可以封装浏览器原生组件接口，但需要处理定义时机、属性与 JavaScript property 的差异，以及重复连接文档时的资源管理。本文实现一个设备状态控件，重点讨论公开 API 和生命周期，不涉及样式设计。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 定义自定义元素的公开契约

自定义元素名称需要包含连字符，例如 device-state。属性适合字符串和布尔标记，复杂对象通过 property 传入。对于设备状态，定义 idle、online、offline、error 等允许值，并规定未知值如何展示。不要在构造函数中依赖父节点或未解析的子元素。

```html
<div>
  <device-state state="online" device-name="采集节点"></device-state>
</div>
```

```javascript
const statusLabels={idle:'等待连接',online:'在线',offline:'离线',error:'连接异常'};
function normalizeState(value){return Object.hasOwn(statusLabels,value)?value:'idle';}
```

## 2. 在构造函数中建立内部节点

构造函数负责初始化实例与内部引用。使用 attachShadow 建立内部结构可以减少调用方直接操作内部节点；本例仅创建文本和按钮，不设置样式。通过 textContent 更新状态，避免设备名称被解释为 HTML。需要读取属性和开始订阅时放到适当生命周期。

```html
<div>
  <section><h3>设备状态</h3><device-state state="idle" device-name="任务节点"></device-state></section>
</div>
```

```javascript
function buildStateView(root){
  const name=document.createElement('span');
  const status=document.createElement('output');status.setAttribute('aria-live','polite');
  const refresh=document.createElement('button');refresh.type='button';refresh.textContent='刷新状态';
  root.append(name,status,refresh);return {name,status,refresh};
}
```

## 3. 使用 observedAttributes 响应外部变化

attributeChangedCallback 只针对 observedAttributes 中声明的属性触发。首次设置属性也可能触发回调；渲染函数需要允许元素尚未连接。不要在属性回调中无条件再次设置同一属性，避免递归更新。删除属性应回到明确默认值。

```html
<div>
  <device-state device-name="工作节点" state="offline"></device-state><p>状态变化由上层数据服务提供。</p>
</div>
```

```javascript
// 在自定义元素类内声明：
// static observedAttributes = ['state','device-name'];
// attributeChangedCallback(name, oldValue, newValue) {
//   if(oldValue !== newValue) this.render();
// }
```

## 4. 让 JavaScript property 与 HTML 属性保持一致

字符串状态可以使用 getter 读取 getAttribute，setter 调用 setAttribute。布尔属性应按是否存在判断，不能直接 Boolean(getAttribute())，因为空字符串表示存在。复杂配置对象不要通过属性 JSON 字符串隐式传输，应明确 property 类型与复制策略。

```html
<div>
  <device-state state="error" device-name="节点 B" readonly></device-state>
</div>
```

```javascript
// 类内 property 示例：
// get readOnly(){return this.hasAttribute('readonly');}
// set readOnly(value){this.toggleAttribute('readonly',Boolean(value));}
```

## 5. 组合状态控件完整类

下面的控件把状态渲染和刷新意图区分开来。组件不负责网络请求；外部监听 device-refresh 并提供新状态。connectedCallback 每次连接时注册监听器，disconnectedCallback 取消；这样移动节点或重新挂载不会累积处理器。属性变化只更新已有内部节点。

```html
<div>
  <device-state id="device-a" device-name="消息节点" state="idle"></device-state>
</div>
```

```javascript
class DeviceState extends HTMLElement {
  static observedAttributes=['state','device-name','readonly'];
  #view;#life;
  constructor(){super();this.#view=buildStateView(this.attachShadow({mode:'open'}));}
  get state(){return normalizeState(this.getAttribute('state'));}
  set state(value){this.setAttribute('state',normalizeState(value));}
  connectedCallback(){
    this.#life?.abort();this.#life=new AbortController();
    this.#view.refresh.addEventListener('click',()=>{
      this.dispatchEvent(new CustomEvent('device-refresh',{bubbles:true,composed:true,detail:{name:this.getAttribute('device-name')}}));
    },{signal:this.#life.signal});
    this.#render();
  }
  disconnectedCallback(){this.#life?.abort();this.#life=undefined;}
  attributeChangedCallback(name,oldValue,newValue){if(oldValue!==newValue)this.#render();}
  #render(){
    this.#view.name.textContent=this.getAttribute('device-name')??'未命名设备';
    this.#view.status.textContent=statusLabels[this.state];
    this.#view.refresh.disabled=this.hasAttribute('readonly');
  }
}
if(!customElements.get('device-state'))customElements.define('device-state',DeviceState);
```

## 6. 通过 CustomEvent 公开操作意图

组件向上层分发 refresh 意图，bubbles 允许父容器监听，composed 对跨 shadow 边界事件尤其重要。detail 应是稳定的公开数据，不直接暴露内部 DOM。监听方根据元素关联的设备 ID 请求接口，而不是把显示名称当成唯一身份。

```html
<div>
  <section data-device-list><device-state data-device-id="node-7" state="online" device-name="工作节点"></device-state></section>
</div>
```

```javascript
root.addEventListener('device-refresh',event=>{
  if(!(event.target instanceof DeviceState))return;
  const id=event.target.dataset.deviceId;
  if(id)refreshDevice(id,event.target);
});
```

## 7. 处理元素定义之前的 property 赋值

页面可能先创建未知自定义元素，再异步加载定义模块。提前赋值的 property 可能形成实例自有属性，遮蔽后来原型上的 setter。若组件必须支持这种使用方式，可在连接时升级公开 property：读取自有值、删除该属性，再通过 setter 重新赋值。或者调用方在 whenDefined 后操作。

```html
<div>
  <device-state id="pending-device" device-name="待注册设备"></device-state>
</div>
```

```javascript
async function setDeviceState(id,value){
  await customElements.whenDefined('device-state');
  const element=document.getElementById(id);if(element)element.state=value;
}
```

## 8. 将外部请求和组件身份结合

一个元素可能被移除后重新创建，同一 ID 的新元素不能被旧请求错误更新。请求服务可用 WeakMap 或任务序号记录当前元素的读取身份。请求完成后同时检查 isConnected 与身份；若元素已改绑其他设备，还要比较设备 ID。刷新按钮的授权仍由上层服务决定。

```html
<div>
  <device-state data-device-id="node-8" device-name="待刷新节点" state="idle"></device-state>
</div>
```

```javascript
const revisions=new WeakMap();
async function refreshDevice(id,element){
  const token={};revisions.set(element,token);
  try{
    const res=await fetch('/api/devices/'+encodeURIComponent(id));if(!res.ok)throw new Error();
    const data=await res.json();
    if(element.isConnected&&element.dataset.deviceId===id&&revisions.get(element)===token)element.state=data.state;
  }catch{if(element.isConnected&&revisions.get(element)===token&&element.dataset.deviceId===id)element.state='error';}
}
```

## 9. 在真实 DOM 中测试重复连接与属性更新

单元测试可以测试 normalizeState；生命周期、事件冒泡及自定义元素升级则应在支持 Custom Elements 的浏览器中验证。创建元素、设置属性、插入文档、移除后再插入，点击一次刷新按钮应仅分发一次事件。测试删除 state 后回到 idle，以及 readonly 属性移除后恢复操作。

```html
<div>
  <section><h3>组件验收</h3><device-state state="online" device-name="测试节点"></device-state><output data-events></output></section>
</div>
```

```javascript
const node=document.createElement('device-state');node.state='online';document.body.append(node);
node.remove();document.body.append(node);
console.assert(node.state==='online');node.removeAttribute('state');console.assert(node.state==='idle');node.remove();
```

## 10. 保持组件职责小而清晰

自定义元素适合跨项目共享稳定的展示与操作接口。大型业务页面中的网络缓存、登录授权和复杂路由仍应由应用负责。公开属性、property 和事件协议越明确，越容易在不同框架中复用。避免通过外部直接操作内部节点来改变状态，否则组件生命周期和类型契约都失去意义。

```html
<div>
  <section><h3>设备集合</h3><device-state data-device-id="a" state="online"></device-state><device-state data-device-id="b" state="offline"></device-state></section>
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

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<!-- publisher:github-format=3 -->
