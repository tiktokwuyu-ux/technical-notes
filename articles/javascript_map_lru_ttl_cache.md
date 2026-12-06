# JavaScript Map 实现有界 LRU 缓存：TTL、请求合并与账户隔离实战

管理后台频繁打开相同的客户详情，每次都读取相同接口会增加等待时间；如果直接使用全局 Map 永久存储结果，则可能持续占用内存，甚至在切换账户后显示旧用户数据。本文实现一个有限容量、支持 TTL 和请求合并的应用内存缓存。它不是浏览器 HTTP 缓存，也不承担权限控制。服务端仍然需要按会话授权，缓存策略应遵守实际数据的新鲜度要求。

## 先确认哪些数据允许进入缓存

不应将所有请求结果默认缓存。对于相对稳定的只读客户摘要，短时间复用可能合理；权限、余额或高实时性库存可能要求重新验证。缓存键必须覆盖会改变响应的查询范围，包括账户、租户、资源和字段集合。不要仅以 URL 路径作为全局 key。本文示例在会话内使用，账户退出时整体销毁缓存实例。

```html
<div>
  <section><h2>客户摘要</h2><output data-customer-name></output><output data-cache-source></output><button type="button" data-refresh>刷新详情</button></section>
</div>
```

```typescript
interface CustomerSummary {id:string;name:string;revision:number;}
function cacheKey(accountId:string,tenantId:string,customerId:string){return JSON.stringify(['customer-summary:v1',accountId,tenantId,customerId]);}
```

## 利用 Map 的插入顺序维护最近访问关系

Map 按插入顺序迭代。对一个已有键直接 set 不会自动移动到末尾，因此 LRU 命中时需要 delete 后重新 set，将该项变为最近使用。达到容量上限时删除迭代器的第一个键。这里容量表示条目数，不是字节数；若每项数据大小差异很大，应使用字节预算或单项大小限制。

```html
<div>
  <section><h3>缓存诊断</h3><output data-cache-size></output><output data-eviction-count></output></section>
</div>
```

```typescript
interface Entry<T>{value:T;expiresAt:number;}
class Lru<T>{
 private readonly entries=new Map<string,Entry<T>>();
 constructor(private readonly capacity:number,private readonly ttl:number,private readonly now=()=>performance.now()){if(!Number.isInteger(capacity)||capacity<1||!Number.isFinite(ttl)||ttl<=0)throw new Error('缓存参数无效');}
 get(key:string):{hit:true;value:T}|{hit:false}{const entry=this.entries.get(key);if(!entry)return {hit:false};if(this.now()>=entry.expiresAt){this.entries.delete(key);return {hit:false};}this.entries.delete(key);this.entries.set(key,entry);return {hit:true,value:entry.value};}
 set(key:string,value:T){this.entries.delete(key);this.entries.set(key,{value,expiresAt:this.now()+this.ttl});while(this.entries.size>this.capacity){const oldest=this.entries.keys().next();if(oldest.done)break;this.entries.delete(oldest.value);}}
 delete(key:string){this.entries.delete(key);}
 clear(){this.entries.clear();}
 get size(){return this.entries.size;}
}
```

## TTL 与 LRU 解决不同的约束

TTL 控制条目多久可以复用，LRU 控制容量不足时优先淘汰哪一项。上面的 get 移动访问顺序但不延长 expiresAt，因此频繁访问也不会永久保留旧数据。若业务希望使用 sliding TTL，应明确它的语义并设置绝对寿命。由于采用惰性过期，过期条目可能仍占据容量直到访问或淘汰，但总数量始终受限。

```html
<div>
  <section><p>新鲜度：<output data-freshness></output></p><button type="button" data-force>忽略缓存重新读取</button></section>
</div>
```

```typescript
function freshnessInfo(receivedAt:number,ttl:number,now:number){return {age:Math.max(0,now-receivedAt),expired:now-receivedAt>=ttl};}
```

## 合并相同 key 的在途只读请求

