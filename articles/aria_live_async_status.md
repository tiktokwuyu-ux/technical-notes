# 批量任务进度如何避免重复播报：ARIA live region、任务状态与节流

批量导入或文件扫描通常会同时更新数十项任务。若每行都设置 aria-live，屏幕阅读器可能收到大量互相覆盖的状态变化。本文设计一个导入队列，将任务明细、可访问的进度和整体播报分开，覆盖状态转换、重复事件、短时更新合并及错误处理。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 区分可见明细与需要主动通知的事件

任务列表可以让用户主动逐行阅读，不必每行成为 live region。真正需要主动通知的是用户触发的操作开始、阶段完成、失败或需要干预。先在页面建立一个稳定的状态区域，再改变其文本；动态插入整个 live region 并同时赋值不一定会被辅助技术识别。

```html
<div>
  <section><h2>导入队列</h2><ol data-job-list></ol><p role="status" data-announcement></p></section>
</div>
```

## 2. 为队列任务建立明确状态

queued、running、done、failed 表示不同阶段。状态应由任务服务提供，不根据动画或计时器推测。每项任务有稳定身份，重复收到同一终态时不重新增加完成计数。重试创建新的尝试 ID，旧尝试的消息不能覆盖新尝试。

```html
<div>
  <li data-job="task-a"><span>客户资料</span><output data-job-state>等待处理</output></li>
</div>
```

```typescript
type Phase='queued'|'running'|'done'|'failed';
type Job={id:string;attempt:string;phase:Phase;message?:string};
```

## 3. 按任务快照计算统计而不是累加事件

网络可能重复发送任务完成事件。如果每收到一次 done 就 doneCount++，会产生完成数超过总数的问题。应先更新 Map 中对应任务，再从当前快照计算统计。状态变更只有在尝试身份相同且转移合法时才应用。对于大队列可维护增量统计，但必须验证幂等性。

```html
<div>
  <dl><dt>已完成</dt><dd data-done></dd><dt>失败</dt><dd data-failed></dd><dt>剩余</dt><dd data-remaining></dd></dl>
</div>
```

```javascript
function summarize(jobs){
  let done=0,failed=0,running=0;
  for(const job of jobs.values()){
    if(job.phase==='done')done++;
    else if(job.phase==='failed')failed++;
    else if(job.phase==='running')running++;
  }
  return {total:jobs.size,done,failed,running,remaining:jobs.size-done-failed};
}
```

## 4. 使用 progress 表达已知总量

原生 progress 能表达确定进度，value 是当前完成数，max 是任务总数。总数未知时移除 value，呈现不确定进度；不要把未知阶段伪造为固定百分比。如果终态包含失败项，进度可表达“已处理”数量，但标题必须说明它不是成功率。

```html
<div>
  <label>已处理任务<progress data-progress max="10" value="0"></progress></label><p data-count></p>
</div>
```

```javascript
function renderProgress(progress,summary){
  if(summary.total===0){progress.removeAttribute('value');return;}
  progress.max=summary.total;progress.value=summary.done+summary.failed;
}
```

## 5. 合并短时间内连续更新的通知

普通进度通知适合 polite，避免打断正在阅读的内容。不要使用永不结束的纯 trailing debounce，否则持续事件会使播报一直延后。下面在首条变化后启动一次计时，窗口结束时读取最新统计；全部任务完成时立即刷新最终状态，并清理旧计时器。

```html
<div>
  <section><p role="status" data-announcement></p><output data-queue-detail></output></section>
</div>
```

```javascript
function createAnnouncer(node,jobs,interval=800){
  let timer=null,last='';
  function flush(){
    if(timer!==null)clearTimeout(timer);timer=null;
    const {total,done,failed,remaining}=summarize(jobs);
    const text=`共 ${total} 项，完成 ${done} 项，失败 ${failed} 项，剩余 ${remaining} 项`;
    if(text!==last){node.textContent=text;last=text;}
  }
  return {update(){if(summarize(jobs).remaining===0)flush();else if(timer===null)timer=setTimeout(flush,interval);},
    dispose(){if(timer!==null)clearTimeout(timer);timer=null;}};
}
```

