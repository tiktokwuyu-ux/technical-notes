# React 派生状态实战：购物清单金额、批次更新与 useEffect 的职责边界

购物清单同时保存商品数量、选中状态、折扣和总价。若总价通过 effect 监听 items 再写入另一个 state，页面可能先提交旧总价，再提交新总价。本文从金额与数量的纯计算入手，区分来源状态、派生数据、外部同步和服务端确认价格，构建无需额外 effect 同步总价的组件。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 识别能够从已有数据计算的字段

商品数量、单价和是否选中是来源数据，已选总件数和小计可以计算得到。除非总价来自独立的服务器报价，否则不应把它作为另一份可独立修改的状态。两份来源会增加同步时机、初始值和更新遗漏问题。先把依赖关系写成纯函数。

```html
<div>
  <section><h2>采购清单</h2><label><input type="checkbox" checked>键盘</label><output data-total></output></section>
</div>
```

```typescript
type Line={id:string;name:string;quantity:number;unitCents:number;selected:boolean};
```

## 2. 使用整数金额并检查计算边界

对于以分为单位的常见货币金额，可在安全整数范围内进行加减乘。浮点元直接相加可能产生舍入误差；涉及税率、比例或不同精度货币时仍需明确舍入规则。计算函数拒绝非法数量和金额，也检查乘积及累计值是否超过安全整数范围。

```html
<div>
  <dl><dt>数量</dt><dd>2</dd><dt>单价</dt><dd>¥12.30</dd><dt>小计</dt><dd>¥24.60</dd></dl>
</div>
```

```typescript
function calculate(lines:readonly Line[]){
  let quantity=0,cents=0;
  for(const row of lines){if(!row.selected)continue;
    if(!Number.isSafeInteger(row.quantity)||row.quantity<0||!Number.isSafeInteger(row.unitCents)||row.unitCents<0)throw new Error('清单数据无效');
    const amount=row.quantity*row.unitCents;quantity+=row.quantity;cents+=amount;
    if(!Number.isSafeInteger(amount)||!Number.isSafeInteger(cents)||!Number.isSafeInteger(quantity))throw new Error('金额或数量超出范围');
  }
  return {quantity,cents};
}
```

## 3. 在渲染中计算而不是 effect 写回

React 渲染应保持纯净。由当前 items 得到 total 是普通计算，不需要等待提交后的 effect。这样同一次渲染得到的数量与金额来自同一个状态快照。不要在 calculate 中发送请求、写 localStorage 或修改数组；这些属于外部同步或事件处理。

```html
<div>
  <section><h3>本地预估</h3><output data-selected-count></output><output data-estimate></output></section>
</div>
```

```jsx
const [lines,setLines]=useState(initialLines);
const totals=calculate(lines);
// 不再维护 setTotal 与监听 lines 的 effect。
```

## 4. 按商品身份进行函数式更新

连续点击加号时，每次都应基于最新状态计算数量，而不是捕获某次渲染的旧 quantity。使用函数式更新和稳定商品 ID；未命中或无实际变化的行保留原引用。数量限制应由领域规则定义，不能只依赖按钮禁用，其他入口也应遵守相同约束。

```html
<div>
  <article data-line-id="p1"><h3>键盘</h3><button type="button" data-minus>减少</button><output>1</output><button type="button" data-plus>增加</button></article>
</div>
```

```typescript
function changeQuantity(rows:readonly Line[],id:string,delta:number,max:number):Line[]{return rows.map(row=>{if(row.id!==id)return row;const quantity=Math.max(0,Math.min(max,row.quantity+delta));return quantity===row.quantity?row:{...row,quantity};});}
```

## 5. 完成清单组件的本地数据流

下面将选择、数量与总额整合到同一个组件。用户操作只更新来源数据，渲染根据 calculate 得到总额。maxQuantity 是业务提供的上限，initialLines 应由调用方先验证。服务端报价与本地估算分别显示，不将本地计算视为最终支付金额。

```html
<div>
  <section><label><input type="checkbox" checked>选择商品</label><button type="button">增加数量</button><output aria-live="polite" data-total></output></section>
</div>
```

```tsx
import {useState} from 'react';
function Cart({initialLines,maxQuantity}:{initialLines:Line[];maxQuantity:number}){
  const [lines,setLines]=useState(initialLines);const totals=calculate(lines);
  const currency=new Intl.NumberFormat('zh-CN',{style:'currency',currency:'CNY'});
  return <section>{lines.map(row=><article key={row.id}>
    <label><input type="checkbox" checked={row.selected} onChange={e=>{const selected=e.target.checked;setLines(old=>old.map(item=>item.id===row.id?{...item,selected}:item));}}/>{row.name}</label>
    <button type="button" disabled={row.quantity===0} onClick={()=>setLines(old=>changeQuantity(old,row.id,-1,maxQuantity))}>减少</button>
    <output>{row.quantity}</output><button type="button" disabled={row.quantity>=maxQuantity} onClick={()=>setLines(old=>changeQuantity(old,row.id,1,maxQuantity))}>增加</button>
  </article>)}<p>已选 {totals.quantity} 件，预估 {currency.format(totals.cents/100)}</p></section>;
}
```

