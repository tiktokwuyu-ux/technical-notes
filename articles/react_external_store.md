# React useSyncExternalStore 实战：订阅外部数据源与稳定快照

React 应用有时需要读取已有的事件总线、浏览器在线状态或非 React 状态容器。直接在 render 中读取可变对象，可能在并发渲染时看到不一致的值。useSyncExternalStore 提供标准订阅和快照接口。本文以连接状态与消息计数为例说明正确的集成方式。

## 1. 先区分内部状态与外部状态

如果数据完全属于单个 React 组件，useState 通常就足够了。只有状态由 React 之外的系统持有，且组件需要持续读取它时，才考虑这个 Hook。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/097eae212646aab4eb3f7216f9e635b589692066">
  <section><h2>连接中心</h2><p>显示通信状态与未读消息数</p></section>
</div>
```

## 2. 实现稳定的外部快照

getSnapshot 返回的是当前数据视图。没有数据变化时必须返回相同的对象引用，而不是每次调用都创建一个新对象。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <output aria-label="未读消息数">{snapshot.unread}</output>
</div>
```

```ts
type Snapshot = Readonly<{ online: boolean; unread: number }>;
let snapshot: Snapshot = Object.freeze({ online: true, unread: 0 });
const listeners = new Set<() => void>();
export const getSnapshot = () => snapshot;
export function update(next: Snapshot) {
  if (next.online === snapshot.online && next.unread === snapshot.unread) return;
  snapshot = Object.freeze({ ...next });
  listeners.forEach(listener => listener());
}
```

## 3. 订阅函数必须提供清理

subscribe 接收通知回调并返回取消订阅函数。定义在组件外部可保持函数身份稳定，减少不必要的重新订阅。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <p role="status">{snapshot.online ? '在线' : '离线'}</p>
</div>
```

```ts
export function subscribe(listener: () => void) {
  listeners.add(listener);
  return () => { listeners.delete(listener); };
}
```

## 4. 在 React 组件中读取快照

Hook 负责协调订阅与快照读取，组件不需要再维护一份通过 effect 同步的本地副本。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <section aria-label="消息摘要">
    <span>未读：{snapshot.unread}</span>
    <span>{snapshot.online ? '可用' : '断开'}</span>
  </section>
</div>
```

```tsx
import { useSyncExternalStore } from 'react';
const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
```

## 5. 适配浏览器在线状态

navigator.onLine 表示浏览器判断的网络连接状态，不代表业务服务必然可达。应单独记录业务连接探测结果。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <p role="status">{online ? '设备有网络连接' : '设备离线'}</p>
</div>
```

```ts
function subscribeOnline(notify: () => void) {
  window.addEventListener('online', notify);
  window.addEventListener('offline', notify);
  return () => {
    window.removeEventListener('online', notify);
    window.removeEventListener('offline', notify);
  };
}
const readOnline = () => navigator.onLine;
```

## 6. 服务器渲染时的初始快照

getServerSnapshot 在服务端及客户端水合阶段提供初始数据。两端必须一致。若每个用户有不同的初始数据，需要通过请求作用域和序列化机制传递，不能共享全局私人状态。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <aside aria-label="初始连接信息"><span>连接状态将在客户端更新</span></aside>
</div>
```

```ts
const initialSnapshot = Object.freeze({ online: true, unread: 0 });
const getServerSnapshot = () => initialSnapshot;
```

## 7. 避免无意义的整体更新

当数据对象拥有大量字段时，一个新快照可能触发所有相关订阅者重新读取。拆分业务独立的状态容器，或使用具备选择器能力的成熟实现。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/75af52f5c33999f7dc136f021f71bc9fe4a0e57d">
  <section><h2>未读消息</h2><strong>{unread}</strong></section>
</div>
```

```tsx
const getUnread = () => getSnapshot().unread;
const getServerUnread = () => getServerSnapshot().unread;
const unread = useSyncExternalStore(subscribe, getUnread, getServerUnread);
```

## 8. 确保外部事件有明确的状态所有者

消息到达后由外部 store 更新，不要在每个订阅组件中分别增加计数。否则多组件挂载可能让同一事件被重复计算。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/9230820adc2173383c177b3abd09fd51a5c65e47">
  <button type="button" onClick={markAllRead}>全部标记已读</button>
</div>
```

