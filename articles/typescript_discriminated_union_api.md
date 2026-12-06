# TypeScript 请求状态判别联合实战：空结果、后台刷新与穷尽检查

一个查询面板可能同时拥有 loading、error、data 和 refreshing 四个字段。独立布尔变量允许出现 loading=false、error=true、data=undefined 却没有错误文字等无法解释的组合。本文以只读记录查询为例，设计可表达首次加载、刷新旧数据、成功空列表与失败恢复的类型，不把类型系统当成运行时校验器。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 列出界面允许的业务状态

请求尚未发出与成功返回零条记录是不同状态。刷新时可以保留上一份可用数据，而首次请求没有旧数据。错误状态则需要错误原因，是否保留旧数据取决于业务。先写下这些合法组合，再决定类型，不要从界面上的几个布尔变量反向拼出状态机。

```html
<div>
  <section><h2>查询记录</h2><button type="button" data-load>开始查询</button><p role="status" data-state>尚未查询</p></section>
</div>
```

```typescript
type Item={id:string;title:string};
type QueryState<T>=
  |{kind:'idle'}
  |{kind:'loading';previous?:T}
  |{kind:'ready';data:T}
  |{kind:'failed';message:string;previous?:T};
```

## 2. 用共同的字面量属性缩小类型

kind 在每个分支中拥有不同字面量类型。判断 kind 后，TypeScript 能推断该分支允许读取的字段；在 idle 中直接访问 data 会得到编译错误。不要把所有分支字段标成可选来消除错误，这样会重新引入最初的不合法状态组合。

```html
<div>
  <section><p data-count>记录总数</p><ol data-results></ol></section>
</div>
```

```typescript
function visibleData<T>(state:QueryState<T>):T|undefined{
  switch(state.kind){case 'ready':return state.data;case 'loading':case 'failed':return state.previous;case 'idle':return undefined;}
}
```

## 3. 将空列表作为成功结果处理

`[]` 是有效数据，不应因为长度为零而将状态重新设为 idle 或 failed。首次成功空结果可以提示没有匹配记录，刷新空结果则应替换上一份数据。如果把 data.length 当成是否加载成功的判断，会导致空结果被持续重复加载。

```html
<div>
  <section><p role="status" data-empty>没有匹配的记录</p><button type="button" data-change-filter>调整筛选条件</button></section>
</div>
```

```typescript
function readyText(items:readonly Item[]):string{return items.length?`找到 ${items.length} 条记录`:'没有匹配记录';}
```

## 4. 利用 never 检测新增状态遗漏

switch 的 default 分支可把 state 传给要求 never 的函数。日后增加权限失败或离线状态时，如果未同步修改渲染函数，编译器会报错。它是类型穷尽检查，不意味着网络返回的数据已合法；外部未知数据仍需单独解析。

```html
<div>
  <output data-query-description aria-live="polite"></output>
</div>
```

```typescript
function unreachable(value:never):never{throw new Error(`未处理状态：${JSON.stringify(value)}`);}
function describe(state:QueryState<Item[]>):string{
  switch(state.kind){
    case 'idle':return '尚未查询';
    case 'loading':return state.previous===undefined?'加载中':'正在刷新旧数据';
    case 'ready':return readyText(state.data);
    case 'failed':return state.message;
    default:return unreachable(state);
  }
}
```

## 5. 在运行时边界解析未知响应

fetch.json 的返回不能因为类型声明而变得可信。为记录接口建立解析函数，检查对象、数组及各字段类型。这里对每条数据生成新的业务对象，使后续代码不依赖额外未知字段。验证失败进入请求失败状态，而不是通过 as Item[] 强制跳过检查。

```html
<div>
  <section role="alert"><p data-schema-error></p><button type="button" data-retry>重新获取记录</button></section>
</div>
```

```typescript
function parseItems(value:unknown):Item[]{
  if(!Array.isArray(value))throw new Error('记录必须为数组');
  return value.map(item=>{
    if(!item||typeof item!=='object'||typeof item.id!=='string'||typeof item.title!=='string')throw new Error('记录格式无效');
    return {id:item.id,title:item.title};
  });
}
```

## 6. 状态类型与请求身份需要同时存在

