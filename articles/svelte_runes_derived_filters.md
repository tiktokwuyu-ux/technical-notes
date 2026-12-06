# Svelte 5 $state 与 $derived 实战：任务筛选、批量选择与副作用拆分

任务管理界面同时支持状态筛选、关键词、选择多条任务和完成统计。如果将过滤结果写入另一个状态并通过 effect 持续同步，容易出现多份数据、循环依赖和不必要的更新。本文以 Svelte 5 runes 为基础，将事实保存在 $state，把派生计算放入 $derived，并将持久化和网络动作留在明确的边界。示例不依赖 SvelteKit。

## 定义领域数据与筛选输入

任务数据包含稳定 id、标题和状态。筛选条件是用户输入，匹配列表和完成比例是结果。用普通对象类型限制状态取值，接口返回 unknown 时仍需运行时校验。Svelte 5 的 $state 对普通对象和数组创建深层响应式代理；对 Map、Set 等内建对象不能假设普通 $state 会跟踪内部变更。

```html
<div>
  <section><h2>任务列表</h2><label>关键词<input type="search" name="q"></label><output data-count></output></section>
</div>
```

```typescript
interface Task {id:string;title:string;done:boolean;}
type StatusFilter='all'|'open'|'done';
function isTask(value:unknown):value is Task{
 return !!value&&typeof value==='object'&&typeof (value as Task).id==='string'&&typeof (value as Task).title==='string'&&typeof (value as Task).done==='boolean';
}
```

## 在 .svelte 文件中声明状态和纯派生

$derived 表达式读取响应式依赖，不应在计算中写入状态。简单表达式用 $derived，复杂循环使用 $derived.by。任务筛选同时依赖任务列表、关键词和状态条件，因此不需要额外监听三个输入来重新计算 filtered。这里完成比例在空列表时显示零，不把除零结果传入界面。

```html
<div>
  <form><label>状态<select name="status"><option>全部</option><option>未完成</option><option>已完成</option></select></label><output data-progress></output></form>
</div>
```

```svelte
<script lang="ts">
 let tasks:Task[]=$state([]);let query=$state('');let status:StatusFilter=$state('all');
 let filtered=$derived.by(()=>{
  const q=query.trim().toLocaleLowerCase();return tasks.filter(t=>(status==='all'||t.done===(status==='done'))&&t.title.toLocaleLowerCase().includes(q));
 });
 let completed=$derived(tasks.filter(t=>t.done).length);
 let progress=$derived(tasks.length?completed/tasks.length:0);
</script>
<output>{Math.round(progress*100)}%</output>
```

## 动态列表使用稳定 key 并原位修改代理属性

对于 $state 包裹的普通数组，可以直接修改代理对象属性，Svelte 会跟踪相关依赖。模板中使用 keyed each 让任务身份与 DOM 对应。不要先解构出 done 的原始布尔值，再期待其随 task.done 自动变化。事件处理函数接收 id 后重新定位当前任务，避免使用已经过期的数组下标。

```html
<div>
  <section><ul><li><label><input type="checkbox">检查待办事项</label><button type="button">删除</button></li></ul></section>
</div>
```

```svelte
<script lang="ts">
 let tasks:Task[]=$state([]);
 function toggle(id:string){const task=tasks.find(t=>t.id===id);if(task)task.done=!task.done;}
</script>
{#each tasks as task (task.id)}<label><input type="checkbox" checked={task.done} onchange={()=>toggle(task.id)}>{task.title}</label>{/each}
```

## 使用 SvelteSet 处理选择集合

Set 很适合按 id 保存选择，但普通 Set 内部 add/delete 不会因为外层 $state 自动成为深响应式。Svelte 5 提供 SvelteSet，它的 has、size 和迭代读取可参与反应性。集合中保存字符串 id，不保存整条任务对象。这里明确全选只作用于当前过滤结果，其他隐藏选择保留。

```html
<div>
  <section><button type="button" data-select-visible>全选当前结果</button><button type="button" data-clear-visible>清除当前选择</button><output data-selected-count></output></section>
</div>
```

```typescript
import {SvelteSet} from 'svelte/reactivity';
const selected=new SvelteSet<string>();
function toggleSelected(id:string){selected.has(id)?selected.delete(id):selected.add(id);}
function selectVisible(items:Task[],enable:boolean){for(const item of items){enable?selected.add(item.id):selected.delete(item.id);}}
```

## 在单个组件中组装完整交互

下面组合状态、筛选、选择和批量完成操作。删除任务后需要清理对应 id；批量操作前捕获当前选中且可见的任务，避免隐藏选择被意外执行。若业务希望操作所有选择，应在按钮文案中显示包含隐藏任务的总数。初始任务从 props 复制，组件是本地编辑器，父组件之后改变 initial 不会自动重置草稿。

```html
<div>
  <section><h2>任务工作区</h2><label>搜索<input name="query"></label><button type="button" data-complete>完成选中任务</button><ul data-tasks></ul><output data-visible-count></output></section>
</div>
```

