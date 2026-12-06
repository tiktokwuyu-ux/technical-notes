# TypeScript 类型安全事件总线：事件载荷、订阅释放与异常隔离

编辑器中的文档保存、选区变化和同步状态常需要通知多个独立模块。一个接受任意字符串和 any 载荷的事件总线会使拼写错误与载荷不匹配延迟到运行时。本文实现局部同步事件总线，讨论类型映射、监听器身份、分发过程中的订阅变化和错误处理。它不承担持久化状态职责。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先明确事件总线的作用范围

事件表示某件事已经发生或某个意图需要处理，不适合存储当前文档状态。新订阅者不会自动收到此前发生的事件；需要当前状态的模块应读取独立快照。总线实例按编辑器或工作区创建，避免所有页面共享无边界的全局事件名。

```html
<div>
  <section><h2>文档工作区</h2><button type="button" data-save>保存</button><output data-sync-state></output></section>
</div>
```

```typescript
type EditorEvents={'document:saved':{id:string;revision:number};'selection:changed':{start:number;end:number};'sync:failed':{id:string;message:string};'document:closed':{id:string}};
```

## 2. 由事件映射关联名称与载荷

泛型 K extends keyof E 表示一个确定的事件名，对应载荷类型为 E[K]。监听器签名和 emit 都使用同一关联，订阅 document:saved 时自然得到 revision 字段。不要把事件载荷统一声明为所有事件的联合类型，否则每个处理器都要重新判断类型。

```html
<div>
  <section><h3>保存记录</h3><dl><dt>文档 ID</dt><dd data-doc-id></dd><dt>版本</dt><dd data-revision></dd></dl></section>
</div>
```

```typescript
type Handler<T>=(payload:T)=>void;
type Unsubscribe=()=>void;
```

## 3. 通过映射类型管理不同事件的监听器集合

内部结构可以是按 E 的键建立的映射，每个集合持有对应载荷类型的函数。Set 可防止同一函数引用被重复添加，但两次注册相同函数究竟是否算独立订阅，需要明确语义。本例每次 on 创建独立 wrapper，返回的取消函数只删除该次订阅。

```html
<div>
  <section><h3>事件订阅</h3><output data-listener-count></output><button type="button" data-detach>停止监听</button></section>
</div>
```

```typescript
function createBus<E extends object>(onError:(error:unknown)=>void=console.error){
  const handlers:{[K in keyof E]?:Set<Handler<E[K]>>}=Object.create(null);
  return {
    on<K extends keyof E>(name:K,handler:Handler<E[K]>):Unsubscribe{
      const set=handlers[name]??(handlers[name]=new Set());
      const wrapper:Handler<E[K]>=value=>handler(value);set.add(wrapper);
      return ()=>{set.delete(wrapper);if(set.size===0&&handlers[name]===set)delete handlers[name];};
    },
    emit<K extends keyof E>(name:K,value:E[K]){
      for(const handler of [...(handlers[name]??[])]){
        try{handler(value);}catch(error){onError(error);}
      }
    }
  };
}
```

## 4. 解释分发过程中订阅变化的规则

直接遍历 Set 时，在回调内新增监听器可能影响当前分发。这里先复制监听器集合，因此本次分发使用开始时的快照：后来新增的监听器下一次才收到消息，分发中被取消的监听器仍可能收到当前事件。若产品需要不同语义，应显式记录并测试，而不是依赖容器的偶然行为。

```html
<div>
  <section><button type="button" data-preview>打开预览</button><p data-event-order></p></section>
</div>
```

```typescript
const bus=createBus<EditorEvents>();
const off=bus.on('document:saved',event=>console.log(event.id,event.revision));
bus.emit('document:saved',{id:'draft-a',revision:2});off();
```

## 5. 处理同步异常与异步监听器的差异

本例 emit 是同步函数，try/catch 只能捕获监听器同步抛出的异常。TypeScript 允许返回 Promise 的函数赋给 void 回调，因此若监听器执行异步操作，它需要在内部捕获拒绝，或使用另一个显式 async 总线契约。不能声称同步事件已等待所有监听器完成。

