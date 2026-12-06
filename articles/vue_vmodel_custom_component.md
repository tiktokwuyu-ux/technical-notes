# Vue 3 自定义 v-model 输入组件实战：金额编辑、修饰符与父子状态契约

管理系统中的金额输入不能简单把每次按键转换成数字。用户输入小数点、删除内容或粘贴非法字符时，文本处于编辑中间态；如果组件立即把它格式化成固定金额，光标会跳动，父组件也可能收到错误的零值。本文用 Vue 3.4+ 的 modelValue/update:modelValue 协议和 defineModel 设计金额字段，区分原始输入、校验结果、失焦规范化与外部重置。

## 明确 v-model 本质是 prop 与事件

父组件对自定义组件使用 v-model，通常等价于传入 modelValue 和监听 update:modelValue。子组件不应直接修改 props，也不应该另建一个长期不同步的副本。首先定义组件对外值究竟是输入文本还是已解析金额。这里选择文本作为编辑协议，父组件负责从文本派生整数分，这允许空值与暂时不合法的输入存在。

```html
<div>
  <form><label>金额（元）<input name="amount" inputmode="decimal"></label><output data-cents></output></form>
</div>
```

```vue
<script setup lang="ts">
const props=defineProps<{modelValue:string}>();const emit=defineEmits<{'update:modelValue':[value:string]}>();
</script>
<template><input :value="props.modelValue" inputmode="decimal" @input="emit('update:modelValue',($event.target as HTMLInputElement).value)"></template>
```

## 将输入解析和显示格式化分成纯函数

Number('') 返回 0，浮点乘以100也可能引入误差。对于固定两位小数的非负人民币金额，可以先通过正则限制格式，再用 BigInt 解析整数分。这里只接受 ASCII 数字和小数点，不自动推断逗号是分隔符还是小数点。真实国际化输入需要定义地区格式并单独处理。

```html
<div>
  <section><label>金额<input name="rawAmount" value="12.30"></label><p role="alert" data-parse-error></p></section>
</div>
```

```typescript
type Parsed={kind:'empty'}|{kind:'invalid';reason:string}|{kind:'valid';cents:bigint};
export function parseAmount(raw:string,max:bigint):Parsed{
 if(raw==='')return {kind:'empty'};const match=/^(\d+)(?:\.(\d{0,2}))?$/.exec(raw);
 if(!match||raw.length>64)return {kind:'invalid',reason:'请输入最多两位小数的非负金额'};
 const cents=BigInt(match[1])*100n+BigInt((match[2]??'').padEnd(2,'0'));
 return cents>max?{kind:'invalid',reason:'金额超过允许范围'}:{kind:'valid',cents};
}
export function formatAmount(cents:bigint){return `${cents/100n}.${String(cents%100n).padStart(2,'0')}`;}
```

## 使用 defineModel 时避免默认值不同步

Vue 3.4 的 defineModel 可以简化 prop 与事件声明。若子组件声明默认值，而父组件绑定的 ref 初始为 undefined，父子可能在初次渲染时不同步。这里使用 required:true 并要求父组件初始化空字符串。defineModel 返回可读写 ref，但仍不改变父组件拥有最终状态的事实。

```html
<div>
  <section><h3>新增费用</h3><label>费用金额<input name="fee" value=""></label></section>
</div>
```

```vue
<script setup lang="ts">
const model=defineModel<string>({required:true});
</script>
<template><input v-model="model" inputmode="decimal" autocomplete="off"></template>
```

## 修饰符必须有明确且有限的语义

自定义 v-model 可以获得修饰符对象。如果父组件写 v-model.trimOnBlur，可以约定仅在失焦时清除首尾空白，而不是每次输入都改写文本。不要假设自定义组件自动具有原生 input 的所有修饰符行为。对金额而言 .number 与文本协议冲突，应在组件文档中明确不使用。

```html
<div>
  <section><label>输入金额<input data-normalizable></label><p>离开输入框时进行规范化。</p></section>
</div>
```

```vue
<script setup lang="ts">
const [model,modifiers]=defineModel<string,'trimOnBlur'>({required:true});
function blur(){if(modifiers.trimOnBlur)model.value=model.value.trim();}
</script>
<template><input v-model="model" inputmode="decimal" @blur="blur"></template>
```

## 完整输入组件处理错误与失焦事件

下面实现一个可复用 AmountField。父组件提供唯一 fieldId 以建立 label 和错误描述关联，并提供金额上限。编辑期间保留原始值，不对每个按键自动格式化；失焦后若有效则转为两位小数。若业务需要允许空值，required 由外部决定。校验提示通过 computed 派生，不发出重复的校验事件。

```html
<div>
  <section><label for="fee-input">服务费</label><input id="fee-input" inputmode="decimal" aria-describedby="fee-error"><p id="fee-error" role="alert"></p></section>
</div>
```

```vue
<script setup lang="ts">
import {computed,ref} from 'vue';import {parseAmount,formatAmount} from './amount';
const props=defineProps<{fieldId:string;label:string;maxCents:bigint;required?:boolean;disabled?:boolean}>();
const [model,modifiers]=defineModel<string,'trimOnBlur'>({required:true});const touched=ref(false);
const result=computed(()=>parseAmount(model.value,props.maxCents));
const error=computed(()=>!touched.value?'':result.value.kind==='invalid'?result.value.reason:result.value.kind==='empty'&&props.required?'金额不能为空':'');
function onBlur(){touched.value=true;const value=modifiers.trimOnBlur?model.value.trim():model.value;const next=parseAmount(value,props.maxCents);model.value=next.kind==='valid'?formatAmount(next.cents):value;}
</script>
<template><div><label :for="fieldId">{{label}}</label><input :id="fieldId" v-model="model" inputmode="decimal" :disabled="disabled" :required="required" :aria-invalid="Boolean(error)" :aria-describedby="error?`${fieldId}-error`:undefined" @blur="onBlur"><p v-if="error" :id="`${fieldId}-error`" role="alert">{{error}}</p></div></template>
```

