# Vue KeepAlive 缓存后台标签页实战：页面激活、轮询暂停与缓存淘汰

多标签管理后台希望用户从订单页切到客户页，再返回时保留筛选和未提交内容。简单销毁组件会丢失局部状态；但将所有页面放入 KeepAlive 后，隐藏页面可能继续运行定时器、请求和事件监听。本文以 Vue 3 的动态组件和 KeepAlive 为基础设计缓存策略，关注实例身份、资源生命周期、账户退出及失效恢复。示例不依赖具体后台 UI 组件库。

## 缓存的是组件实例，不是所有业务数据

KeepAlive 包裹动态组件时，切换不一定立即卸载被缓存的实例，而是使其失活；重新显示时激活。被缓存组件中的 ref、表单和局部对象可以保留。缓存不会保证服务端数据新鲜，也不是跨刷新持久化。缓存的首要收益是交互状态恢复，而不是永久避免网络请求。

```html
<div>
  <nav aria-label="工作标签"><button type="button" data-orders>订单</button><button type="button" data-customers>客户</button></nav>
</div>
```

```vue
<template><KeepAlive><component :is="activeComponent" :key="activeKey"/></KeepAlive></template>
```

## 用稳定业务 key 区分同组件的多个实例

两个订单详情使用同一个组件类型，但分别展示不同 orderId。如果缓存 key 只有组件名称，它们可能被视为同一个实例。key 应包含账户、页面类型和业务身份。切换筛选参数是否创建新实例应由产品决定；通常同一列表筛选仍属于同一个标签，而不同详情属于不同实例。

```html
<div>
  <section><h2>订单详情标签</h2><button type="button" data-order-tab="A">订单 A</button><button type="button" data-order-tab="B">订单 B</button></section>
</div>
```

```typescript
type TabKind='orders'|'customers'|'order-detail';
interface Tab {kind:TabKind;recordId?:string;}
function tabKey(account:string,tab:Tab){return JSON.stringify([account,tab.kind,tab.recordId??null]);}
```

## 为缓存容量和包含范围建立策略

KeepAlive 的 include/exclude 匹配组件名称，而不是业务标签标题。组件名可以通过 defineOptions 显式声明。max 限制缓存实例数，超出时淘汰较久未使用的实例。用户可能还有未保存表单，因此不能将缓存视为持久保存承诺；必要时将草稿放进专门的存储并在关闭标签时确认。

```html
<div>
  <section><h3>工作区</h3><p>切换标签保留筛选；容量不足时旧页面可能重新加载。</p><output data-tab-count></output></section>
</div>
```

```vue
<script setup lang="ts">
import OrdersPage from './OrdersPage.vue';import CustomersPage from './CustomersPage.vue';import OrderDetail from './OrderDetail.vue';
const props=defineProps<{accountId:string;tab:Tab;capacity:number}>();
const components={orders:OrdersPage,customers:CustomersPage,'order-detail':OrderDetail};
const active=computed(()=>components[props.tab.kind]);
</script>
<template><KeepAlive :key="accountId" :max="capacity" :include="['OrdersPage','CustomersPage','OrderDetail']"><component :is="active" :key="tabKey(accountId,tab)" :record-id="tab.recordId"/></KeepAlive></template>
```

## onActivated 与 onDeactivated 管理可见期资源

激活钩子也会在初次挂载时触发；失活钩子也可能在卸载时触发。不要同时在 onMounted 和 onActivated 无条件启动同一个轮询。启动应幂等，停止也应允许重复调用。资源包括定时器、ResizeObserver、事件监听和在途请求；此例只管理轮询，不在失活时清空表单数据。

```html
<div>
  <section><h3>订单同步</h3><p role="status" data-sync-state>等待页面激活</p><output data-last-sync></output></section>
</div>
```

```typescript
import {onActivated,onDeactivated,onUnmounted} from 'vue';
function useVisiblePolling(load:(signal:AbortSignal)=>Promise<void>,interval:number,onError:(error:unknown)=>void){
 let active:AbortController|undefined;let timer:ReturnType<typeof setTimeout>|undefined;
 async function tick(owner:AbortController){
  try{await load(owner.signal);}catch(e){if(!owner.signal.aborted)onError(e);}
  finally{if(active===owner&&!owner.signal.aborted)timer=setTimeout(()=>void tick(owner),interval);}
 }
 function start(){if(active)return;active=new AbortController();void tick(active);}
 function stop(){if(timer!==undefined)clearTimeout(timer);timer=undefined;active?.abort();active=undefined;}
 onActivated(start);onDeactivated(stop);onUnmounted(stop);
 return {start,stop};
}
```

## 请求返回时检查激活期身份

即使 fetch 支持 abort，也不能保证已经完成的异步转换不会写入状态。页面失活时让当前 controller 失效；load 捕获当次 signal，在读取和解析后再次检查。对于纯读取请求，这足以阻止旧激活期响应覆盖新状态。保存表单属于写入，不能仅因标签隐藏就假定事务取消。

```html
<div>
  <section><ul data-orders></ul><p role="alert" data-read-error></p><button type="button" data-refresh>刷新</button></section>
</div>
```

