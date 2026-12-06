# Vue 3 reactive 解构后页面为什么不更新：toRef、对象替换与组件 Props

Vue 表单组合函数返回 reactive 对象时，调用方常写 const {name, address}=state。初始渲染正常，但后续修改 name 可能不再触发更新；嵌套对象则出现更难发现的部分响应问题。本文通过客户资料编辑器分析代理读取、解构、toRefs、可替换对象和 Vue 3.5 的 Props 解构差异。示例均围绕状态引用和生命周期，不讨论样式。

## 从最小案例区分代理和原始值

reactive 返回 Proxy，通过读取属性建立依赖。JavaScript 普通解构会立即读取属性值，再将结果赋给局部变量。对于字符串等原始类型，局部变量只是当前值，不会在对象属性变化后自动重新读取。问题不是 reactive 失效，而是模板或 computed 没有再访问响应式代理属性。

```html
<div>
  <section><label>客户名称<input name="name"></label><output data-name></output></section>
</div>
```

```typescript
import {reactive,computed} from 'vue';
const state=reactive({name:'Alice',address:{city:'Singapore'}});
const {name}=state;
const stale=computed(()=>name);const fresh=computed(()=>state.name);
state.name='Bob';console.assert(stale.value==='Alice'&&fresh.value==='Bob');
```

## 嵌套对象解构仍可能响应但不能跟随替换

如果属性本身是响应式对象，解构得到的 address 可能仍然是代理，修改 address.city 可以触发依赖。但当 state.address 整体替换时，旧变量继续引用旧对象。接口回填、切换记录等操作常使用整体替换，因此在最初几次编辑中未发现异常，不代表写法正确。

```html
<div>
  <section><label>城市<input name="city"></label><button type="button" data-reload>重新读取资料</button></section>
</div>
```

```typescript
const {address}=state;
const observed=computed(()=>address.city);
state.address.city='Tokyo';console.assert(observed.value==='Tokyo');
state.address={city:'Seoul'};console.assert(observed.value==='Tokyo');
const currentCity=computed(()=>state.address.city);
console.assert(currentCity.value==='Seoul');
```

## 用 toRef 保留对象属性的访问关系

toRef(state,'name') 创建与原对象属性关联的 ref。修改 ref.value 等价于修改相应属性，外部改变属性也会反映到 ref。它不是一次性复制。在组合函数对外暴露单个字段、将属性传入只接受 ref 的辅助函数时很有用。但它绑定的是传入的原代理对象；若整个 state 变量被重新指向另一个代理，它仍不自动跟随变量赋值。

```html
<div>
  <section><label>姓名<input name="customerName"></label><button type="button" data-reset-name>恢复姓名</button></section>
</div>
```

```typescript
import {toRef} from 'vue';
const nameRef=toRef(state,'name');
nameRef.value='Chen';console.assert(state.name==='Chen');
state.name='Lin';console.assert(nameRef.value==='Lin');
```

## toRefs 适合组合函数返回固定字段

toRefs 将对象当前可枚举属性转换成一组 ref，方便调用方解构。它不会预先为尚不存在的可选属性创建 ref。可选字段应初始化，或通过 toRef 指定键。下面的组合函数保持一个稳定 reactive 根对象，加载新资料时逐项更新，不替换根引用。地址作为一个属性整体替换，使用 address.value.city 的读取可以跟随最新对象。

```html
<div>
  <form><label>姓名<input name="name"></label><label>城市<input name="city"></label><label>电话<input name="phone"></label><button>保存</button></form>
</div>
```

```typescript
import {reactive,toRefs} from 'vue';
interface Customer {name:string;address:{city:string};phone:string;}
export function useCustomerEditor(initial:Customer){
 const draft=reactive<Customer>({name:initial.name,address:{...initial.address},phone:initial.phone});
 function load(next:Customer){draft.name=next.name;draft.address={...next.address};draft.phone=next.phone;}
 function snapshot():Customer{return {name:draft.name,address:{...draft.address},phone:draft.phone};}
 return {...toRefs(draft),load,snapshot};
}
```

## 整体替换的实体使用 ref 包装根对象

当业务习惯直接将完整接口响应替换为当前实体时，ref 往往比 reactive 根对象重新赋值更自然。computed 读取 customer.value.name 会追踪根和属性；若仅创建 toRef(customer.value,'name')，它仍绑定当时的旧实体。需要双向字段代理时，用可写 computed 每次访问当前 customer.value。

```html
<div>
  <section><label>当前客户<input name="currentName"></label><button type="button" data-next-customer>切换客户</button></section>
</div>
```

