# TypeScript 泛型表格列配置：keyof、字段格式化与排序类型关联

一个管理后台可能拥有几十张数据表。如果列配置使用任意字符串 key 和 `(value:any)=>string`，数量列被错误当作日期列时，问题会延迟到运行时。本文实现通用只读表格列模型，利用泛型把字段名、字段类型、格式化函数和比较器关联，并支持计算列与缺失值。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 从业务行模型出发定义字段

表格渲染需要明确数据形状。这里订单行包含字符串编号、整数金额、Date 对象和可空备注。API 的 ISO 字符串应先转换为合法 Date；类型声明本身不会转换数据。不要为通用表格要求每个字段都变成字符串，否则排序与计算会失去业务语义。

```html
<div>
  <table><caption>订单预览</caption><thead><tr><th>编号</th><th>金额</th><th>日期</th></tr></thead><tbody></tbody></table>
</div>
```

```typescript
type Order={id:string;number:string;amountCents:number;createdAt:Date;note:string|null};
```

## 2. 为什么 keyof T 还不够

直接把 key 定义为 keyof T，再把 format 的参数写成 T[keyof T]，会得到所有字段值的联合类型。这样每个格式化函数都需要手动判断 string、number 或 Date。应引入独立泛型 K extends keyof T，并令格式化函数参数为 T[K]，使选定字段决定参数类型。

```html
<div>
  <section><h3>列定义</h3><dl><dt>金额</dt><dd>整数分转换为货币显示</dd></dl></section>
</div>
```

```typescript
type FieldSpec<T,K extends keyof T>={key:K;title:string;format:(value:T[K],row:T)=>string};
```

## 3. 将关联关系封装在列工厂内部

不同列对应不同 K，直接在数组中维护泛型 K 的关联不方便。可以在创建列时检查字段与格式化函数，然后返回只接受整行 T 的 cell 函数。表格渲染器不再需要知道具体 K，只调用 cell(row)，把类型相关的处理封装在闭包内。

```html
<div>
  <section><h3>金额列</h3><output data-amount>¥0.00</output></section>
</div>
```

```typescript
type Column<T>={id:string;title:string;cell:(row:T)=>string;compare?:(a:T,b:T)=>number};
function columnsFor<T>(){
  return function field<K extends keyof T>(key:K,title:string,format:(value:T[K],row:T)=>string,compare?:(a:T[K],b:T[K])=>number):Column<T>{
    return {id:String(key),title,cell:row=>format(row[key],row),...(compare?{compare:(a:T,b:T)=>compare(a[key],b[key])}:{})};
  };
}
```

## 4. 对可空字段显式处理缺失值

note 的类型为 string|null，格式化函数必须处理 null。不要默认所有可空数据都显示空字符串，因为空字符串可能有独立含义。金额、编号、日期各自使用合适的格式化方式。比较器不应从格式化结果反向解析值，例如把带货币符号的字符串转换回金额。

```html
<div>
  <table><thead><tr><th>备注</th><th>金额</th></tr></thead><tbody><tr><td>未填写</td><td>¥0.00</td></tr></tbody></table>
</div>
```

```typescript
const col=columnsFor<Order>();
const money=new Intl.NumberFormat('zh-CN',{style:'currency',currency:'CNY'});
const columns=[
  col('number','订单号',v=>v,(a,b)=>a.localeCompare(b,'zh-CN',{numeric:true})),
  col('amountCents','金额',v=>money.format(v/100),(a,b)=>a-b),
  col('createdAt','日期',v=>v.toISOString(),(a,b)=>a.getTime()-b.getTime()),
  col('note','备注',v=>v??'未填写')
];
```

## 5. 支持不直接对应字段的计算列

有些列基于多个字段，例如订单详情摘要。计算列应直接接收整行对象，不伪造一个并不存在的 key。操作列如果需要返回 DOM 节点，应另设 nodeRenderer 或框架组件接口，而不是让所有文本格式化函数返回任意 HTML 字符串。

```html
<div>
  <section><h3>订单摘要</h3><output data-order-summary></output></section>
</div>
```

```typescript
const summary:Column<Order>={id:'summary',title:'摘要',cell:row=>`${row.number} · ${money.format(row.amountCents/100)}`};
```