```svelte
<script lang="ts">
 import {SvelteSet} from 'svelte/reactivity';let {initial}:{initial:Task[]}=$props();
 let tasks:Task[]=$state(initial.map(t=>({...t})));let query=$state('');let status:StatusFilter=$state('all');
 const selected=new SvelteSet<string>();
 let filtered=$derived(tasks.filter(t=>(status==='all'||t.done===(status==='done'))&&t.title.toLowerCase().includes(query.trim().toLowerCase())));
 let targets=$derived(filtered.filter(t=>selected.has(t.id)));
 function toggle(id:string){selected.has(id)?selected.delete(id):selected.add(id);}
 function finish(){for(const task of [...targets]){task.done=true;selected.delete(task.id);}}
 function remove(id:string){tasks=tasks.filter(t=>t.id!==id);selected.delete(id);}
</script>
<label>搜索<input bind:value={query}></label><label>状态<select bind:value={status}><option value="all">全部</option><option value="open">未完成</option><option value="done">已完成</option></select></label>
<button onclick={()=>filtered.forEach(t=>selected.add(t.id))}>全选当前结果</button><button disabled={!targets.length} onclick={finish}>完成当前选中的 {targets.length} 项</button>
<ul>{#each filtered as task (task.id)}<li><label><input type="checkbox" checked={selected.has(task.id)} onchange={()=>toggle(task.id)}>{task.title}</label><span>{task.done?'已完成':'未完成'}</span><button onclick={()=>remove(task.id)}>删除</button></li>{:else}<li>没有匹配结果</li>{/each}</ul>
```

## $effect 只负责必须与外部系统同步的工作

将 filtered 写回 $state 没有必要，而且 effect 在浏览器中运行，不能依赖它建立 SSR 首帧内容。对于保存筛选偏好，可以在 onMount 读取旧值，再用 effect 将新值写回。读取时校验枚举，避免旧版本存储引入未知值。错误只影响偏好保存，不应清空任务。

```html
<div>
  <section><p role="status" data-preferences>记住任务筛选条件</p><button type="button" data-reset>恢复全部任务</button></section>
</div>
```

```svelte
<script lang="ts">
 import {onMount} from 'svelte';let status:StatusFilter=$state('all');let ready=$state(false);
 onMount(()=>{try{const v=localStorage.getItem('tasks:filter');if(v==='all'||v==='open'||v==='done')status=v;}catch{}ready=true;});
 $effect(()=>{if(!ready)return;const value=status;try{localStorage.setItem('tasks:filter',value);}catch{}});
</script>
<button onclick={()=>status='all'}>恢复全部任务</button>
```

## 向外部 API 传递独立快照而非响应式代理

外部库可能不理解 Svelte proxy，structuredClone 也不能直接克隆 Proxy。对于普通任务数据，可使用 $state.snapshot 取得非代理快照，或明确提取必要字段。网络请求应该在用户操作时捕获快照，不在请求完成前重新读取变化中的任务数组。下面只提交 id 与目标状态，服务端再次验证权限与版本。

```html
<div>
  <section><button type="button" data-save-batch>提交批量完成</button><p role="status" data-save-state></p></section>
</div>
```

```svelte
<script lang="ts">
 let tasks:Task[]=$state([]);let pending=$state(false);let message=$state('');
 async function save(ids:string[]){if(pending)return;const copy=$state.snapshot(tasks).filter(t=>ids.includes(t.id)).map(t=>({id:t.id,done:true}));if(!copy.length)return;pending=true;try{const res=await fetch('/api/tasks/complete',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({items:copy})});if(!res.ok)throw new Error();message='已确认提交，需刷新最新任务';}catch{message='提交结果未确认';}finally{pending=false;}}
</script>
<button disabled={pending} onclick={()=>save(tasks.map(t=>t.id))}>提交全部任务</button><p role="status">{message}</p>
```

## 大型只读快照可考虑 $state.raw

当任务只通过接口整批替换时，$state.raw 避免对普通对象进行深层代理。它要求通过重新赋值更新，而不能期待内部直接修改通知界面。与 $state 的选择取决于数据拥有方式，不是所有数组都应该改为 raw。下面是独立的只读列表变更模型，局部编辑时创建新对象。

```html
<div>
  <section><h3>远程任务</h3><button type="button" data-reload>重新载入</button><output data-remote-count></output></section>
</div>
```

```svelte
<script lang="ts">
 let rows:readonly Task[]=$state.raw([]);
 function replace(next:Task[]){rows=next.map(t=>({...t}));}
 function mark(id:string){rows=rows.map(t=>t.id===id?{...t,done:true}:t);}
</script>
<output>{rows.length}</output>
```

## 测试选择在筛选变化与删除时是否一致

测试应覆盖全选当前结果、切换筛选后隐藏选择保留、完成当前可见选择后清理、删除任务时移除 id，以及空列表时按钮禁用。纯筛选函数可独立测试；组件反应性则使用 Svelte Testing Library 或浏览器测试。下面断言的语义是选中项与当前结果的交集，而不是所有已选项。

```html
<div>
  <section><h3>任务交互验收</h3><ol><li>筛选后只完成可见选择</li><li>删除清理选择</li><li>空列表禁用操作</li></ol></section>
</div>
```

```typescript
function visibleSelection(rows:readonly Task[],selected:ReadonlySet<string>){return rows.filter(t=>selected.has(t.id)).map(t=>t.id);}
const rows:Task[]=[{id:'a',title:'A',done:false},{id:'b',title:'B',done:true}];
console.assert(JSON.stringify(visibleSelection(rows.filter(t=>!t.done),new Set(['a','b'])))==='["a"]');
```

## 让数据流服务于维护性

Svelte runes 能精确表达反应性来源，但不能替代业务状态设计。判断一个值是否应使用 $state 时，先问它是否是独立事实；能从已有事实推导的值应使用 $derived；需要读取浏览器或外部系统时再使用 effect 或显式事件。真实项目还应分开本地编辑、服务端确认和查询缓存。这样新增筛选条件或统计项时，只需要修改对应计算，不需要补写多个同步分支。

```html
<div>
  <dl><dt>事实</dt><dd>任务、筛选、选择</dd><dt>派生</dt><dd>匹配列表与目标集合</dd><dt>副作用</dt><dd>偏好存储与提交</dd></dl>
</div>
```

```typescript
function completionLabel(done:number,total:number){return total?`${done}/${total} 已完成`:'暂无任务';}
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

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<!-- publisher:github-format=3 -->