```typescript
import {ref,computed} from 'vue';
const customer=ref<Customer>({name:'A',address:{city:'Tokyo'},phone:''});
const currentName=computed({get:()=>customer.value.name,set:(name:string)=>{customer.value={...customer.value,name};}});
function selectCustomer(next:Customer){customer.value={...next,address:{...next.address}};}
```

## Vue 3.5 的 Props 解构是编译器行为

在 Vue 3.5 及以上，script setup 内直接从 defineProps 解构的属性具有编译器提供的响应式转换。在 Vue 3.4 默认行为不同，而且这种转换不适用于任意 reactive 对象的解构。即使是 3.5，将解构值直接作为普通参数传入另一个函数时也可能只是传值；需要持续读取的 API 应传 getter 或 ref。

```html
<div>
  <section><p>客户编号：<output data-id></output></p><button type="button" data-change>切换资料</button></section>
</div>
```

```vue
<script setup lang="ts">
const props=defineProps<{customerId:string}>();
const id=toRef(()=>props.customerId);
watch(id,value=>{console.log('当前客户',value);});
</script>
<template><p>客户编号：{{id}}</p></template>
```

这里使用 Vue 3.3+ 的 getter 形式 toRef，不依赖 3.5 解构转换；返回 ref 为只读读取路径。

## 将字段 ref 传给校验组合函数

校验器需要持续读取字段而不是保存初始化值。接受 Readonly<Ref<string>> 或 getter，可明确调用者提供的是一个可观察来源。Vue 的 toValue 支持普通值、ref 和 getter，在 computed 或 watch 中调用时才建立相应依赖。规则函数保持纯计算，不在校验 getter 中修改输入。

```html
<div>
  <section><label>联系电话<input name="phone"></label><p role="alert" data-phone-error></p></section>
</div>
```

```typescript
import {computed,toValue,type MaybeRefOrGetter} from 'vue';
function useRequired(source:MaybeRefOrGetter<string>){
 return computed(()=>toValue(source).trim()===''?'该字段不能为空':null);
}
const editor=useCustomerEditor({name:'A',address:{city:''},phone:''});
const nameError=useRequired(editor.name);
```

## 使用 watch 时传入合法的响应式来源

watch(state.name, callback) 在调用时读取字符串，不能观察后续属性变化。应使用 watch(()=>state.name, callback) 或 watch(nameRef, callback)。对于切换客户后重新读取数据的场景，需要在 watcher 失效时取消旧请求；下面只示范检测字段变化，不把打印日志当成完整保存机制。

```html
<div>
  <section><label>监测字段<input name="watchedName"></label><output data-change-count></output></section>
</div>
```

```typescript
import {watch,ref} from 'vue';
const changeCount=ref(0);
const stop=watch(()=>state.name,()=>{changeCount.value++;});
// 生命周期结束时 stop()，组件同步 setup 内创建的 watcher 会随组件停止。
```

## 测试整体替换与组合函数解构

许多响应式测试只覆盖原地修改，遗漏 API 整体回填。使用组合函数返回的字段 ref 进行断言，既验证调用方修改会进入快照，也验证 load 后旧字段 ref 仍能读取新值。对于嵌套地址，要测试地址整个替换而非仅改变 city。计算依赖同步失效，断言 computed.value 不需要等待 DOM 更新。

```html
<div>
  <section><h3>回填测试</h3><ol><li>修改姓名</li><li>加载新客户</li><li>旧字段引用读取新地址</li></ol></section>
</div>
```

```typescript
const model=useCustomerEditor({name:'A',address:{city:'Tokyo'},phone:''});
const {name:field,address:location}=model;
field.value='B';console.assert(model.snapshot().name==='B');
model.load({name:'C',address:{city:'Seoul'},phone:'123'});
console.assert(field.value==='C'&&location.value.city==='Seoul');
```

## 选择状态形状时先确定谁有权替换

局部表单适合稳定 reactive 根和字段级 toRef；整实体加载适合 ref 根和动态计算字段；只读 Props 使用 getter，不应由子组件直接写。组合函数返回的 API 也要表达哪些值可写、哪些只能读取。调试时可以临时检查 isRef、isReactive，但更重要的是找到依赖在哪里建立、对象在哪里被替换。理解引用所有权后，不需要为每个失效字段增加一个手工同步 watch。

```html
<div>
  <section><h3>编辑器接口</h3><p>编辑字段可写；记录切换由加载函数负责。</p><button type="button" data-reload-all>加载记录</button></section>
</div>
```

```typescript
import {isRef,isReactive} from 'vue';
function inspect(value:unknown){return {ref:isRef(value),reactive:isReactive(value)};}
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

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<!-- publisher:github-format=3 -->
