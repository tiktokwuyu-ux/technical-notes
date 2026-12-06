# Nuxt useState 服务端状态污染与水合不一致：购物车摘要的完整排查

Nuxt 应用在服务端处理不同用户的请求时，如果将可变对象放在模块顶层，两个请求就可能访问同一对象；若客户端首次渲染又从浏览器读取不同的初始值，还会出现 hydration mismatch。本文采用 Nuxt 3/4 通用的 useState、useAsyncData 与插件约定，构建用户购物车摘要。目标不是用一个全局变量解决所有状态，而是定义请求隔离、序列化、初始化和账户切换规则。

## 模块顶层的 ref 为什么有风险

模块在长生命周期 Node 进程内通常不会随每次请求重新执行。顶层创建的 ref 可能被不同的 SSR 请求复用，不能保存用户购物车、权限或会话状态。模块顶层可以存放纯函数、常量和类型；真正的响应式状态应在 Nuxt 运行上下文中创建。测试时应同时访问两个不同账户而非只刷新一个浏览器。

```html
<div>
  <section><h2>购物车</h2><output data-count>0</output><a href="/cart">查看明细</a></section>
</div>
```

```typescript
// 不要在模块顶层使用 const cart = ref({...}) 保存请求私有状态。
export interface CartSummary {owner:string|null;count:number;totalCents:number;revision:number;}
export const emptyCart=():CartSummary=>({owner:null,count:0,totalCents:0,revision:0});
```

## 使用显式 key 建立共享状态

useState 的同一 key 在当前 Nuxt 应用上下文内共享。服务端生成的状态会通过 Nuxt payload 传递给客户端水合，而不是每个组件重新初始化。key 应有功能命名空间，避免不同 composable 意外使用同一个名称。这里购物车摘要不是身份凭证，只是可展示的状态；敏感令牌不能写入可传给浏览器的 payload。

```html
<div>
  <header><a href="/cart">购物车 <output data-cart-count></output></a></header>
</div>
```

```typescript
// composables/useCartSummary.ts
export function useCartSummary(){
 return useState<CartSummary>('commerce:cart-summary:v1',emptyCart);
}
```

## 状态应保持可安全序列化的形状

Nuxt 对 payload 有特定序列化能力，但不应把数据库连接、DOM 节点、函数或依赖原型行为的类实例存进去。购物车摘要只需字符串、整数和空值。API 输入在写入前验证，金额必须是安全整数，计数不能为负值。账户身份由可信服务端获取，不应由 localStorage 里的任意字符串决定。

```html
<div>
  <dl><dt>商品件数</dt><dd data-quantity></dd><dt>商品金额</dt><dd data-total></dd></dl>
</div>
```

```typescript
export function parseSummary(value:unknown):CartSummary{
 if(typeof value!=='object'||value===null)throw new Error('摘要无效');
 const p=value as Record<string,unknown>;
 const int=(v:unknown):v is number=>typeof v==='number'&&Number.isSafeInteger(v)&&v>=0;
 if(!(p.owner===null||typeof p.owner==='string')||!int(p.count)||!int(p.totalCents)||!int(p.revision))throw new Error('摘要字段无效');
 return {owner:p.owner,count:p.count,totalCents:p.totalCents,revision:p.revision};
}
```

## 在 SSR 阶段读取用户摘要

useAsyncData 的 handler 返回可传输的数据，避免返回 undefined 造成客户端可能重复请求。对同源服务端接口，可使用 useRequestFetch 转发当前请求的必要上下文；不要手动将所有请求头转给任意远端。以下页面将读取和状态提交分开，handler 本身不修改共享状态。服务端 API 必须基于会话授权查询。

```html
<div>
  <section><p role="status" data-load-state>正在读取购物车</p><p role="alert" data-load-error></p></section>
</div>
```

```vue
<script setup lang="ts">
const requestFetch=useRequestFetch();
const summary=useCartSummary();
const {data,error,status}=await useAsyncData('cart:initial',async()=>parseSummary(await requestFetch('/api/cart/summary')));
if(data.value)summary.value=data.value;
</script>
<template><section><p v-if="status==='pending'">读取中</p><p v-else-if="error">读取失败</p><p v-else>购物车 {{summary.count}} 件</p></section></template>
```

## 避免 useAsyncData key 在身份改变后混用

同一 key 对应的异步数据可在组件间共享。退出账户、切换租户时，应显式清理旧查询和购物车摘要，并针对当前身份重新获取。仅清空 useState 不足以防止仍在途的旧请求完成后写回。下面以账户级 composable 中的请求代数为保护，refresh 由界面事件调用；服务端初始加载仍使用上一节的 SSR 路径。

```html
<div>
  <section><p data-owner>当前账户</p><button type="button" data-refresh-cart>刷新购物车</button><button type="button" data-logout>退出</button></section>
</div>
```