## 父组件控制提交与正式业务校验

子组件展示输入错误，但不拥有保存权限。父组件根据解析结果决定是否提交，并将整数分转成字符串以便 JSON 序列化，因为 JSON.stringify 默认不支持 BigInt。服务端必须按同一金额约定重新校验。下例允许零金额但不允许空金额；如果折扣业务要求大于零，规则应在领域层调整。

```html
<div>
  <form><h2>费用确认</h2><output data-payable></output><button>保存费用</button><p role="status" data-save></p></form>
</div>
```

```vue
<script setup lang="ts">
import {ref,computed} from 'vue';import AmountField from './AmountField.vue';import {parseAmount} from './amount';
const raw=ref('');const props=defineProps<{maxCents:bigint}>();const parsed=computed(()=>parseAmount(raw.value,props.maxCents));const pending=ref(false);const status=ref('');
async function submit(){const value=parsed.value;if(value.kind!=='valid'||pending.value)return;pending.value=true;try{const response=await fetch('/api/fees',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({amountCents:String(value.cents)})});if(!response.ok)throw new Error();status.value='已保存';}catch{status.value='保存结果未确认';}finally{pending.value=false;}}
</script>
<template><form @submit.prevent="submit"><AmountField v-model.trimOnBlur="raw" field-id="service-fee" label="服务费" :max-cents="maxCents" :disabled="pending" required/><button :disabled="pending||parsed.kind!=='valid'">保存</button><p role="status">{{status}}</p></form></template>
```

## 外部重置与 touched 的生命周期

父组件清空 model 会自动更新输入值，但子组件内部 touched 可能仍为 true。若重置意图还包括清除校验交互历史，应暴露明确 reset 方法，或在切换新记录时改变组件 key 重新创建实例。不建议 watch model 并在每次改变后自动清除 touched，因为用户修正错误时会失去反馈。

```html
<div>
  <section><button type="button" data-reset>重置表单</button><p data-reset-hint>清除输入和校验历史</p></section>
</div>
```

```vue
<script setup lang="ts">
const raw=ref('');const fieldVersion=ref(0);
function reset(){raw.value='';fieldVersion.value++;}
</script>
<template><AmountField :key="fieldVersion" v-model="raw" field-id="amount" label="金额" :max-cents="100000n"/><button type="button" @click="reset">重置</button></template>
```

## 多个 v-model 应对应不同业务值

若金额字段同时编辑货币单位，可以使用命名 v-model:currency。但货币变化不等同于数值转换；不同币种的小数位也可能不同。本文固定两位小数人民币，以下仅展示命名模型协议，不直接用于金额组件。若确实支持多币种，金额与币种应在同一业务事务中确认，避免无意把旧金额当成新币种。

```html
<div>
  <section><label>单位<select name="unit"><option value="piece">件</option><option value="box">箱</option></select></label><label>数量<input name="quantity"></label></section>
</div>
```

```vue
<script setup lang="ts">
const quantity=defineModel<string>('quantity',{required:true});const unit=defineModel<'piece'|'box'>('unit',{required:true});
</script>
<template><label>数量<input v-model="quantity"></label><label>单位<select v-model="unit"><option value="piece">件</option><option value="box">箱</option></select></label></template>
```

## 通过组件测试检查事件契约

单独测试 parseAmount 可以确保空值、非法字符、上限及小数位处理。组件测试还要检查 input 事件是否发出原始文本、blur 后是否规范化，以及父组件 setProps 后输入同步。下面采用 Vue Test Utils 和 Vitest，对组件事件序列做断言；测试环境需要支持 BigInt，并与组件编译版本一致。

```html
<div>
  <section><h3>输入组件验收</h3><ol><li>保留编辑中的小数点</li><li>失焦格式化</li><li>外部重置同步</li></ol></section>
</div>
```

```typescript
import {mount} from '@vue/test-utils';import {expect,it} from 'vitest';import AmountField from './AmountField.vue';
it('emits raw input and formats on blur',async()=>{
 const w=mount(AmountField,{props:{modelValue:'',fieldId:'fee',label:'金额',maxCents:10000n}});
 await w.get('input').setValue('12.');expect(w.emitted('update:modelValue')?.at(-1)).toEqual(['12.']);
 await w.setProps({modelValue:'12.'});await w.get('input').trigger('blur');expect(w.emitted('update:modelValue')?.at(-1)).toEqual(['12.00']);
});
```

## 输入组件的目标是稳定协议而非无限封装

不要把请求、汇率、税费和支付权限都塞进基础输入组件。组件负责文本交互、无障碍关联及明确的事件；领域函数负责解析与金额规则；父页面负责事务和外部状态。检查不同表单复用时是否无需修改 AmountField 内部业务分支，便可以判断组件边界是否足够稳定。

```html
<div>
  <dl><dt>输入模型</dt><dd>原始字符串</dd><dt>领域金额</dt><dd>整数分</dd><dt>正式保存</dt><dd>父组件负责</dd></dl>
</div>
```

```typescript
const max=10000n;console.assert(parseAmount('',max).kind==='empty');
console.assert(parseAmount('1.234',max).kind==='invalid');
const p=parseAmount('0.10',max);console.assert(p.kind==='valid'&&p.cents===10n);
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

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<!-- publisher:github-format=3 -->