## 6. 阻止过期状态和重复终态覆盖任务

服务端应为每个任务尝试定义有效状态转换。以下转移表允许等待直接失败或完成，也允许执行中完成或失败；终态不再变更。若服务端支持其他协议，应以其实际规则为准。界面在重试时显式替换 attempt，再接受该尝试的事件。

```html
<div>
  <section><h3>失败任务</h3><p data-error-detail></p><button type="button" data-retry>重新处理</button></section>
</div>
```

```javascript
const transitions={queued:new Set(['running','done','failed']),running:new Set(['done','failed']),done:new Set(),failed:new Set()};
function applyJobEvent(jobs,event){
  const old=jobs.get(event.id);
  if(!old||old.attempt!==event.attempt||!transitions[old.phase].has(event.phase))return false;
  jobs.set(event.id,{...old,phase:event.phase,message:event.message});return true;
}
```

## 7. 将普通失败与立即需要处理的错误分离

单项任务失败可以进入聚合播报，并让用户在明细中查看具体原因。整个会话失效、导入权限被撤销等需要立即干预的错误，可在单独的 role=alert 区域说明恢复动作。不要把每个网络进度都标为 assertive，避免持续打断辅助技术输出。

```html
<div>
  <section role="alert"><p data-critical-error></p><button type="button" data-reauth>恢复会话</button></section>
</div>
```

```javascript
function reportCritical(node,message){node.textContent=message;}
```

## 8. 组合服务事件和界面更新

事件处理函数先修改任务快照，再更新对应行与统计，最后调度播报。行定位可由创建列表时的 Map 保存，而不是每次扫描全部 DOM。错误文字以 textContent 插入，避免服务端错误描述被解释成 HTML。多个任务重试时仍使用稳定行身份。

```html
<div>
  <ol data-jobs><li data-job="task-1"><span>文件 A</span><span data-state>等待</span></li></ol><progress data-progress></progress><p role="status" data-announcement></p>
</div>
```

```javascript
function bindQueue(jobs,rows,progress,announcement,subscribe){
  const announcer=createAnnouncer(announcement,jobs);
  const labels={queued:'等待',running:'处理中',done:'完成',failed:'失败'};
  const unsubscribe=subscribe(event=>{
    if(!applyJobEvent(jobs,event))return;
    const row=rows.get(event.id);if(row)row.querySelector('[data-state]').textContent=labels[event.phase];
    renderProgress(progress,summarize(jobs));announcer.update();
  });
  renderProgress(progress,summarize(jobs));
  return ()=>{unsubscribe();announcer.dispose();};
}
```

## 9. 测试播报频率与实际可访问体验

单元测试使用假的计时器触发多次更新，检查一个时间窗口只产生一次聚合文字；测试重复 done 不增加完成数，全部结束能刷新最终结果。浏览器自动化只能检查 DOM 和可访问属性，不能替代屏幕阅读器实际体验。人工测试应在键盘操作、正在阅读及切换焦点时听取通知行为。

```html
<div>
  <section><h3>队列验收</h3><ol><li>每项状态可独立阅读</li><li>重复事件不重复计数</li><li>最终结果及时通知</li></ol></section>
</div>
```

```javascript
const testJobs=new Map([['a',{id:'a',attempt:'1',phase:'running'}]]);
console.assert(applyJobEvent(testJobs,{id:'a',attempt:'1',phase:'done'}));
console.assert(!applyJobEvent(testJobs,{id:'a',attempt:'1',phase:'done'}));
console.assert(summarize(testJobs).done===1);
```

## 10. 页面退出与后台任务的职责边界

页面卸载应取消订阅、停止播报计时器，不代表后台导入任务已经终止。重新打开任务页时先读取服务端当前快照，再建立事件订阅。如果快照与订阅之间可能丢失消息，需要服务端提供版本或恢复游标。可访问性不是额外添加几个属性，而是让真实业务状态以可控方式被用户感知。

```html
<div>
  <section><h3>导入结果</h3><button type="button" data-view-history>查看任务历史</button><p>关闭此页面不会自动取消后台任务。</p></section>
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

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<!-- publisher:github-format=3 -->