```ts
function markAllRead() {
  update({ ...getSnapshot(), unread: 0 });
}
```

## 9. 外部事件与业务连接分离

WebSocket 或事件流适配器应独立处理重连、心跳和错误恢复，store 仅接收已规范化的数据。订阅组件并不负责创建每个连接实例。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  <dl><dt>连接状态</dt><dd>{connectionState}</dd><dt>消息数</dt><dd>{snapshot.unread}</dd></dl>
</div>
```

外部事件可能乱序或重复，业务数据仍需稳定 ID、版本或服务端确认。Hook 本身不会自动处理这些协议问题。

## 10. 验证快照和清理行为

测试没有变化时快照引用相同，有变化时引用不同；订阅取消后回调不再执行。React 组件测试还应覆盖挂载与卸载。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <p aria-live="polite">{snapshot.unread === 0 ? '没有未读消息' : '存在新消息'}</p>
</div>
```

```ts
const before = getSnapshot();
update({ ...before });
expect(getSnapshot()).toBe(before);
const callback = vi.fn();
const stop = subscribe(callback);
stop();
update({ ...before, unread: before.unread + 1 });
expect(callback).not.toHaveBeenCalled();
```

## 总结

useSyncExternalStore 解决的是 React 与外部可变数据源之间的读取一致性。正确的实现依赖稳定快照、可清理的订阅和合理的状态边界，而不是简单地将每次外部变化复制到组件内部。

- 保护好传承好利用好非物质文化遗产
- 中国人真是“走到哪种到哪”
- 05后女大学生反向代购月入6万多
- 圆满成功！神舟二十三号返回全记录
- 3名游客误入婚宴随礼300元入席
- 美国家长骑中国产三蹦子接孩子放学
- 金正恩将访华
- 李在明登山鞋底突然掉了
- “小蓝姐姐”谈美琪扮演者离世
- 黄景瑜800多万点赞神图
- 张杰：我洋气不了
- 谣言扰人心 正道定前程
- “日中永不再战之碑”最该立在东京
- 武汉市委书记调整
- 短剧男主角讨薪2000元
- 路人借吴磊自行车拍照未认出本人
- 女孩模仿男同学只能说一模一样
- 震撼画面！神二十三带回一条金色星河
- 免疫力长期低下 癌症风险会升高
- 今年前冬冷后冬暖
- 美国通胀的火烧到黄金身上
- 向鹏黄友政加盟德甲联赛
- 张本智和27拍极限对轰
- 为何推销电话总能“精准”打来
- 31名工人苯中毒24年后陷工伤认定困局
- 青稚白小纯 沙漠否认火锅局承认
- 世界第1松岛领衔日乒对阵埃及
- 何洁曾说艺人赚钱并不多
- 大城市正在拼命建机场
- 中国男篮不慌不行了
- 混团世界杯勒布伦兄弟出战
- 王楚钦：相信队友但不依赖队友
- 航天员在太空连摸鼻子都可能出错
- 杜特尔特将受审 已记不得家人名字
- IG官宣Assum离队
- 巴航天员吟诵“更上一层楼”获回应
- 航天员着陆后的第一顿热饭菜单
- 坏回暖真来了 南方多省将达30度
- 外国游客砍价 假装离开再求抹零
- 干部“卧底”送外卖 重点在真跑真干
- 混团世界杯：美国vs罗马尼亚
- 广州通报半挂车被拦司机攻击执法人员
- 考编培训乱象调查
- 金价反弹 有人一犹豫多掏近3000元
- 乘客静音车厢打掼蛋 乘务员未制止
- 手游《愤怒的小鸟》将重返中国大陆市场
- 中缅跨国马拉松要求选手须戴定位器
- 明星带货不一定真的是明星带货
- 十余家轮胎企业集体涨价
- 超5亿人爱上 户外运动为何如此火热

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<!-- publisher:github-format=3 -->