同一个客户详情可能由顶部摘要和侧边面板同时读取。缓存未命中时，如果两者立即发请求，会产生重复传输。除了已完成缓存，还需要 inflight Map 持有 Promise。首次调用创建请求，后续相同 key 共享 Promise；失败结果不得写入正常缓存，并且 finally 删除的必须是同一个请求记录，避免旧 Promise 清理掉新请求。

```html
<div>
  <section><h3>客户详情请求</h3><p role="status" data-request-state></p><output data-inflight></output></section>
</div>
```

```typescript
function parseCustomer(raw:unknown):CustomerSummary{if(!raw||typeof raw!=='object')throw new Error('客户数据无效');const p=raw as Record<string,unknown>;if(typeof p.id!=='string'||typeof p.name!=='string'||typeof p.revision!=='number'||!Number.isSafeInteger(p.revision)||p.revision<0)throw new Error('客户字段无效');return {id:p.id,name:p.name,revision:p.revision};}
async function loadCustomer(id:string,signal:AbortSignal){const response=await fetch(`/api/customers/${encodeURIComponent(id)}/summary`,{signal,cache:'no-store'});if(!response.ok)throw new Error(`HTTP ${response.status}`);const result=parseCustomer(await response.json());if(result.id!==id)throw new Error('客户身份不匹配');return Object.freeze(result);}
```

## 缓存控制器处理强制刷新、失效和销毁

以下实现将单个会话的已完成缓存与在途请求集中管理。普通 get 先检查现有请求，再读取缓存；force 先使该 key 失效。失效时删除在途记录并 abort，迟到的请求即使底层忽略取消也不能写回缓存。容量上限之外，还限制同时读取的不同 key 数量。此处共享请求由缓存实例拥有，不由任意一个组件卸载直接终止。

```html
<div>
  <section><button type="button" data-load>读取客户</button><button type="button" data-invalidate>使缓存失效</button><p role="alert" data-error></p></section>
</div>
```

```typescript
class SessionCache<T>{
 private readonly cache:Lru<T>;private readonly inflight=new Map<string,{owner:AbortController;promise:Promise<T>}>();private closed=false;
 constructor(capacity:number,ttl:number,private readonly maxInflight:number){if(!Number.isInteger(maxInflight)||maxInflight<1)throw new Error('并发上限无效');this.cache=new Lru(capacity,ttl);}
 get(key:string,load:(s:AbortSignal)=>Promise<T>,force=false):Promise<T>{
  if(this.closed)return Promise.reject(new Error('缓存会话已关闭'));if(force)this.invalidate(key);const old=this.inflight.get(key);if(old)return old.promise;const cached=this.cache.get(key);if(cached.hit)return Promise.resolve(cached.value);if(this.inflight.size>=this.maxInflight)return Promise.reject(new Error('请求过多'));
  const owner=new AbortController();const promise=Promise.resolve().then(()=>{if(owner.signal.aborted)throw owner.signal.reason;return load(owner.signal);}).then(value=>{if(this.inflight.get(key)?.owner!==owner||owner.signal.aborted)throw new DOMException('请求已失效','AbortError');this.cache.set(key,value);return value;}).finally(()=>{if(this.inflight.get(key)?.owner===owner)this.inflight.delete(key);});
  this.inflight.set(key,{owner,promise});return promise;
 }
 invalidate(key:string){this.cache.delete(key);const task=this.inflight.get(key);this.inflight.delete(key);task?.owner.abort();}
 dispose(){this.closed=true;for(const task of this.inflight.values())task.owner.abort();this.inflight.clear();this.cache.clear();}
}
```

## 组件取消等待不一定取消共享读取

当两个组件共享同一个 Promise 时，组件 A 卸载不应直接 abort 底层请求，否则组件 B 也会失败。最简单的策略是组件停止订阅结果，底层由会话缓存继续执行并保存结果。如果请求昂贵，可以进一步实现引用计数与最后一个消费者退出后的取消，但必须处理消费者重新加入的竞争。下面使用本地代数保护组件自己的展示状态。

```html
<div>
  <section><h3>客户卡片</h3><p data-name></p><button type="button" data-close>关闭详情</button></section>
</div>
```

