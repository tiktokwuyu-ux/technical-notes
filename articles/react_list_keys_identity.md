# React 列表 key 与组件身份：重排后输入串行、草稿保留和主动重置

任务编辑列表包含每行独立备注输入。如果使用数组 index 作为 key，将第一项移动到最后时，备注可能继续留在原位置，看起来像不同任务之间串行。本文用任务编辑器说明 key 如何参与同级组件身份匹配，如何结合稳定业务 ID，以及何时需要主动重置局部状态。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 复现重排导致的局部状态错位

每个 TaskRow 内部通过 useState 保存备注，初始值来自任务对象。使用 index 作为 key 时，重排后相同位置的组件可能被 React 复用，而它的局部 state 不会根据新 props 自动初始化。因此任务标题变化但输入内容仍对应原任务。这个问题不是 input 的 value 属性失效。

```html
<div>
  <section><article><h3>任务 A</h3><input aria-label="任务 A 备注" value="A 草稿"></article><article><h3>任务 B</h3><input aria-label="任务 B 备注" value="B 草稿"></article></section>
</div>
```

```jsx
// 可复现问题：任务重排后 index 仍对应原位置。
{tasks.map((task,index)=><TaskRow key={index} task={task}/>)}
```

## 2. key 是同级列表的身份而非全局编号

React 通过组件类型、在树中的位置以及 key 等信息确定状态是否保留。key 只需要在同一组兄弟节点中唯一，不需要全站唯一。React 不会把 key 当作普通 props 传给子组件；若行组件需要任务 ID，应单独传入 task 或 id。

```html
<div>
  <article data-task-id="task-7"><h3>同步数据</h3><label>备注<input name="note"></label></article>
</div>
```

```jsx
{tasks.map(task=><TaskRow key={task.id} task={task}/>)}
```

## 3. 新建本地任务时一次生成身份

服务器还未分配 ID 的新行，也需要在创建任务时生成稳定的 clientId。不能在每次渲染时使用 Math.random 或 crypto.randomUUID 生成 key，否则每次重新渲染都会被视为新组件，输入焦点和局部状态反复丢失。服务端确认后可保留本地 key，并记录 serverId。

```html
<div>
  <button type="button" data-add>添加临时任务</button><p data-new-task>尚未提交</p>
</div>
```

```typescript
type Task={clientId:string;serverId?:string;title:string;note:string};
function newTask(title:string):Task{return {clientId:crypto.randomUUID(),title,note:''};}
```

## 4. 行内草稿与任务数据的所有权

局部备注适合只在当前行展示的短期草稿。如果列表筛选会卸载该行，而业务要求筛选恢复后保留未保存备注，就不能只依赖行组件内部 state。应把草稿提升为按任务 ID 索引的状态或持久化服务。key 保证匹配已有兄弟节点，不保证已经卸载的组件状态永久存在。

```html
<div>
  <article data-task-id="local-a"><label>任务备注<textarea name="note"></textarea></label><p role="status" data-draft></p></article>
</div>
```

```jsx
function TaskRow({task,onMove}){const [note,setNote]=useState(task.note);return <article><h3>{task.title}</h3><label>备注<input value={note} onChange={e=>setNote(e.target.value)}/></label><button type="button" onClick={()=>onMove(task.clientId)}>移到末尾</button></article>;}
```

## 5. 使用不可变重排保留任务对象

重排函数根据稳定 ID 找到元素，复制数组后移动对象，不改变原列表。React 根据 key 将已有行组件与新位置对应。未命中和已经位于最后的情况返回原数组；避免直接调用 state.splice 改变原数组，导致更新检测和历史快照不一致。

```html
<div>
  <section><h3>当前任务顺序</h3><ol data-task-order></ol><button type="button" data-reorder>调整顺序</button></section>
</div>
```

```tsx
import {useState} from 'react';
function moveToEnd<T extends {clientId:string}>(rows:T[],id:string):T[]{const index=rows.findIndex(row=>row.clientId===id);if(index<0||index===rows.length-1)return rows;const next=[...rows];const [row]=next.splice(index,1);next.push(row);return next;}
function TaskEditor({initial}:{initial:Task[]}){const [rows,setRows]=useState(initial);return <section>{rows.map(task=><TaskRow key={task.clientId} task={task} onMove={id=>setRows(old=>moveToEnd(old,id))}/>)}</section>;}
```

## 6. 需要跨筛选保留草稿时提升状态

