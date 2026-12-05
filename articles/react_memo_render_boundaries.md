# React 渲染性能实战：memo、useMemo 与 useCallback 的使用边界

一个复杂的管理后台可能在输入框每次变化时重新执行大型列表组件。React 的渲染过程并不等于浏览器一定会修改 DOM，优化之前应先识别实际的计算和提交成本。本文以项目筛选列表为例，说明组件记忆化、引用稳定性、Context 更新以及性能验证方法。示例以现代 React 函数组件为基础；启用了 React Compiler 的项目还应评估编译器已经完成的优化。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 区分父组件更新与子组件 DOM 更新

父组件的状态变化可能使子组件函数重新执行，但 React 会根据渲染结果决定实际 DOM 更新。仅观察 console.log 的次数不能证明页面存在明显卡顿，开发模式下 Strict Mode 也可能额外调用函数。应优先定位输入或滚动受到影响的业务区域。

```html
<div>
  <section class="project-screen"><label>筛选项目<input type="search" name="keyword"></label><ul><li>项目 Alpha</li><li>项目 Beta</li></ul></section>
</div>
```

```tsx
import { useState } from 'react';
export function SearchPage() {
  const [query, setQuery] = useState('');
  return <section><input aria-label="筛选项目" value={query} onChange={e => setQuery(e.target.value)} /><p>当前关键词：{query}</p></section>;
}
```

## 2. 使用 memo 建立可跳过的组件边界

memo 默认逐项通过 Object.is 比较 props。若组件的 props 保持相同，React 通常可以跳过由父组件更新引起的重新渲染，但它并不是强制保证；组件自身的状态和所读取的 Context 变化仍可触发更新。

```html
<div>
  <article class="project-card"><h2>研发工具</h2><p>当前状态：运行中</p></article>
</div>
```

```tsx
import { memo } from 'react';
export const ProjectCard = memo(function ProjectCard({ name, status }: { name: string; status: string }) {
  return <article><h2>{name}</h2><p>当前状态：{status}</p></article>;
});
```

## 3. 对象字面量为何可能使 memo 失效

在父组件每次执行时创建新的对象，即使字段内容相同，引用也通常不同。对于只需要名称和状态的展示组件，优先传递这两个原始值，而非把整个复杂配置对象传给它。

```html
<div>
  <section class="project-overview"><article><h2>接口平台</h2><p>维护中</p></article></section>
</div>
```

```tsx
import { ProjectCard } from './ProjectCard';
type Project = { id: string; name: string; status: string };
export function ProjectOverview({ project }: { project: Project }) {
  return <ProjectCard name={project.name} status={project.status} />;
}
```

## 4. 用 useMemo 缓存昂贵的派生计算

筛选和排序可从源数据与关键词计算，不需要使用 effect 将结果复制到第二份可写状态。若真实测量显示计算成本较高，可以缓存计算结果。输入数组应保持不可变更新，否则引用不变时可能错误复用旧结果。

```html
<div>
  <section class="filtered-projects"><h2>匹配项目</h2><ul data-project-results></ul><p data-result-count></p></section>
</div>
```

```tsx
import { useMemo } from 'react';
import { ProjectCard } from './ProjectCard';
type Project = { id: string; name: string; status: string };
export function FilteredProjects({ projects, query }: { projects: Project[]; query: string }) {
  const visible = useMemo(() => {
    const key = query.trim().toLowerCase();
    return projects.filter(item => item.name.toLowerCase().includes(key)).sort((a, b) => a.name.localeCompare(b.name));
  }, [projects, query]);
  return <div>{visible.map(item => <ProjectCard key={item.id} name={item.name} status={item.status} />)}</div>;
}
```

## 5. useCallback 只缓存函数定义

如果 memo 子组件接收事件回调，而父组件每次创建新函数，则回调引用会发生变化。可以通过 useCallback 配合函数式状态更新减少依赖。它并不会阻止回调内的逻辑执行，也不应该用于隐藏依赖缺失问题。

```html
<div>
  <ul class="selection-list"><li><label><input type="checkbox" name="project">选择研发项目</label></li></ul>
</div>
```

```tsx
import { memo, useCallback, useState } from 'react';
const Row = memo(function Row({ id, checked, toggle }: { id: string; checked: boolean; toggle: (id: string) => void }) {
  return <label><input type="checkbox" checked={checked} onChange={() => toggle(id)} />{id}</label>;
});
export function SelectionList({ ids }: { ids: string[] }) {
  const [selected, setSelected] = useState<Set<string>>(() => new Set());
  const toggle = useCallback((id: string) => setSelected(prev => {
    const next = new Set(prev); if (next.has(id)) next.delete(id); else next.add(id); return next;
  }), []);
  return <div>{ids.map(id => <Row key={id} id={id} checked={selected.has(id)} toggle={toggle} />)}</div>;
}
```

## 6. 不要通过遗漏依赖获得稳定引用

回调如果需要读取当前查询条件、工作区或权限信息，就必须正确声明依赖。错误地传入空依赖数组可能让操作一直使用第一次渲染时的旧值。下面的导出操作明确依赖当前 workspaceId 和外部导出函数。

```html
<div>
  <section class="export-actions"><h2>工作区数据</h2><button type="button">导出当前工作区</button></section>
</div>
```

```tsx
import { useCallback } from 'react';
export function ExportButton({ workspaceId, exportData }: { workspaceId: string; exportData: (id: string) => void }) {
  const run = useCallback(() => exportData(workspaceId), [workspaceId, exportData]);
  return <button type="button" onClick={run}>导出当前工作区</button>;
}
```