判别联合消除静态非法组合，但并不保证异步事件顺序正确。两个请求可能先后返回，旧请求结果覆盖新请求仍然是一个合法的 ready 类型。因此控制器需要独立的请求身份，最终写入前确认身份。刷新同一查询可以保留旧数据，查询范围改变则不保留。

```html
<div>
  <label>查询范围<select data-scope><option>当前项目</option><option>全部项目</option></select></label><p role="status" data-refreshing></p>
</div>
```

```typescript
function createQuery<T>(load:(key:string,signal:AbortSignal)=>Promise<T>,publish:(s:QueryState<T>)=>void){
  let state:QueryState<T>={kind:'idle'},active:AbortController|undefined,lastKey:string|undefined;
  function set(next:QueryState<T>){state=next;publish(next);}
  return {
    async run(key:string){
      active?.abort();const controller=active=new AbortController();
      const previous=lastKey===key?visibleData(state):undefined;lastKey=key;
      set(previous===undefined?{kind:'loading'}:{kind:'loading',previous});
      try{const data=await load(key,controller.signal);if(active===controller&&!controller.signal.aborted)set({kind:'ready',data});}
      catch{if(active===controller&&!controller.signal.aborted)set(previous===undefined?{kind:'failed',message:'读取失败'}:{kind:'failed',message:'刷新失败，显示旧数据',previous});}
      finally{if(active===controller)active=undefined;}
    },
    reset(){active?.abort();active=undefined;lastKey=undefined;set({kind:'idle'});}
  };
}
```

## 7. 视图根据状态派生操作能力

loading 状态可显示进度并提供取消操作；failed 状态提供重试，ready 状态展示数据。不要单独保存 canRetry、hasResults 等可从 state 计算的变量。后台刷新保留数据时应明确标识旧快照，不能让用户误以为其已与服务器同步。

```html
<div>
  <section><button type="button" data-retry hidden>重试</button><button type="button" data-cancel hidden>取消查询</button><p data-stale></p></section>
</div>
```

```typescript
function actions<T>(state:QueryState<T>){return {canRetry:state.kind==='failed',canCancel:state.kind==='loading',hasData:visibleData(state)!==undefined};}
```

## 8. 区分可重试错误与需要业务处理的失败

并非所有失败都应该立即自动重试。权限错误需要恢复会话，格式错误需要检查接口，网络错误可能适合用户重试。复杂应用可把 failed 的错误字段进一步设计成判别联合，使界面根据错误类别选择动作。不要直接把任意 Error 对象及服务端内部细节展示给用户。

```html
<div>
  <section role="alert"><p data-request-error></p><button type="button" data-reconnect>恢复连接</button></section>
</div>
```

```typescript
type Failure={type:'network'}|{type:'unauthorized'}|{type:'invalid-response'};
function nextAction(error:Failure){return error.type==='unauthorized'?'login':error.type==='network'?'retry':'report';}
```

## 9. 同时测试静态约束和异步行为

使用 tsc --noEmit 检查不合法状态赋值，配合带 @ts-expect-error 的负面用例防止类型退化。运行时测试用延迟 Promise 模拟乱序、失败保留旧数据及成功空数组。测试状态机应断言具体 kind 及该分支的字段，而不是只看页面有没有 loading 文字。

```html
<div>
  <section><h3>查询状态验收</h3><ol><li>空结果仍是成功</li><li>旧请求不得覆盖新结果</li><li>刷新失败保留旧快照</li></ol></section>
</div>
```

```typescript
const empty:QueryState<Item[]>={kind:'ready',data:[]};
console.assert(visibleData(empty)?.length===0);
// @ts-expect-error ready 分支必须携带 data
const invalid:QueryState<Item[]>={kind:'ready'};
```

## 10. 保持类型模型与业务生命周期一致

不同请求可能有完全不同的状态集合，例如上传任务需要处理传输、服务端解析和取消确认，不宜强行复用只有四种状态的查询模型。判别联合适合表达互斥状态；并行的独立业务状态可以组合多个小模型。类型约束、运行时解析和异步身份保护各自解决不同问题。

```html
<div>
  <section><h3>当前查询</h3><output data-description></output><button type="button" data-reset>重置查询</button></section>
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

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<!-- publisher:github-format=3 -->
