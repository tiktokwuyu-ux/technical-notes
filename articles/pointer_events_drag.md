# Pointer Events 拖拽排序实战：指针捕获、坐标换算与取消回滚

任务管理器需要用鼠标、触摸笔或触屏调整卡片顺序。如果仅依赖 mousemove，指针离开卡片后可能丢失事件；若拖动时直接修改持久化顺序，取消操作也会产生错误写入。本文以单列任务排序为例，将交互中的临时位置和已经提交的任务顺序分开，兼顾键盘替代操作。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 设计排序数据而非依赖元素位置

任务 ID 是稳定业务身份，数组顺序表达当前位置。DOM 中的位置只是一次渲染的结果，不能使用数组下标作为任务身份。每次拖动开始应记录当前顺序，提交前检查拖动对象和目标对象仍然存在；当外部更新了列表时，可以取消本次拖动重新开始。

```html
<div>
  <ol aria-label="待办任务"><li data-task="a"><button type="button" data-handle>调整任务 A</button></li><li data-task="b"><button type="button" data-handle>调整任务 B</button></li></ol>
</div>
```

```javascript
function moveBefore(ids, id, target) {
  if (id === target || !ids.includes(id) || (target !== null && !ids.includes(target))) return ids;
  const next = ids.filter(x => x !== id);
  next.splice(target === null ? next.length : next.indexOf(target), 0, id);
  return next;
}
```

## 2. 从 pointerdown 开始识别有效操作

只允许主指针和鼠标左键启动拖动，忽略第二根手指、右键和重复开始。按钮本身仍应可聚焦。指针捕获应绑定在整个交互过程中稳定存在的节点上，例如列表容器；如果捕获节点被移除，必须处理丢失捕获事件。

```html
<div>
  <section><h2>排序操作</h2><button type="button" data-handle data-task="a">拖动或使用键盘调整</button><output data-pointer-state></output></section>
</div>
```

```javascript
function canStart(event, active) {
  return active === null && event.isPrimary && event.button === 0;
}
```

## 3. 用视口坐标和节点矩形确定目标

clientY 与 getBoundingClientRect 返回的 top、bottom 使用相同的视口坐标系，不要额外加 window.scrollY。如果容器滚动，先前缓存的矩形就可能失效；在每次绘制前重新读取目标矩形，或在滚动及尺寸变化时使缓存失效。拖动本身不应反复写入布局再立即读取。

```html
<div>
  <ol data-task-list><li data-task="a">分析需求</li><li data-task="b">实现功能</li><li data-task="c">执行测试</li></ol>
</div>
```

```javascript
function findTarget(list, id, clientY) {
  const nodes = [...list.querySelectorAll(':scope > [data-task]')].filter(n => n.dataset.task !== id);
  return nodes.find(n => {const r = n.getBoundingClientRect(); return clientY < (r.top + r.bottom)/2;})?.dataset.task ?? null;
}
```

## 4. 指针捕获与交互状态的主体实现

捕获后，即使指针移动到列表外，后续事件仍会分发给捕获元素。不能通过 event.target 推断当前位置的卡片；应使用坐标计算。示例将拖动状态保存在闭包中，最终只在 pointerup 提交，通过依赖注入的 renderPreview 与 commit 接入实际业务。

```html
<div>
  <ol id="tasks"><li data-task="a"><button data-handle type="button">拖动 A</button></li><li data-task="b"><button data-handle type="button">拖动 B</button></li></ol>
</div>
```

```javascript
function bindDrag(list, {readOrder, renderPreview, commit, clearPreview}) {
  const life = new AbortController();
  let active = null;
  function finish(e, apply) {
    if (!active || e.pointerId !== active.pointer) return;
    const drag = active; active = null;
    if (list.hasPointerCapture(drag.pointer)) list.releasePointerCapture(drag.pointer);
    clearPreview();
    if (!apply) return;
    const current = readOrder();
    if (current.join('\0') !== drag.order.join('\0')) return;
    commit(moveBefore(current, drag.id, findTarget(list, drag.id, e.clientY)));
  }
  const opts = {signal: life.signal};
  list.addEventListener('pointerdown', e => {
    if (!canStart(e, active) || !(e.target instanceof Element)) return;
    const handle = e.target.closest('[data-handle]');
    const item = handle?.closest('[data-task]');
    if (!item || !list.contains(item)) return;
    list.setPointerCapture(e.pointerId);
    active = {pointer:e.pointerId,id:item.dataset.task,order:[...readOrder()]};
  }, opts);
  list.addEventListener('pointermove', e => {
    if (active?.pointer === e.pointerId) renderPreview(findTarget(list,active.id,e.clientY));
  }, opts);
  list.addEventListener('pointerup', e => finish(e,true), opts);
  for (const name of ['pointercancel','lostpointercapture']) list.addEventListener(name,e=>finish(e,false),opts);
  return () => { if(active) finish({pointerId:active.pointer},false); life.abort(); };
}
```