```typescript
export function useCartRefresh(){
 const summary=useCartSummary();const generation=useState('commerce:cart-generation',()=>0);
 async function refresh(expectedOwner:string|null){
  const token=++generation.value;const next=parseSummary(await $fetch('/api/cart/summary'));
  if(token===generation.value&&next.owner===expectedOwner)summary.value=next;
 }
 function reset(){++generation.value;summary.value=emptyCart();clearNuxtData('cart:initial');}
 return {refresh,reset};
}
```

## 首次水合不能依赖浏览器独有数据

在组件 setup 中通过 import.meta.client 判断并读取 localStorage，虽然避免服务器访问 window，却仍可能使服务器和客户端首帧不同。浏览器偏好应在 onMounted 后加载，或者改用服务端可读取的 Cookie。这里将显示模式作为独立偏好，不改变服务端已授权的购物车件数。缓存读取失败时保持默认值即可。

```html
<div>
  <section><label><input type="checkbox" name="compact">简洁摘要</label><output data-mode>完整</output></section>
</div>
```

```vue
<script setup lang="ts">
const compact=ref(false);
onMounted(()=>{try{compact.value=localStorage.getItem('cart:compact')==='1';}catch{}});
function change(event:Event){compact.value=(event.target as HTMLInputElement).checked;try{localStorage.setItem('cart:compact',compact.value?'1':'0');}catch{}}
</script>
<template><label><input type="checkbox" :checked="compact" @change="change">简洁摘要</label></template>
```

## 写入操作以服务器确认的 revision 为准

更新购物车后，如果多个操作交错返回，旧 revision 不应覆盖新摘要。revision 的语义由后端定义，必须在同一账户和同一购物车生命周期内单调增长。不同账户、不同购物车实例不能直接比较。前端也需要保留身份检查，避免退出之后旧写入成功回调重新显示私有信息。

```html
<div>
  <section><button type="button" data-add>加入购物车</button><output data-revision></output><p role="status" data-save-result></p></section>
</div>
```

```typescript
function commitSummary(current:CartSummary,incoming:CartSummary,owner:string|null){
 if(incoming.owner!==owner||current.owner!==owner||incoming.revision<current.revision)return current;
 return incoming;
}
// 调用方先检查本次写入捕获的账户代数，再执行 commitSummary。
```

## 通过服务端路由建立权限与缓存边界

服务端 handler 只读取当前会话对应的购物车。若返回个性化摘要，应确保中间缓存不会将一个用户的内容复用给另一个用户。下例引用应用自有 session 和 repository 模块，它们负责身份验证和数据库读取；不存在登录态时按产品约定返回匿名空摘要。页面响应的缓存规则也必须匹配私有数据。

```html
<div>
  <section><h3>账户购物车</h3><p>仅展示当前账户数据</p><output data-session-state></output></section>
</div>
```

```typescript
// server/api/cart/summary.get.ts
import {readSession} from '~/server/utils/session';
import {readCartSummary} from '~/server/utils/cartRepository';
export default defineEventHandler(async event=>{
 setResponseHeader(event,'Cache-Control','private, no-store');
 const session=await readSession(event);if(!session)return emptyCart();
 return parseSummary(await readCartSummary(session.userId));
});
```

## 用两个隔离会话复现请求污染

单用户测试无法证明请求隔离。Playwright 中创建两个独立 browser context，使用测试环境已有登录夹具，令两个用户拥有不同件数；同时访问相同路径，检查首个 HTML 和水合后的摘要一致。故意交错服务端返回顺序，确保跨请求不存在模块级状态共享。下面的测试辅助函数不包含实际账号凭证。

```html
<div>
  <section><h3>隔离测试</h3><dl><dt>账户 A</dt><dd data-a></dd><dt>账户 B</dt><dd data-b></dd></dl></section>
</div>
```

```typescript
import type {Page} from '@playwright/test';
import {expect} from '@playwright/test';
async function assertCartIsolation(a:Page,b:Page,countA:number,countB:number){
 await Promise.all([a.goto('/cart'),b.goto('/cart')]);
 await Promise.all([expect(a.getByText(`购物车 ${countA} 件`)).toBeVisible(),expect(b.getByText(`购物车 ${countB} 件`)).toBeVisible()]);
}
```

## 部署前检查 payload、错误与退出流程

从浏览器网络面板检查 SSR 页面和 payload 不含凭证、私有内部字段；在控制台排查 hydration warning；刷新失败时保持明确的旧数据状态而不是假装件数为零；退出时先让旧请求代数失效，再清理状态与异步缓存。useState 解决的是 Nuxt 上下文中的共享和传输，不是跨用户服务端全局数据库，也不能替代身份授权。

```html
<div>
  <section><h3>状态验收</h3><ol><li>首次水合一致</li><li>跨账户隔离</li><li>退出后旧响应失效</li><li>私有响应不共享缓存</li></ol></section>
</div>
```

```bash
npm run build
npm run preview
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

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<!-- publisher:github-format=3 -->
