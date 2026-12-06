# React useTransition 处理重列表筛选：紧急输入、后台更新与性能测量

当已加载记录很多时，用户在输入框中输入关键词，每次字符变化都可能触发大量过滤和列表渲染。React 的 transition 可将部分状态更新标记为非紧急，让更高优先级的输入更新先得到处理。本文以本地记录筛选为例，说明 useTransition 的适用边界，它不减少算法复杂度，也不会自动取消网络请求。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先区分输入值与已应用的筛选值

受控 input 的更新必须及时响应用户输入。如果将它的 value 对应状态直接放进 transition，可能无法正确驱动受控输入。维护 inputValue 与 filterQuery 两个状态：前者紧急更新，后者用于可延后的结果渲染。它们有不同交互含义，并非同一份数据的无意义复制。

```html
<div>
  <label>搜索记录<input type="search" name="q"></label><p role="status" data-filter-state></p><ol data-results></ol>
</div>
```

```jsx
const [input,setInput]=useState('');const [query,setQuery]=useState('');const [isPending,startTransition]=useTransition();
```

## 2. 识别慢的是计算、组件渲染还是网络

若列表读取来自服务器，主要延迟可能是网络；若本地过滤需要大量字符串处理，瓶颈可能是计算；若计算很快但渲染数万个节点，瓶颈则可能在组件和 DOM。先用性能面板及 Profiler 测量不同阶段。transition 主要影响 React 更新调度，不能让任意同步 JavaScript 自动变成后台线程。

```html
<div>
  <section><h3>筛选诊断</h3><output data-match-count></output><output data-last-commit></output></section>
</div>
```

```javascript
function measureFilter(rows,query){const start=performance.now();const result=rows.filter(row=>row.title.includes(query));return {result,elapsed:performance.now()-start};}
```

## 3. 建立纯筛选函数和可独立渲染的列表

筛选函数根据 rows 与 query 得到匹配数组，不在渲染时修改数据或发送请求。将列表拆为独立组件并使用 memo，使仅输入值变化而筛选值尚未变化时，列表有机会跳过普通父级重渲染。数据引用稳定性仍重要，如果每次父渲染都构造新 rows，memo 可能失效。

```html
<div>
  <section><h3>匹配结果</h3><ul aria-label="筛选结果"><li>待匹配记录</li></ul></section>
</div>
```

```jsx
import {memo,useMemo,useState,useTransition} from 'react';
const Results=memo(function Results({rows,query}){
  const matches=useMemo(()=>{const q=query.trim().toLowerCase();return rows.filter(row=>row.title.toLowerCase().includes(q));},[rows,query]);
  return <section><p>{matches.length} 条结果</p><ul>{matches.map(row=><li key={row.id}>{row.title}</li>)}</ul></section>;
});
```

## 4. 在事件处理器中标记结果更新优先级

startTransition 会同步执行传入的函数，并标记其中安排的 React 状态更新。不要在回调里执行昂贵同步计算再 setState，因为该计算仍在当前调用栈中阻塞输入。只在 transition 中设置筛选状态，实际筛选发生在结果组件的渲染中。

```html
<div>
  <label>关键词<input type="search" data-input></label><output data-applied-query></output>
</div>
```

```jsx
function onChange(event){const value=event.target.value;setInput(value);startTransition(()=>setQuery(value));}
```

## 5. 让用户知道结果正在追赶输入

isPending 可用于展示结果更新中，但不能当作网络加载状态。过渡期间旧列表仍可能可见，应告诉用户当前结果可能对应较早的筛选值。不要在每次输入期间清空旧列表，除非产品需要。输入本身继续可操作，避免将所有控件都禁用。

```html
<div>
  <section><p role="status" data-pending>正在更新筛选结果</p><section aria-busy="true" data-list></section></section>
</div>
```

```jsx
function SearchPanel({rows}){
  const [input,setInput]=useState(''),[query,setQuery]=useState('');
  const [isPending,startTransition]=useTransition();
  function change(event){const value=event.target.value;setInput(value);startTransition(()=>setQuery(value));}
  return <section><label>搜索<input value={input} onChange={change}/></label>
    <p role="status">{isPending?'正在更新结果':'结果已更新'}</p>
    <section aria-busy={isPending}><Results rows={rows} query={query}/></section></section>;
}
```

## 6. 过渡更新可被更高优先级更新打断

React 可以在可中断渲染过程中放弃中间筛选结果并处理新的更新，因此渲染逻辑必须无副作用。不要在列表渲染函数里提交统计请求或修改全局数组；被放弃的渲染不代表用户真正看到结果。已提交结果的外部同步应放到适当 effect 或事件边界。