## 5. 将预览和最终提交分离

拖动中只更新目标提示，不必把任务写回服务端。预览若通过移动真实节点实现，重新计算目标时需要考虑节点已经移动，容易产生抖动。较简单的方法是独立显示目标位置，保持真实列表顺序直到结束；结束后根据稳定 ID 一次提交。

```html
<div>
  <section aria-label="拖动预览"><p data-drop-hint>将插入目标任务之前</p><output data-target-task></output></section>
</div>
```

```javascript
function showTarget(output, target, labels) {
  output.textContent = target === null ? '移动到末尾' : `移动到 ${labels.get(target) ?? target} 之前`;
}
```

## 6. 处理取消、捕获丢失和滚动手势

系统手势、应用切换和浏览器接管滚动都可能触发 pointercancel。此时清除预览，保留拖动前的业务顺序。移动端需要明确拖动区域与页面原生滚动的交互契约；如果不能保证指针序列持续，提供上下移动按钮比强制阻止浏览器手势更可靠。不要把 pointercancel 当成成功结束。

```html
<div>
  <section><output role="status" data-drag-result>未提交排序变化</output><button type="button" data-cancel>取消排序</button></section>
</div>
```

## 7. 为键盘用户提供相同业务操作

键盘替代操作不需要模拟 PointerEvent。将上移、下移与拖拽共用 moveBefore，按钮可按相邻位置禁用。重排时保留任务节点身份，重新聚焦原任务的操作按钮，避免焦点跳回页面顶部。

```html
<div>
  <li data-task="a"><span>任务 A</span><button type="button" data-move="up">上移</button><button type="button" data-move="down">下移</button></li>
</div>
```

```javascript
function stepOrder(ids,id,delta){
  const index=ids.indexOf(id), dest=index+delta;
  if(index<0||dest<0||dest>=ids.length)return ids;
  return moveBefore(ids,id,delta<0?ids[dest]:ids[dest+1]??null);
}
```

## 8. 服务端更新失败时的回滚边界

若用户松开指针后立即看到新顺序，这是乐观更新。提交应携带列表版本，服务端在版本不匹配时返回冲突，客户端重新读取权威顺序。不要简单用一次失败恢复整个旧数组，因为用户可能已执行下一次排序；可以在请求进行期间锁定排序，或为每次提交记录独立版本。

```html
<div>
  <section aria-label="保存顺序"><button type="button" data-retry hidden>重新保存</button><p role="alert" data-save-error></p></section>
</div>
```

```javascript
async function saveOrder(endpoint, ids, etag, signal){
  const response=await fetch(endpoint,{method:'PUT',headers:{'Content-Type':'application/json','If-Match':etag},body:JSON.stringify({ids}),signal});
  if(response.status===412)return {status:'conflict'};
  if(!response.ok)throw new Error(`保存失败 ${response.status}`);
  return {status:'saved',etag:response.headers.get('ETag')};
}
```

## 9. 测试顺序计算与取消场景

纯排序函数无需真实 DOM 即可测试。浏览器集成测试则应覆盖从列表内拖到外部、第二根手指、取消事件、滚动后重新定位、卸载后释放资源。通过真实触摸设备验证交互比只发送合成 pointermove 更能暴露浏览器滚动接管的问题。

```html
<div>
  <section><h3>交互验证</h3><ul><li>第一项下移</li><li>拖动到列表外后取消</li><li>服务端版本冲突</li></ul></section>
</div>
```

```javascript
console.assert(JSON.stringify(stepOrder(['a','b','c'],'a',1))==='["b","a","c"]');
console.assert(JSON.stringify(moveBefore(['a','b','c'],'b',null))==='["a","c","b"]');
```

## 10. 大型列表的渲染与生命周期

任务非常多时，逐帧读取全部矩形可能造成主线程压力。可以先按动画帧合并 pointermove，再根据列表可见区缩小候选范围；虚拟列表还要将逻辑索引与实际可见节点区分。卸载时清除预览并释放捕获，网络保存任务则由业务层决定是否继续。不要以拖拽是否流畅替代数据一致性检查。

```html
<div>
  <section aria-label="排序结果"><ol data-confirmed-order></ol><output role="status" data-confirmed-message></output></section>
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

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<!-- publisher:github-format=3 -->