```typescript
function createCustomerView(cache:SessionCache<Readonly<CustomerSummary>>,accountId:string,tenantId:string,render:(value:Readonly<CustomerSummary>)=>void,onError:()=>void){let generation=0;async function open(id:string){const token=++generation;try{const value=await cache.get(cacheKey(accountId,tenantId,id),signal=>loadCustomer(id,signal));if(token===generation)render(value);}catch{if(token===generation)onError();}}return {open,close(){++generation;}};}
```

## 写入确认后主动使关联读取失效

若用户刚保存客户名称，旧摘要缓存即使 TTL 尚未到期，也不应继续显示为最新值。写入成功后可使相关 key 失效，再读取服务器确认的新版本；复杂系统可维护查询标签或索引，使相关列表同时失效。若写入结果未知，应提示并查询，不应仅通过清空缓存假装操作已失败。这里缓存的是只读摘要，不负责写入事务。

```html
<div>
  <form><label>客户名称<input name="name"></label><button>保存名称</button><p role="status" data-save-status></p></form>
</div>
```

```typescript
function onConfirmedCustomerUpdate(cache:SessionCache<Readonly<CustomerSummary>>,accountId:string,tenantId:string,id:string){cache.invalidate(cacheKey(accountId,tenantId,id));}
```

## 避免缓存引用被调用者意外修改

缓存返回对象引用时，一个组件若直接修改 name，另一个组件可能在没有服务器确认的情况下看到变化。示例 CustomerSummary 只有原始值字段，Object.freeze 足以冻结顶层对象；若包含嵌套结构，应使用深层不可变约定、结构共享或在合适边界复制。不要每次无条件深拷贝巨大数据，先确定业务是否允许修改以及实际性能成本。

```html
<div>
  <section><label>编辑草稿<input name="draftName"></label><p>草稿与只读摘要分离。</p></section>
</div>
```

```typescript
function editDraft(summary:Readonly<CustomerSummary>){return {id:summary.id,name:summary.name,baseRevision:summary.revision};}
```

## 用可控时钟验证容量、过期与请求合并

缓存测试不需要等待真实秒数。注入 now 函数后，先插入 a 和 b，读取 a 使其成为最近使用，再插入 c，确认 b 被淘汰。推进时间到过期点，a 应未命中。请求合并测试提供异步 loader，两个同时 get 相同 key 时应只调用一次。下面断言缓存行为而非宣称具体性能提升。

```html
<div>
  <section><h3>缓存验收</h3><ol><li>最近访问项保留</li><li>TTL 到期后失效</li><li>相同请求只执行一次</li></ol></section>
</div>
```

```typescript
let clock=0;const lru=new Lru<number>(2,100,()=>clock);lru.set('a',1);lru.set('b',2);lru.get('a');lru.set('c',3);console.assert(!lru.get('b').hit&&lru.get('a').hit);clock=100;console.assert(!lru.get('a').hit);
async function assertInflight(){let calls=0;const cache=new SessionCache<number>(2,1000,2);const load=async()=>{calls++;return 7;};try{const values=await Promise.all([cache.get('k',load),cache.get('k',load)]);console.assert(calls===1&&values.every(x=>x===7));}finally{cache.dispose();}}
```

## 缓存应服从账户生命周期与服务器规则

账户退出或切换租户时销毁整个实例，而不是只改变 UI 中的账号名称。缓存命中不代表当前用户仍有权限；高敏感数据应根据服务端策略避免应用层缓存。生产测量可以记录命中率、在途数量、淘汰次数和请求延迟，但不能仅凭命中率决定延长 TTL。正确的缓存是在受控范围内减少重复读取，而不是为了速度忽视一致性和数据隔离。

```html
<div>
  <dl><dt>容量</dt><dd>有限条目</dd><dt>新鲜度</dt><dd>TTL 与主动失效</dd><dt>会话切换</dt><dd>销毁旧实例</dd></dl>
</div>
```

```typescript
function createAccountCache(){return new SessionCache<Readonly<CustomerSummary>>(100,30_000,8);}
```

这些数值仅为示例配置，实际由业务数据规模、可接受陈旧时间和接口承载能力决定。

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

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<!-- publisher:github-format=3 -->
