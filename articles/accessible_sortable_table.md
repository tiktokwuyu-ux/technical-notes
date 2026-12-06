# HTML 可访问数据表排序：原始数据、aria-sort 与键盘交互

订单列表的排序功能不能只表现为表头上的箭头。排序后的实际数据、当前排序字段、排序方向和键盘焦点都需要一致。本文使用原生 table 与 button 实现可排序订单表，区分金额的数值比较、编号的自然排序、空值策略和服务端分页排序。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 保留原生表格语义

表格数据适合使用 table、thead、tbody 与 th。列标题使用 scope=col，排序操作嵌入按钮，而不是把整个 th 当成不可聚焦的点击区域。caption 解释表格内容和排序能力。只有需要复杂单元格导航的组件才考虑独立 grid 交互模式，不应为了排序丢弃原生语义。

```html
<div>
  <table><caption>订单记录，点击列标题排序</caption><thead><tr><th scope="col"><button type="button" data-sort="number">订单编号</button></th><th scope="col"><button type="button" data-sort="amount">金额</button></th></tr></thead><tbody></tbody></table>
</div>
```

## 2. 将业务原值与展示字符串分开

金额显示可以带货币符号、千分位和两位小数，但排序必须使用整数分或其他精确的业务值。订单编号是字符串，不应强行转成 Number，否则前导零会消失。状态需要明确业务顺序，不能让翻译后的中文标签决定优先级。

```html
<div>
  <section><h3>订单明细</h3><dl><dt>订单号</dt><dd>00017</dd><dt>金额</dt><dd>¥1,205.00</dd></dl></section>
</div>
```

```typescript
type Order={id:string;number:string;amountCents:number|null;state:'pending'|'paid'|'closed'};
const ranks:Record<Order['state'],number>={pending:0,paid:1,closed:2};
```

## 3. 定义空值与相等项的比较行为

空金额与零金额不同；Number(null) 会得到 0，因此不能无条件转换缺失字段。比较器先处理 null，再按方向比较真实金额。下例使空值在升序和降序都排在末尾；相等项按稳定 ID 决定顺序，使服务端分页和重复刷新具有更明确的行为。

```html
<div>
  <table><caption>金额为空的订单排在最后</caption><tbody><tr><td>待确认</td><td>—</td></tr></tbody></table>
</div>
```

```javascript
function compareAmount(a,b,direction){
  if(a.amountCents===null||b.amountCents===null){
    if(a.amountCents===b.amountCents)return 0;
    return a.amountCents===null?1:-1;
  }
  return direction*(a.amountCents-b.amountCents);
}
```

## 4. 使用 Intl.Collator 比较编号

普通字符串比较会把 A10 排在 A2 前面。对于需要自然排序的编号或文件名，可使用 Intl.Collator 的 numeric 选项。比较规则受 locale 影响，应当使用明确的语言配置；如果编号具有固定协议意义，改用与服务端一致的专用比较器，不能假设自然排序永远符合业务。

```html
<div>
  <section><h3>编号顺序</h3><ol><li>A2</li><li>A10</li><li>B1</li></ol></section>
</div>
```

```javascript
const numberCollator=new Intl.Collator('zh-CN',{numeric:true,sensitivity:'variant'});
function compareOrder(a,b,key,direction){
  let result;
  if(key==='amount')result=compareAmount(a,b,direction);
  else if(key==='number')result=direction*numberCollator.compare(a.number,b.number);
  else result=direction*(ranks[a.state]-ranks[b.state]);
  return result||numberCollator.compare(a.id,b.id);
}
```

## 5. 维护唯一的排序状态并更新 aria-sort

当前排序字段和方向由数据层维护。aria-sort 应放在正在排序的 th 上，其他列移除该属性。不要在所有列都标 ascending，也不要只修改按钮显示而忘记重新排序数据。切换到新列时设置该列约定的初始方向。

```html
<div>
  <table><thead><tr><th scope="col" aria-sort="ascending"><button data-sort="number" type="button">编号</button></th><th scope="col"><button data-sort="amount" type="button">金额</button></th><th scope="col"><button data-sort="state" type="button">状态</button></th></tr></thead><tbody></tbody></table>
</div>
```

```javascript
function applySortHeaders(table,key,direction){
  for(const th of table.querySelectorAll('thead th')){
    if(th.querySelector('[data-sort]')?.dataset.sort===key)th.setAttribute('aria-sort',direction===1?'ascending':'descending');
    else th.removeAttribute('aria-sort');
  }
}
```

