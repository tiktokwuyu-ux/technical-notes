# Vue 3 computed 与 watch 的工程边界：报价编辑器如何避免循环更新

报价编辑器中，数量、单价、折扣会同时影响合计，用户还可能需要将草稿自动保存到服务器。常见错误是用多个 watch 互相同步总价、折扣和表单状态，导致连续编辑时出现中间值或请求覆盖。本文以 Vue 3.4+ Composition API 实现一个报价模型，区分纯派生、输入规范化与真正的外部副作用。金额示例用整数分和基点，舍入规则采用非负金额四舍五入，实际业务需确认税费规则。

## 先列出独立事实与派生结果

独立输入只有数量、单价、折扣和货币范围；小计、优惠和应付属于派生结果。若把应付保存成独立 ref，每个输入的修改都必须记得同步它。computed 允许只定义一次公式并在模板中读取。不要在计算函数里调用 HTTP 或修改传入对象，这会让读取行为隐含写入。

```html
<div>
  <form><label>数量<input name="quantity" inputmode="numeric"></label><label>单价（分）<input name="unitPrice" inputmode="numeric"></label><output data-total></output></form>
</div>
```

```typescript
interface QuoteLine {id:string;quantity:string;unitCents:string;discountBps:string;}
interface Calculated {subtotal:number;discount:number;payable:number;}
function unsigned(raw:string,max:number):number|null{
 if(!/^\d+$/.test(raw))return null;const n=Number(raw);return Number.isSafeInteger(n)&&n<=max?n:null;
}
```

## 将金额计算实现为可独立测试的纯函数

输入框可能处于空字符串、前导零或者超出业务上限的状态。不要使用 Number('') 自动得到零后继续提交。校验通过后将值转为整数，计算优惠时避免超过安全整数；以下限制通过业务配置传入，不能直接接受任意巨额乘积。舍入在一个地方完成，后端应采用同一约定。

```html
<div>
  <section><label>折扣（基点）<input name="discount"></label><dl><dt>小计</dt><dd data-subtotal></dd><dt>优惠</dt><dd data-discount></dd></dl></section>
</div>
```

```typescript
function calculate(line:QuoteLine,limits:{quantity:number;unitCents:number}):Calculated|null{
 const q=unsigned(line.quantity,limits.quantity),p=unsigned(line.unitCents,limits.unitCents),d=unsigned(line.discountBps,10000);
 if(q===null||q===0||p===null||d===null)return null;
 const subtotal=q*p;if(!Number.isSafeInteger(subtotal))return null;
 const exact=BigInt(subtotal)*BigInt(d);const discount=Number((exact+5000n)/10000n);
 return {subtotal,discount,payable:subtotal-discount};
}
```

## computed 负责列表级和汇总级依赖

报价可能包含多行。逐行计算后再求和，任何一行非法都不应该被无声地当作零。computed 会跟踪读取的 line 字段，在相应依赖变化后按需重新计算。Vue 的计算缓存不是跨请求缓存；它只在当前响应式生命周期内有效。

```html
<div>
  <section><h2>报价明细</h2><ol data-lines></ol><output data-validity></output><output data-payable></output></section>
</div>
```

```typescript
import {ref,computed} from 'vue';
export function useQuote(initial:QuoteLine[],limits:{quantity:number;unitCents:number}){
 const lines=ref(initial.map(line=>({...line})));
 const results=computed(()=>lines.value.map(line=>({id:line.id,result:calculate(line,limits)})));
 const total=computed(()=>{
  let sum=0;for(const item of results.value){if(!item.result)return null;sum+=item.result.payable;if(!Number.isSafeInteger(sum))return null;}return sum;
 });
 function update(id:string,patch:Partial<Omit<QuoteLine,'id'>>){lines.value=lines.value.map(line=>line.id===id?{...line,...patch}:line);}
 return {lines,results,total,update};
}
```

## 模板输入保持文本状态直到校验完成

对金额输入使用 v-model.number 仍不能保证输入永远是 number，空值等状态需要明确处理。这里模板使用原始字符串，用户可以删除旧值再输入新值，结果区在非法期间显示提示。列表 key 采用行 id，避免删除前一行后输入框状态串到另一行。限制最大数量与单价在模型中统一执行。

```html
<div>
  <section><label>商品数量<input data-quantity></label><p role="alert" data-line-error></p><output data-row-total></output></section>
</div>
```

```vue
<script setup lang="ts">
const props=defineProps<{initial:QuoteLine[];limits:{quantity:number;unitCents:number}}>();
const {lines,results,total,update}=useQuote(props.initial,props.limits);
</script>
<template><section><div v-for="line in lines" :key="line.id"><label>数量<input :value="line.quantity" @input="update(line.id,{quantity:($event.target as HTMLInputElement).value})"></label><label>单价（分）<input :value="line.unitCents" @input="update(line.id,{unitCents:($event.target as HTMLInputElement).value})"></label></div><p v-if="total===null">存在无效报价行</p><output v-else>{{total}} 分</output></section></template>
```

## watch 观察的是副作用触发条件

自动保存需要观察报价输入变化，但没有必要单独 watch 每个合计字段。使用 computed 创建序列化草稿，只有有效报价才产生待保存内容。这里快照包含编辑输入和 schema 版本，金额由服务器按业务规则重算。对对象直接 deep watch 容易触发无关变更且旧值和新值可能引用同一对象。

```html
<div>
  <section><h3>草稿保存</h3><p role="status" data-save-state>尚未修改</p></section>
</div>
```

