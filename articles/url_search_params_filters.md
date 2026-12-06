# URLSearchParams 管理后台筛选状态：多值参数、历史导航与可分享查询

订单后台的筛选条件如果只保存在组件内存中，刷新页面会丢失状态，复制链接给同事也无法还原查询。把适合公开的筛选条件编码进 URL，可以让导航和数据请求使用同一个状态来源。本文以状态、关键词和分页为例设计可逆的查询协议，并处理非法参数与请求竞态。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先确定哪些状态允许进入 URL

查询字符串会出现在浏览器历史、服务器日志以及某些分析系统中，不应放入密码、访问令牌或敏感个人信息。公开筛选条件和页码可以进入 URL；输入过程中的临时草稿与尚未提交的表单仍由组件保存。约定参数名称后应考虑旧链接兼容。

```html
<div>
  <form data-filter><label>订单关键词 <input name="q" type="search"></label><label>状态 <select name="status" multiple><option value="paid">已支付</option><option value="closed">已关闭</option></select></label><button>应用筛选</button></form>
</div>
```

```typescript
type Status='pending'|'paid'|'closed';
type Filters={q:string;status:Status[];page:number};
```

## 2. 解码时处理重复参数和非法值

URLSearchParams.get 只返回第一个值，多个状态应通过 getAll 获取。不能直接把用户控制的查询字符串断言成枚举类型；使用集合过滤，并对页码做整数、范围校验。重复状态去重且排序，使语义等价的 URL 得到相同业务状态。

```html
<div>
  <section><h3>当前筛选</h3><output data-filter-summary></output><p data-invalid-query hidden>已忽略不支持的筛选条件</p></section>
</div>
```

```typescript
const allowed=new Set<Status>(['pending','paid','closed']);
function isStatus(x:string):x is Status{return allowed.has(x as Status);}
function decode(params:URLSearchParams):Filters{
 const raw=params.get('page')??'1';const n=/^[1-9]\d*$/.test(raw)?Number(raw):1;
 return {q:(params.get('q')??'').trim().slice(0,100),status:[...new Set(params.getAll('status').filter(isStatus))].sort(),page:Number.isSafeInteger(n)&&n<=10000?n:1};
}
```

## 3. 编码保持默认值简洁且不破坏其他参数

后台路由可能还有由其他模块维护的参数，例如工作区或显示模式。更新筛选时复制现有 URL，仅删除自己拥有的字段，然后按照固定规则写入。URLSearchParams 会自行处理空格和特殊字符，传入原始文本即可，不应提前 encodeURIComponent。

```html
<div>
  <section><label>分享链接 <input data-share-link readonly></label><button type="button" data-copy>复制查询链接</button></section>
</div>
```

```typescript
function encode(base:URL,filters:Filters):URL{
 const next=new URL(base.href),p=next.searchParams;
 for(const key of ['q','status','page'])p.delete(key);
 if(filters.q)p.set('q',filters.q);
 for(const status of [...new Set(filters.status)].sort())p.append('status',status);
 if(filters.page!==1)p.set('page',String(filters.page));
 return next;
}
```

## 4. 选择 pushState 和 replaceState 的时机

用户主动提交新筛选或切换页码时，通常希望后退能够恢复上次查询，因此使用 pushState。输入框内部连续键入不适合生成大量历史记录，暂存草稿或使用防抖 replaceState。pushState 本身不会触发 popstate，主动导航后应明确调用更新函数。

```html
<div>
  <nav aria-label="分页"><button type="button" data-prev>上一页</button><output data-current-page></output><button type="button" data-next>下一页</button></nav>
</div>
```

```typescript
function navigate(filters:Filters,mode:'push'|'replace',onChange:()=>void){
 const next=encode(new URL(location.href),filters);
 if(next.href===location.href)return;
 if(mode==='push')history.pushState(history.state,'',next);
 else history.replaceState(history.state,'',next);
 onChange();
}
```

## 5. 统一数据请求与导航状态恢复

将读取 URL、同步表单、发送请求封装为一条明确的流程。用户前进或后退时直接重新解析当前地址，不根据旧组件状态推断；页面初始化也使用同一入口。请求参数必须由规范化后的 Filters 构造，避免无效 URL 参数透传给业务 API。