## 6. 只有测量到成本时才考虑缓存计算

useMemo 可以缓存依赖不变时的计算结果，但不是业务持久化或正确性保证。若 items 引用每次都变化，缓存可能频繁重新计算。应首先保证不可变更新和计算函数正确，然后在大量数据与高频渲染下测量实际开销。普通几十行清单不必预设 useMemo 一定更快。

```html
<div>
  <section><h3>清单统计</h3><output data-item-count></output><output data-total></output></section>
</div>
```

```jsx
const totals=useMemo(()=>calculate(lines),[lines]);
// 仅在确认计算成本值得缓存时采用，逻辑结果应与直接计算一致。
```

## 7. effect 用于同步真实外部系统

如果清单需要本地草稿持久化或与外部订阅同步，effect 是适合的边界之一。依赖项应包含实际同步的数据；清理定时器避免旧快照在新状态后写入。不要用 effect 将 subtotal 拷贝到 anotherState，这不是与外部系统同步。

```html
<div>
  <p role="status" data-draft-state>本地草稿状态</p><button type="button" data-clear-draft>清除草稿</button>
</div>
```

```jsx
useEffect(()=>{const timer=setTimeout(()=>{try{localStorage.setItem(draftKey,JSON.stringify(lines));}catch{/* 由应用报告保存失败 */}},300);return ()=>clearTimeout(timer);},[draftKey,lines]);
```

## 8. 服务端报价是独立的远程状态

促销、税率、库存与账户价格可能需要服务器计算，远程报价不能假装由本地公式推导。提交时发送已选商品 ID 与数量，并使用请求身份关联返回的报价。用户继续修改清单后，原报价应标记过期；结算以服务器确认结果为准，不信任客户端价格。

```html
<div>
  <section><h3>服务器报价</h3><output data-confirmed-price></output><p role="status" data-quote-expired></p><button type="button">重新报价</button></section>
</div>
```

```typescript
function quotePayload(lines:readonly Line[]){return lines.filter(row=>row.selected&&row.quantity>0).map(({id,quantity})=>({id,quantity}));}
```

远程报价要记录请求对应的清单快照。即使服务器响应较晚，只要当前选择或数量已经改变，旧报价就不再适合作为结算依据。这里将所选记录按 id 排序生成报价身份；若后端报价还依赖地区、优惠券或账户，则必须将它们纳入 key。不要把本地金额相同当成报价身份相同，因为两份不同商品组合可能恰好金额一致。

```typescript
function quoteKey(lines:readonly Line[],accountId:string){
 const items=quotePayload(lines).sort((a,b)=>a.id===b.id?0:a.id<b.id?-1:1);
 return JSON.stringify([accountId,items]);
}
interface ConfirmedQuote {key:string;quoteId:string;amountCents:number;expiresAt:number;}
function usableQuote(quote:ConfirmedQuote|null,currentKey:string,now=Date.now()){
 return quote!==null&&quote.key===currentKey&&quote.expiresAt>now?quote:null;
}
```

## 9. 测试同一渲染中的计算一致性

纯 calculate 测试覆盖未选中商品、零数量、空清单、大数溢出与不同金额。组件测试快速点击增减和切换选择，检查显示总额是否与当前行一致；不必等待一个专门同步派生状态的 effect。服务端报价测试另行覆盖旧请求晚返回与报价失效。

```html
<div>
  <section><h3>金额验收</h3><ol><li>取消选择后金额立即更新</li><li>连续增加不丢失数量</li><li>服务器确认金额单独处理</li></ol></section>
</div>
```

```typescript
const sample:Line[]=[{id:'a',name:'测试',quantity:2,unitCents:123,selected:true}];
console.assert(calculate(sample).cents===246);
console.assert(calculate([{...sample[0],selected:false}]).cents===0);
```

## 10. 确定单一数据来源而非禁止所有 effect

并非所有显示数据都可以从本地来源推导，远程状态、订阅和浏览器 API 需要独立生命周期。关键是先判断一个字段是否由同一渲染中的其他数据唯一确定。纯派生计算放在渲染或经过测量的 memo 中，用户操作更新来源，外部系统使用相应同步机制，才能避免不必要的中间状态。

```html
<div>
  <section><h3>结算摘要</h3><p>本地预估与最终报价分别展示。</p><button type="button" data-confirm>确认服务端报价</button></section>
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

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<!-- publisher:github-format=3 -->