## 6. 建立与业务类型无关的渲染函数

渲染器接收 readonly T[] 与 readonly Column<T>[]。它不关心订单字段类型，也不应修改原始数组。创建表头时使用列 title，创建数据单元格时调用 cell。默认使用 textContent，避免接口数据或格式化结果被浏览器解释成可执行 HTML。

```html
<div>
  <table id="generic-table"><caption>订单数据</caption><thead><tr></tr></thead><tbody></tbody></table>
</div>
```

```typescript
function renderTable<T>(table:HTMLTableElement,rows:readonly T[],columns:readonly Column<T>[]){
  const head=table.tHead?.rows[0],body=table.tBodies[0];if(!head||!body)throw new Error('缺少表头或表体');
  const headers=columns.map(column=>{const th=document.createElement('th');th.scope='col';th.textContent=column.title;return th;});
  head.replaceChildren(...headers);
  const fragment=document.createDocumentFragment();
  for(const row of rows){const tr=document.createElement('tr');for(const column of columns){const td=document.createElement('td');td.textContent=column.cell(row);tr.append(td);}fragment.append(tr);}
  body.replaceChildren(fragment);
}
```

## 7. 由列比较器决定是否支持排序

不是每个列都具有合理的排序语义。只有声明 compare 的列才显示排序入口；无比较器的备注或操作列不应通过 String(row) 猜测规则。排序函数复制原始列表，并检查目标列 ID 是否存在。服务端分页排序仍需映射到服务端允许字段。

```html
<div>
  <button type="button" data-column="amountCents">按金额排序</button><output data-sort-order></output>
</div>
```

```typescript
function sortRows<T>(rows:readonly T[],columns:readonly Column<T>[],id:string,direction:1|-1):T[]{
  const compare=columns.find(column=>column.id===id)?.compare;
  return compare?[...rows].sort((a,b)=>direction*compare(a,b)):[...rows];
}
```

## 8. 将用户列偏好限制在允许集合中

用户可能通过配置隐藏某些列或调整顺序。持久化内容只是列 ID 数组，读取后应过滤不存在的 ID、去重，再映射到当前定义。不要从存储中恢复任意函数字符串或执行动态代码。新版本新增列是否默认显示，应由产品规则决定。

```html
<div>
  <fieldset><legend>选择显示列</legend><label><input type="checkbox" value="amountCents" checked>金额</label><label><input type="checkbox" value="note">备注</label></fieldset>
</div>
```

```typescript
function selectColumns<T>(columns:readonly Column<T>[],ids:readonly string[]){
  const byId=new Map(columns.map(column=>[column.id,column]));
  return [...new Set(ids)].flatMap(id=>{const column=byId.get(id);return column?[column]:[];});
}
```

## 9. 用编译失败验证字段类型关联

负面类型测试用于验证错误的 key 或格式化函数参数能否被拒绝。运行时还应测试空值、零金额、无效日期边界以及实际表格渲染。使用 tsconfig 的 strict 模式，配合 noEmit 检查。不能以成功编译证明接口响应、业务金额或日期解析一定正确。

```html
<div>
  <section><h3>表格类型验收</h3><ol><li>未知字段被拒绝</li><li>金额列参数推断为 number</li><li>可空字段需要处理</li></ol></section>
</div>
```

```typescript
// @ts-expect-error Order 没有 total 字段
col('total','总计',v=>String(v));
// @ts-expect-error 金额是 number 而非 Date
col('amountCents','金额',v=>v.toISOString());
```

## 10. 泛型负责约束接口而非吸收所有业务逻辑

通用表格应管理行渲染、列选择和通用交互；每张表的业务格式化、权限与查询仍由调用方提供。字段工厂能保留创建阶段的类型关联，又让运行时渲染模型保持简单。遇到需要编辑、合并单元格和复杂筛选的表格，可以扩展独立能力，而不是让一个 Column 类型无限增长。

```html
<div>
  <section><h3>订单表格</h3><table><thead><tr><th>订单号</th><th>金额</th><th>摘要</th></tr></thead><tbody></tbody></table></section>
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

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<!-- publisher:github-format=3 -->