```html
<div>
  <section><output data-loading role="status"></output><table><caption>筛选结果</caption><tbody data-order-rows></tbody></table></section>
</div>
```

```typescript
function requestParams(f:Filters){const p=new URLSearchParams({page:String(f.page)});if(f.q)p.set('q',f.q);for(const status of f.status)p.append('status',status);return p;}
```

## 6. 处理较慢查询覆盖新结果的竞态

网络请求的完成顺序与发出顺序不同。使用 AbortController 停止不再需要的读取，同时保留当前请求身份检查，因为其他异步处理未必响应取消。错误信息也必须属于当前查询，否则旧请求失败可能覆盖新查询成功结果。组件卸载应停止读取并解绑导航事件。

```html
<div>
  <section><p data-current-query></p><output role="alert" data-query-error></output><button type="button" data-refresh>刷新当前结果</button></section>
</div>
```

```typescript
function bindQuery<T>(endpoint:string,view:{sync:(f:Filters)=>void;success:(data:T)=>void;error:(e:unknown)=>void},parse:(value:unknown)=>T){
 let controller:AbortController|undefined;
 async function refresh(){const f=decode(new URL(location.href).searchParams);view.sync(f);controller?.abort();const current=new AbortController();controller=current;
 try{const r=await fetch(`${endpoint}?${requestParams(f)}`,{signal:current.signal});if(!r.ok)throw new Error(String(r.status));const data=parse(await r.json());if(controller===current&&!current.signal.aborted)view.success(data);}
 catch(e){if(controller===current&&!current.signal.aborted)view.error(e);}}
 window.addEventListener('popstate',refresh);void refresh();
 return {refresh,destroy(){window.removeEventListener('popstate',refresh);controller?.abort();controller=undefined;}};
}
```

## 7. 修改条件时重置页码

用户位于第 8 页时改变状态筛选，新结果可能只有一页。如果继续查询原页码，会出现空表格并让人误以为没有匹配数据。提交新筛选时显式重置 page=1，只有专门的分页操作才保留其他字段。后端应独立验证页码，并明确越界时返回空页还是规范化页码。

```html
<div>
  <form data-query-form><label>搜索 <input name="q"></label><button type="submit">搜索并回到第一页</button><button type="reset">清空</button></form>
</div>
```

```typescript
function changeQuery(current:Filters,patch:Partial<Pick<Filters,'q'|'status'>>):Filters{return {...current,...patch,page:1};}
```

## 8. 处理旧链接和规范化策略

默认页码和显式 page=1 语义一致，但不必每次读取都修改地址。对于需要统一分享链接的场景，可以在初始化时把非法值和重复字段规范化，用 replaceState 替换当前历史项。禁止在 popstate 中反复 pushState，否则后退会形成循环。路由框架中应优先使用其导航 API。

```html
<div>
  <section><p>旧链接已恢复可用筛选条件。</p><a data-canonical-query>打开规范化查询</a></section>
</div>
```

## 9. 测试编码解码的可逆性

测试中文关键词、加号、空格、百分号及重复状态。URLSearchParams 构造字符串时会把加号解释为空格，因此程序生成参数应通过 append/set，而非手写拼接。检查不属于筛选模块的参数和 URL hash 在编码后保留。

```html
<div>
  <section><h3>参数测试</h3><ul><li>中文与特殊字符</li><li>重复状态</li><li>非法页码</li><li>其他模块参数保留</li></ul></section>
</div>
```

```typescript
const base=new URL('/orders?workspace=ops#results',location.origin);
const f:Filters={q:'A+B 订单',status:['paid','closed'],page:2};
const result=encode(base,f);
console.assert(decode(result.searchParams).q===f.q);
console.assert(result.searchParams.get('workspace')==='ops'&&result.hash==='#results');
```

## 10. 路由框架、服务端渲染与搜索边界

SSR 页面应从传入的请求 URL 读取筛选，不在服务端访问 window。客户端 hydration 使用相同解码函数，确保初始结果一致。后台查询页是否公开索引是产品权限与站点策略，不等同于 URL 可分享；服务端必须验证授权。对搜索结果进行缓存时以规范化参数及身份上下文构造缓存键。

```html
<div>
  <section><h2>订单结果</h2><p data-result-count></p><button type="button" data-clear>恢复默认条件</button></section>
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

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<!-- publisher:github-format=3 -->