## 6. 只重新生成表体以保持表头焦点

点击排序后如果替换整个表格，当前按钮可能被移除，键盘焦点就会丢失。对于简单只读表格可以保持 thead 不变，只重新渲染 tbody。若每行包含输入框等交互元素，则应按稳定 ID 移动已有节点或由框架进行带 key 的更新，避免丢失编辑状态。

```html
<div>
  <table id="orders"><caption>订单金额与状态</caption><thead><tr><th><button data-sort="number">编号</button></th><th><button data-sort="amount">金额</button></th><th><button data-sort="state">状态</button></th></tr></thead><tbody></tbody></table>
</div>
```

```javascript
function bindOrders(table,orders,report){
  let key='number',direction=1;
  const currency=new Intl.NumberFormat('zh-CN',{style:'currency',currency:'CNY'});
  function render(){
    const fragment=document.createDocumentFragment();
    for(const row of [...orders].sort((a,b)=>compareOrder(a,b,key,direction))){
      const tr=document.createElement('tr');tr.dataset.id=row.id;
      for(const value of [row.number,row.amountCents===null?'—':currency.format(row.amountCents/100),row.state]){
        const td=document.createElement('td');td.textContent=value;tr.append(td);
      }
      fragment.append(tr);
    }
    table.tBodies[0].replaceChildren(fragment);applySortHeaders(table,key,direction);
    report(`${orders.length} 条记录已排序`);
  }
  function click(event){
    if(!(event.target instanceof Element))return;
    const button=event.target.closest('button[data-sort]');
    if(!button||!table.tHead.contains(button))return;
    const next=button.dataset.sort;if(!['number','amount','state'].includes(next))return;
    direction=key===next?-direction:1;key=next;render();
  }
  table.tHead.addEventListener('click',click);render();
  return ()=>table.tHead.removeEventListener('click',click);
}
```

## 7. 对排序结果提供简洁反馈

表头的 aria-sort 已表达方向，不需要每行都设置 live region。异步排序可在现有状态节点中提示结果数量和是否正在加载。原生按钮自带 Enter 与 Space 激活行为，不必同时为点击和键盘事件重复调用同一个排序操作。

```html
<div>
  <p role="status" data-sort-status></p><button type="button" data-refresh>重新读取订单</button>
</div>
```

```javascript
const cleanup=bindOrders(table,orders,text=>document.querySelector('[data-sort-status]').textContent=text);
```

## 8. 服务端分页时不能仅排序当前页

如果页面只加载 20 条记录，在浏览器内排序只能改变当前页内部顺序，不能得到全库最大的 20 个订单。服务端分页接口需要接受 sort 和 direction，并按同一规则重新生成游标。改变排序时清空旧游标并重新查询，禁止旧请求覆盖新排序。

```html
<div>
  <section><p data-server-sort>按全部订单金额排序</p><button type="button" data-next>下一页</button></section>
</div>
```

```javascript
function orderQuery(key,direction,cursor){
  const params=new URLSearchParams({sort:key,direction:direction===1?'asc':'desc'});
  if(cursor)params.set('cursor',cursor);return params;
}
```

## 9. 测试比较器和键盘焦点

比较器测试应覆盖 null、零、负数、相等金额、带前导零编号和不同状态。浏览器测试使用键盘聚焦表头按钮后触发两次排序，断言焦点仍在同一按钮，aria-sort 在 ascending 与 descending 之间切换。服务端模式另测切换列后旧分页不再追加。

```html
<div>
  <section><h3>表格验收</h3><ol><li>金额顺序正确</li><li>当前排序列唯一</li><li>键盘焦点保持</li></ol></section>
</div>
```

```javascript
console.assert(compareAmount({amountCents:null},{amountCents:0},-1)>0);
console.assert(numberCollator.compare('A2','A10')<0);
```

## 10. 选择与数据规模匹配的表格策略

少量已完整加载的记录适合客户端排序；大规模分页、共享排序或必须保证全量一致时应使用服务端排序。需要编辑的表格还要保留行身份和焦点，不能机械地替换表体。排序组件的可靠性取决于业务比较规则与可访问状态的一致性，而不只是按钮是否能改变顺序。

```html
<div>
  <section><output data-total-orders></output><p>当前排序适用于已完整加载的数据集。</p></section>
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

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<!-- publisher:github-format=3 -->