过滤掉一行后，该行组件通常会卸载，再次出现时创建新实例。若备注必须跨筛选保留，可维护 Record<clientId,string>，并通过受控输入传递当前草稿。删除任务时按业务规则清除该 ID 对应草稿，避免记录积累。空字符串是用户主动清空的值，不能用 `draft || task.note` 作为回退。

```html
<div>
  <label>仅显示待处理任务<input type="checkbox" data-filter></label><section data-visible-tasks></section>
</div>
```

```jsx
const [drafts,setDrafts]=useState({});
function updateNote(id,note){setDrafts(old=>({...old,[id]:note}));}
const noteFor=task=>drafts[task.clientId]??task.note;
```

## 7. 用 key 主动重置编辑会话

当用户切换到另一个记录，或者明确开始全新编辑时，可使用记录身份与编辑会话编号作为组件 key，令旧局部状态销毁。不要用每次请求的时间戳作为 key，否则普通刷新也会清空草稿。应只在业务要求重置时改变身份。

```html
<div>
  <section><button type="button" data-reset>开始全新编辑</button><p>重置将放弃当前局部备注。</p></section>
</div>
```

```jsx
<TaskRow key={`${task.clientId}:${editorSession}`} task={task} onMove={move}/>
```

## 8. 避免同级重复 key 与改变身份的隐式迁移

重复 key 会破坏 React 对同级身份的区分。数据接入时检查 ID 唯一性，不要通过数组下标后缀掩盖服务端重复记录问题。服务器 ID 返回后，若直接把 key 从 clientId 改为 serverId 会触发重挂载；保留稳定 clientId 可避免编辑期间突然重置。

```html
<div>
  <section role="alert"><p data-duplicate-error>任务身份重复时暂停编辑并刷新数据。</p></section>
</div>
```

```typescript
function assertUnique(rows:readonly Task[]){if(new Set(rows.map(row=>row.clientId)).size!==rows.length)throw new Error('任务身份重复');}
```

## 9. 通过重排和删除测试组件状态

测试向 A、B 两行分别输入不同备注，把 A 移到末尾，再检查备注仍属于 A；删除前一项后，后续行不应继承其状态。另测筛选卸载、插入新任务、服务器确认 ID 及主动重置。使用角色和可访问名称定位具体任务，避免只按当前第几个输入框断言。

```html
<div>
  <section><h3>列表身份验收</h3><ol><li>重排后备注随任务移动</li><li>删除不污染相邻行</li><li>显式重置只影响目标会话</li></ol></section>
</div>
```

```typescript
const before=[{clientId:'a'},{clientId:'b'}];const after=moveToEnd(before,'a');
console.assert(after[1]===before[0]&&before[0].clientId==='a');
```

上面的数组测试只证明重排保留记录对象，不能单独证明 React 对组件实例的复用。下面使用真实组件渲染，按行标题找到相应备注，而不是按输入框位置断言。测试前需要将 TaskRow 与 TaskEditor 放在同一个模块中，导出 TaskEditor 并确保 useState 已导入。将 key 临时改为 index 可以作为负向验证：原本应通过的备注身份测试将暴露状态错位。

```jsx
import {render,screen,within} from '@testing-library/react';
import userEvent from '@testing-library/user-event';
it('keeps the local draft attached to the record after reordering',async()=>{
 const user=userEvent.setup();
 render(<TaskEditor initial={[{clientId:'a',title:'任务 A',note:''},{clientId:'b',title:'任务 B',note:''}]}/>);
 const row=title=>screen.getByRole('heading',{name:title}).closest('article');
 const a=()=>within(row('任务 A'));const b=()=>within(row('任务 B'));
 await user.type(a().getByRole('textbox',{name:'备注'}),'draft-A');
 await user.type(b().getByRole('textbox',{name:'备注'}),'draft-B');
 await user.click(a().getByRole('button',{name:'移到末尾'}));
 expect(screen.getAllByRole('heading').map(x=>x.textContent)).toEqual(['任务 B','任务 A']);
 expect(a().getByRole('textbox',{name:'备注'})).toHaveValue('draft-A');
 expect(b().getByRole('textbox',{name:'备注'})).toHaveValue('draft-B');
});
```

## 10. index key 的适用边界

完全静态、不插入删除、不重排且没有独立状态的展示列表使用 index 风险较低，但动态业务列表优先使用稳定实体身份。key 不只是消除控制台警告，它参与 React 的状态保留机制。结合草稿所有权与明确重置规则，才能让排序、分页和编辑操作保持一致。

```html
<div>
  <section><h3>任务编辑区</h3><p>每项任务拥有独立身份与编辑状态。</p><button type="button" data-save>保存任务</button></section>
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

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<!-- publisher:github-format=3 -->