```vue
<script setup lang="ts">
defineOptions({name:'OrdersPage'});
const rows=ref<{id:string;name:string}[]>([]),query=ref(''),error=ref('');
useVisiblePolling(async signal=>{
 const response=await fetch('/api/orders?'+new URLSearchParams({q:query.value}),{signal});if(!response.ok)throw new Error(`HTTP ${response.status}`);
 const next=await response.json();if(!Array.isArray(next)||!next.every(x=>typeof x?.id==='string'&&typeof x.name==='string'))throw new Error('列表无效');
 if(!signal.aborted){rows.value=next;error.value='';}
},10000,()=>{error.value='刷新失败';});
</script>
<template><label>搜索<input v-model="query"></label><ul><li v-for="row in rows" :key="row.id">{{row.name}}</li></ul><p role="alert">{{error}}</p></template>
```

实际项目中筛选变化应另行触发带查询身份的读取，以上轮询只演示激活边界，不能直接解决筛选竞态。

## 区分重新激活与强制刷新

返回缓存列表时可以先显示已有快照，再按照数据新鲜度策略刷新。策略应基于最后一次成功读取时间而不是实例创建时间。若实时性要求很高，激活立即读取；若请求昂贵且用户频繁切换，可在成功时间未过期时跳过一次刷新。任何手动刷新都应允许绕过 TTL。

```html
<div>
  <section><p>上次刷新：<output data-refresh-time></output></p><button type="button" data-force-refresh>强制刷新</button></section>
</div>
```

```typescript
function needsRefresh(lastSuccess:number|null,ttl:number,now=Date.now()){
 return lastSuccess===null||now<lastSuccess||now-lastSuccess>=ttl;
}
```

## 隐藏页面的事件监听也应停止

一个缓存页若注册 window keydown 快捷键，切换后可能与当前页的快捷键发生冲突。使用激活期 AbortController 管理多个原生监听器，失活时一起移除。还需避免拦截输入控件中的普通编辑快捷键。下面示例仅监听明确的应用操作，并由调用者选择快捷键映射。

```html
<div>
  <section><h3>当前标签快捷操作</h3><button type="button" data-search-focus>聚焦搜索</button></section>
</div>
```

```typescript
function useActiveShortcut(match:(event:KeyboardEvent)=>boolean,action:()=>void){
 let controller:AbortController|undefined;
 const stop=()=>{controller?.abort();controller=undefined;};
 onActivated(()=>{stop();controller=new AbortController();window.addEventListener('keydown',event=>{
  if(event.isComposing||event.defaultPrevented||event.repeat)return;
  if(event.target instanceof HTMLElement&&(event.target.isContentEditable||['INPUT','TEXTAREA','SELECT'].includes(event.target.tagName)))return;
  if(match(event)){event.preventDefault();action();}
 },{signal:controller.signal});});
 onDeactivated(stop);onUnmounted(stop);
}
```

## 主动退出账号需要销毁整个私有缓存范围

缓存组件可能保存旧账号订单与草稿，退出后只切换当前动态组件不够。使用账户或登录会话标识作为 KeepAlive 外层 key，身份变化时销毁整个缓存树。若仍有请求回调写入全局 store，必须在会话切换时独立检查会话代数。持久化草稿也应按身份隔离并按产品要求清理。

```html
<div>
  <section><p data-account>当前登录账户</p><button type="button" data-signout>退出并关闭工作标签</button></section>
</div>
```

```vue
<template><Workspace v-if="session" :key="session.generation" :account-id="session.accountId" :tab="currentTab" :capacity="cacheCapacity"/><LoginPanel v-else/></template>
```

## 测试激活次数与定时器是否泄漏

测试时挂载包含 KeepAlive 的宿主，先展示 A、切到 B、再返回 A。断言 A 的筛选输入保留，同时在 B 激活期间推进假定时器，确认 A 的轮询未执行。再切换超过 max 的多个页面，验证被淘汰实例调用卸载清理。仅检查组件是否隐藏不足以判断资源是否释放。

```html
<div>
  <section><h3>缓存验收</h3><ol><li>切换后筛选保留</li><li>失活时请求停止</li><li>返回后仅启动一个轮询</li></ol></section>
</div>
```

```typescript
import {vi,expect} from 'vitest';
const loadA=vi.fn(async (_signal:AbortSignal)=>{});
// 在宿主测试中注入 loadA，完成 A->B 切换并等待 nextTick 后：
async function assertInactive(){const before=loadA.mock.calls.length;await vi.advanceTimersByTimeAsync(60000);expect(loadA.mock.calls.length).toBe(before);}
```

## 为不可恢复的局部状态明确产品规则

KeepAlive 不适合存储永远不能丢失的编辑事务。关闭标签、缓存淘汰、刷新页面和退出账号都可能销毁实例。对于重要草稿，应独立保存并在再次打开时根据服务器版本恢复；若草稿含敏感信息，还需明确存储期限和访问范围。缓存设计的验收标准是只保留应该保留的 UI 状态，只有可见页面消耗可见期资源，身份变化时私有实例全部失效。

```html
<div>
  <section><h3>关闭编辑标签</h3><p>仍有未保存修改</p><button type="button" data-save>保存草稿</button><button type="button" data-discard>放弃修改</button></section>
</div>
```

```typescript
type CloseDecision='close'|'confirm'|'blocked';
function closeDecision(dirty:boolean,saving:boolean):CloseDecision{return saving?'blocked':dirty?'confirm':'close';}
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

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<!-- publisher:github-format=3 -->