```typescript
import {computed} from 'vue';
function makeDraft(model:ReturnType<typeof useQuote>){
 return computed(()=>model.total.value===null?null:JSON.stringify({version:1,lines:model.lines.value.map(x=>({...x}))}));
}
```

## 通过 cleanup 停止过期保存任务

watch 回调的第三个参数 onCleanup 可注册失效清理，在下一次回调或停止 watcher 时调用。先取消等待计时器，再尝试取消请求；清理标志用于忽略过期响应。不能仅靠 abort 防止服务器写入旧草稿，服务端需要版本或请求顺序约束。下面的 save 接口约定按编辑会话和递增序号拒绝旧写入。

```html
<div>
  <section><p role="status" data-autosave>等待保存</p><button type="button" data-save-now>手动保存</button></section>
</div>
```

```typescript
import {watch,ref,type ComputedRef} from 'vue';
type DraftSave=(payload:string,sequence:number,signal:AbortSignal)=>Promise<void>;
function watchDraft(draft:ComputedRef<string|null>,save:DraftSave,delay:number){
 const status=ref('未修改');let seq=0;
 const stop=watch(draft,(payload,_,onCleanup)=>{
  const current=++seq;const controller=new AbortController();
  if(payload===null){status.value='草稿存在无效输入';return;}
  status.value='等待保存';
  const timer=setTimeout(async()=>{
   status.value='保存中';try{await save(payload,current,controller.signal);if(current===seq&&!controller.signal.aborted)status.value='已保存';}
   catch{if(current===seq&&!controller.signal.aborted)status.value='保存结果未确认';}
  },delay);
  onCleanup(()=>{clearTimeout(timer);controller.abort();});
 },{flush:'sync'});
 return {status,stop};
}
```

## flush 的选择与 DOM 读取时机

默认 watcher 在组件自身 DOM 更新之前运行，flush:'post' 适合需要读取已更新 DOM 的副作用。上面的保存使用同步触发仅为了立即使旧任务失效，它会随每次响应式变化触发，因而应观察单个聚合快照而不是对大量数组变更逐项监听。如果编辑操作可能在一个同步批次里多次赋值，可使用默认调度并通过编辑事件维护失效代数。

```html
<div>
  <section><p role="alert" data-summary-error tabindex="-1">请修正报价输入</p><button type="button" data-validate>检查</button></section>
</div>
```

```typescript
import {nextTick,type Ref} from 'vue';
async function focusErrors(total:Ref<number|null>,errorElement:Ref<HTMLElement|null>){
 if(total.value!==null)return;await nextTick();errorElement.value?.focus();
}
```

## 只有具备明确逆变换时使用可写 computed

可写 computed 适用于一个可推导值与其源字段之间有明确双向映射的场景。报价总价如果包含多个数量和折扣，用户输入新总价时无法唯一确定如何分配，因此不应直接实现 total 的 setter。下面用单价文本的单位转换举例，避免在 getter/setter 之间隐含复杂业务规则。

```html
<div>
  <section><label>单价（元）<input name="yuan" inputmode="decimal"></label><output data-cents></output></section>
</div>
```

```typescript
import {computed,type Ref} from 'vue';
function yuanView(cents:Ref<string>){
 return computed({get:()=>/^\d+$/.test(cents.value)?(Number(cents.value)/100).toFixed(2):'',set:(raw:string)=>{
  const match=/^(\d+)(?:\.(\d{1,2}))?$/.exec(raw);if(!match){cents.value='';return;}
  const value=BigInt(match[1])*100n+BigInt((match[2]??'').padEnd(2,'0'));
  cents.value=value<=BigInt(Number.MAX_SAFE_INTEGER)?String(value):'';
 }});
}
```

此转换适合提交或失焦后的规范化输入，不适合每次按键强制格式化，否则会破坏编辑中间态和光标位置。

## 测试金额规则与失效保护

首先对 calculate 单独进行边界测试：零数量、非法字符、半分折扣和溢出。再用 Vue 测试环境控制延迟与 mock 保存 Promise，确保旧请求晚完成不覆盖新状态。自动保存的测试只证明客户端状态保护；服务端还需验证编辑会话序号和版本冲突。

```html
<div>
  <section><h3>报价验收</h3><ol><li>空输入不变成零</li><li>折扣按指定规则舍入</li><li>过期保存结果不覆盖</li></ol></section>
</div>
```

```typescript
const limits={quantity:100,unitCents:100000};
const line={id:'a',quantity:'1',unitCents:'1',discountBps:'5000'};
console.assert(calculate(line,limits)?.payable===0);
console.assert(calculate({...line,quantity:''},limits)===null);
console.assert(calculate({...line,discountBps:'10001'},limits)===null);
```

## 将离开页面与最终提交区别处理

watch 创建于组件同步 setup 时通常随组件卸载停止，但服务端可能已经收到请求。用户点击正式提交应使用独立事务与校验，不以自动草稿保存成功代表正式报价已生效。正式请求捕获当前完整快照，提交期间控制重复操作，服务端确认后再导航。计算属性负责事实推导，watch 负责副作用，事务负责最终业务确认，三个层次不应互相代替。

```html
<div>
  <section><button type="button" data-submit-quote>提交正式报价</button><p role="status" data-submit-status></p></section>
</div>
```

```typescript
function snapshotForSubmit(model:ReturnType<typeof useQuote>){
 if(model.total.value===null)throw new Error('报价存在非法输入');
 return {lines:model.lines.value.map(line=>({...line}))};
}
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

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<!-- publisher:github-format=3 -->