## 7. Context 更新不受 memo props 比较阻挡

如果一个组件读取主题 Context，主题值变化时，它仍然需要更新。可以让外层适配组件读取 Context，将真正需要的原始值传给内部记忆化组件；不要为了阻止渲染而破坏主题或语言的更新。

```html
<div>
  <section class="project-theme"><article class="theme-preview"><h2>项目概览</h2><p>根据应用主题调整外观。</p></article></section>
</div>
```

```tsx
import { createContext, memo, useContext } from 'react';
export const ThemeContext = createContext<'light' | 'dark'>('light');
const Card = memo(function Card({ theme }: { theme: string }) {
  return <article data-theme={theme}>项目概览</article>;
});
export function ThemeCard() { return <Card theme={useContext(ThemeContext)} />; }
```

## 8. 自定义比较函数可能比重新渲染更贵

memo 允许传入自定义比较函数，但比较必须覆盖所有会影响输出的 props，包括回调。深度遍历大型对象可能抵消优化收益，还会因遗漏回调造成旧闭包。以下行组件仅接收稳定的记录 ID 与状态，默认比较已经足够。

```html
<div>
  <section class="status-table"><p>任务 A：处理中</p><p>任务 B：已完成</p></section>
</div>
```

```tsx
import { memo } from 'react';
export const StatusRow = memo(function StatusRow({ id, status }: { id: string; status: string }) {
  return <p>{id}：{status}</p>;
});
```

## 9. 使用 Profiler 记录实际渲染成本

React Profiler 可以观察组件树的提交及 actualDuration 等指标。测量时应采用真实数据量和相同操作路径，区分开发工具开销与生产构建表现，不用某一次测量结果推断所有用户设备的收益。

```html
<div>
  <section class="performance-report"><h2>渲染诊断</h2><p>比较相同筛选操作的提交记录与渲染耗时。</p></section>
</div>
```

```tsx
import { Profiler, type ReactNode } from 'react';
export function MeasuredList({ children }: { children: ReactNode }) {
  return <Profiler id="ProjectList" onRender={(id, phase, actualDuration) => {
    console.debug({ id, phase, actualDuration });
  }}>{children}</Profiler>;
}
```

## 10. 优先修复结构问题而非全局加缓存

把短生命周期的输入状态留在真正需要的组件中，避免每次按键都让整个应用更新。大量 DOM 节点导致的布局成本应通过分页或虚拟列表解决。若项目采用 React Compiler，先理解其自动记忆化能力，再决定是否增加手工缓存。

```html
<div>
  <section class="workspace-layout"><aside><h2>筛选条件</h2><input type="search" aria-label="筛选条件"></aside><main><h2>项目列表</h2><p>按页加载项目。</p></main></section>
</div>
```

## 总结

memo、useMemo 和 useCallback 是性能工具，不是业务正确性的基础。正确依赖、不可变更新和清晰状态边界应先于记忆化；只有通过实际分析确认渲染或计算存在瓶颈后，才值得引入相应优化。

- 从党性入手 抓住作风问题本质
- 暴雨暴雪来了！大降温
- 小区禁止外卖上楼 机器人送1次0.99元
- 世界最快高铁列车完成设计定型
- 甲亢哥现身上海跳闪身步
- 国乒将与日本争冠
- “山野系男明星”越来越多
- L-15E高级教练机“回娘家”
- 独居女孩遇害：房东2天后发现异常报警
- 国务院安委会对福建隧道火灾挂牌督办
- 女明星不一定要穿裙子一样漂亮
- 日常接触购物小票会致癌？谣言
- “大巴司机开小门逃跑 没通知乘客”
- 王楚钦爆冲名场面
- 7岁女童叼风车摔倒 木棍直插脖颈
- 重卡女司机在长沙开嗓 唱进全国十强
- 娜扎被裙子勒红了
- 南京通报“女子怀疑大爷偷拍”
- 陆军特战队超萌小摩托全网求同款
- 李乃文：我算计朱瞻基 我是计算基
- 甲亢哥现身上海外滩打太极
- 田曦薇红毯造型像把丝巾裹身上
- 卡卡现身重庆 球迷扛20多斤相框追星
- 这些证书能抵个税
- 娜扎红毯被喊全名的反应
- 物业费涨价 业主该不该交
- 小区飘下大量百元钞票 目击者发声
- 比尔盖茨炮轰马斯克
- 长沙气温狂飙至30℃ 12月穿短袖
- 王楚钦神仙球
- 尖叫之夜田曦薇姜珮瑶撞衫
- 22岁男生爬山失联28天家属发声
- 国乒8-1击败德国队
- 80孃孃团：把生活过成自己喜欢的样子
- 盖茨：AI抢饭碗不是危言耸听
- 已有车主收到特斯拉FSD推送
- 浙江发现万年云湖遗址
- 林允造型被调侃像扑棱蛾子
- 赛前张雪儿子宣誓忘词 台下欢呼打气
- 遇害华人厨师家属发声：捐献其器官
- 薛之谦确诊单耳疲劳性失聪
- 张雨霏打破100米蝶泳短池亚洲纪录
- 22岁男子网购石膏粉自制牙套被卡
- 沈腾和白鹿像过年来串亲戚的
- 尖叫之夜杨紫C位
- 我们可能低估了周杰伦的赚钱能力
- 田曦薇尖叫之夜第三套造型
- 曾加价也要买的国产大众CC正式停产
- 林诗栋蒯曼3比0横扫德国组合
- 美国今年麻疹确诊病例接近7000例

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<!-- publisher:github-format=3 -->