```html
<div>
  <section><h3>当前已应用筛选</h3><output data-applied></output><button type="button" data-clear>清空</button></section>
</div>
```

```jsx
function clear(){setInput('');startTransition(()=>setQuery(''));}
```

## 7. 网络查询仍需防抖、取消和请求身份

如果改成远程搜索，transition 不会限制每秒请求数量，也不保证旧 Promise 不覆盖新数据。应由独立查询层管理请求、取消与最终提交身份；需要时将已经取得的数据安排为 transition 更新。不要把 isPending 当作 fetch 的唯一完成信号，尤其是 React 版本对异步 action 的支持存在差异。

```html
<div>
  <section><p role="status" data-network-state></p><button type="button" data-retry>重试查询</button></section>
</div>
```

```javascript
let generation=0,active;
async function remoteSearch(query,apply){active?.abort();const ctrl=active=new AbortController(),id=++generation;const response=await fetch('/api/records?'+new URLSearchParams({q:query}),{signal:ctrl.signal});if(!response.ok)throw new Error(`HTTP ${response.status}`);const rows=await response.json();if(id===generation&&!ctrl.signal.aborted)apply(rows);}
```

## 8. 当单次计算本身很重时采用其他方案

React 无法在一个任意长的 JavaScript filter 循环中间抢占执行。若单次筛选或索引构建已经构成长任务，应优化算法、预建搜索索引，或移到 Worker；大量 DOM 节点则考虑分页或专门的列表窗口机制。transition 是调度工具，不替代数据结构与渲染规模治理。

```html
<div>
  <section><h3>搜索范围</h3><output data-indexed-records></output><button type="button" data-rebuild>重建搜索索引</button></section>
</div>
```

```javascript
function buildIndex(rows){return rows.map(row=>({id:row.id,normalized:row.title.toLowerCase()}));}
```

## 9. 使用相同负载验证交互而非编造加速倍数

构造同一批测试数据与相同输入序列，在相同浏览器构建模式中比较普通更新和 transition 更新。记录输入响应、提交耗时及是否存在长任务。不要把开发 Strict Mode 的日志计数当成生产性能，也不应预先宣称固定提升百分比。功能测试检查最终筛选值与输入一致。

```html
<div>
  <section><h3>筛选验收</h3><ol><li>快速输入不丢字符</li><li>最终结果对应完整关键词</li><li>网络失败状态独立</li></ol></section>
</div>
```

```jsx
// 使用 React Profiler 记录结果区域的实际提交信息：
<Profiler id="results" onRender={(id,phase,actualDuration)=>recordCommit({id,phase,actualDuration})}><SearchPanel rows={rows}/></Profiler>
```

下面补充功能测试，验证快速输入结束后最终列表正确。它不将 isPending 必定在某个时间出现作为断言，因为测试环境可能快速完成所有更新。性能验收仍应使用真实浏览器与实际负载，分别测量输入更新、最终列表提交和长任务。

```jsx
import {render,screen,within,waitFor} from '@testing-library/react';
import userEvent from '@testing-library/user-event';
it('commits results for the final input value',async()=>{
 const user=userEvent.setup();
 render(<SearchPanel rows={[{id:'1',title:'alpha'},{id:'2',title:'alphabet'},{id:'3',title:'beta'}]}/>);
 const input=screen.getByRole('textbox',{name:'搜索'});
 await user.type(input,'alpha');
 expect(input).toHaveValue('alpha');
 const list=await screen.findByRole('list');
 await waitFor(()=>expect(within(list).getAllByRole('listitem').map(node=>node.textContent)).toEqual(['alpha','alphabet']));
});
```

由于过渡期间可能先返回旧列表，最后一个断言使用 waitFor 等待目标结果而不是等待固定毫秒数。这个功能测试可以证明最终一致性，不能证明输入过程中 transition 一定带来更低延迟。

## 10. 与 useDeferredValue 的选择

当组件拥有触发更新的 setter 时，可以用 useTransition 明确标记非紧急状态；当接收到的值来自 props 或外部调用方，也可考虑 useDeferredValue 让消费方使用延后的值。两者都不是固定延时防抖。最终选择应由组件所有权、真实渲染瓶颈和交互语义决定。

```html
<div>
  <section><h3>本地记录查询</h3><p>输入立即生效，结果可延后提交。</p><output data-result-count></output></section>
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

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<!-- publisher:github-format=3 -->