```html
<div>
  <section role="alert"><p data-sync-error></p><button type="button" data-retry-sync>重新同步</button></section>
</div>
```

```typescript
bus.on('document:saved',event=>{
  void refreshPreview(event.id).catch(error=>console.error('预览更新失败',error));
});
```

## 6. 封装一次性订阅并处理重入

某些流程只需要监听下一次保存。一次性监听器应在调用用户处理器前取消自身，防止处理器触发同名事件时再次进入。同步总线可能发生递归分发，业务应避免循环事件链；必要时将命令与通知区分，或改为显式队列处理。

```html
<div>
  <section><h3>首次保存提示</h3><p role="status" data-first-save></p></section>
</div>
```

```typescript
function onceSaved(handler:Handler<EditorEvents['document:saved']>){
  const unsubscribe=bus.on('document:saved',payload=>{unsubscribe();handler(payload);});return unsubscribe;
}
```

## 7. 组件挂载与销毁成对注册

每次打开预览面板时建立订阅，关闭或路由离开时调用取消函数。不要通过创建另一个匿名函数尝试删除原监听器，因为函数引用不同。将多个取消函数聚合为 disposer，使组件生命周期与订阅所有权一致。重复调用 disposer 应是安全的。

```html
<div>
  <section data-preview-panel><h3>文档预览</h3><output data-preview-revision></output><button type="button" data-close>关闭</button></section>
</div>
```

```typescript
function bindPreview(node:HTMLElement):Unsubscribe{
  const saved=bus.on('document:saved',e=>{node.textContent=`版本 ${e.revision}`;});
  const closed=bus.on('document:closed',()=>{node.textContent='文档已关闭';});
  return ()=>{saved();closed();};
}
```

## 8. 避免通过事件载荷共享可变内部对象

同步监听器依次收到同一对象引用；某个处理器修改 payload 可能影响后续监听器。事件契约可使用 Readonly 类型表达不应修改的意图，并只传递必要身份和版本。对于复杂对象，需要明确复制或冻结策略。外部跨窗口消息还需在运行时验证载荷。

```html
<div>
  <section><h3>选区信息</h3><output data-selection-start></output><output data-selection-end></output></section>
</div>
```

```typescript
type Selection=Readonly<{start:number;end:number}>;
function selectionPayload(start:number,end:number):Selection{if(start<0||end<start)throw new Error('选区无效');return {start,end};}
```

## 9. 测试错误类型、释放和分发顺序

使用 @ts-expect-error 验证未知事件及错误载荷被拒绝。运行时测试订阅两次同一函数、分别取消、在回调内新增监听器，以及一个监听器抛错后另一个仍执行。下面检查取消后不再收到后续事件。若错误处理函数自身可能抛出，应为其定义独立策略。

```html
<div>
  <section><h3>事件总线验收</h3><ol><li>载荷类型正确</li><li>取消后不再接收</li><li>单个监听器错误不破坏其他模块</li></ol></section>
</div>
```

```typescript
const seen:number[]=[];const stop=bus.on('document:saved',v=>seen.push(v.revision));
bus.emit('document:saved',{id:'a',revision:1});stop();bus.emit('document:saved',{id:'a',revision:2});
console.assert(seen.length===1&&seen[0]===1);
// @ts-expect-error revision 必须为 number
bus.emit('document:saved',{id:'a',revision:'2'});
```

## 10. 总线不替代状态服务和命令接口

需要请求结果的操作更适合直接调用返回 Promise 的业务服务，而不是通过多个事件猜测成功状态。事件总线适合局部通知与独立模块协作；状态快照、恢复、持久化及网络重试需要其他机制。类型关联、明确的分发语义与订阅生命周期是可维护事件总线的三个核心条件。

```html
<div>
  <section><h3>工作区状态</h3><output data-document-version></output><p>当前版本由文档服务提供。</p></section>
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

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<!-- publisher:github-format=3 -->
