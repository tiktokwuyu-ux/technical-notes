# JavaScript Intl.Collator 列表自然排序实战：数字编号、多语言名称与稳定比较规则

文件管理器和设备后台中经常出现 device-2、device-10、大小写混合名称以及中文名称。直接使用 Array.sort() 会按照默认字符串顺序处理，结果可能与用户预期不符。使用 Intl.Collator 可以按指定语言和数字规则比较，但工程上还要处理空值、平局、数据不可变和服务端分页。本文构建一个可切换排序方向的记录列表，并明确不同运行环境的语言数据可能影响结果。

## 重现默认字符串排序的差异

JavaScript sort 没有比较函数时，会将元素转成字符串并按 UTF-16 代码单元序列比较。对于名称中的数字，"device-10" 可能排在 "device-2" 前面。若原始数组还被其他组件使用，sort 的原地修改也可能造成数据顺序意外改变。先确定业务期望是自然数字顺序还是机器编号的纯字典序。

```html
<div>
  <section><h2>设备目录</h2><ul><li>device-10</li><li>device-2</li><li>device-1</li></ul><button type="button" data-sort>按名称排序</button></section>
</div>
```

```javascript
const names=['device-10','device-2','device-1'];
const lexical=[...names].sort();const natural=[...names].sort(new Intl.Collator('en',{numeric:true}).compare);
console.assert(natural.join(',')==='device-1,device-2,device-10');
```

## 为列表的语言与数字规则建立明确配置

Intl.Collator 的 locale 决定比较使用的语言规则，numeric:true 使数字片段按数值比较，sensitivity 可以控制大小写、重音等差异。不能简单以用户浏览器默认语言作为所有用户统一排序的依据。这里允许用户选择已支持的语言，并缓存当前配置对应的 Collator 实例，而不是比较每一对元素时重新创建对象。

```html
<div>
  <section><label>名称排序语言<select name="locale"><option value="en">英文</option><option value="zh-Hans">简体中文</option></select></label><label><input type="checkbox" name="numeric" checked>自然数字顺序</label></section>
</div>
```

```javascript
function createNameComparator(locale,numeric){const supported=Intl.Collator.supportedLocalesOf([locale]);if(supported.length===0)throw new Error('当前环境不支持所选语言');return new Intl.Collator(supported[0],{usage:'sort',numeric,sensitivity:'base'}).compare;}
```

## 比较函数不能假设返回值一定是 -1 或 1

Collator.compare 与 localeCompare 的契约是负值、零、正值，不保证固定数值。比较器应基于符号使用返回值。若 sensitivity:'base' 让不同字符串比较相等，仍可通过稳定业务 id 建立一致的平局规则。不能在平局时随机返回比较结果，否则会破坏比较器的反对称性和传递性。

```html
<div>
  <section><h3>重名设备</h3><ul><li>Alice（编号 A）</li><li>alice（编号 B）</li></ul></section>
</div>
```

```javascript
function compareId(a,b){return a===b?0:a<b?-1:1;}
function compareNames(a,b,compare){const primary=compare(a.name,b.name);return primary===0?compareId(a.id,b.id):primary;}
```

## 空值排序需要独立于升降序设计

后台记录可能没有显示名称。直接调用 compare(null, name) 会进行字符串转换，得到与空值规则无关的顺序。产品可以要求空名称始终置底，无论升序还是降序。下面先处理缺失值，再对有效名称乘以方向；相等时使用 id 升序作为稳定平局规则。空字符串和 null 是否同义应由业务协议定义，这里都作为未命名。

```html
<div>
  <section><h3>名称为空</h3><ul><li>未命名设备</li><li>设备 2</li></ul><output data-sort-direction></output></section>
</div>
```

```javascript
function makeComparator({locale,numeric,direction}){if(direction!=='asc'&&direction!=='desc')throw new Error('排序方向无效');const compare=createNameComparator(locale,numeric),sign=direction==='asc'?1:-1;return (a,b)=>{const missing=x=>x.name===null||x.name.trim()==='';const am=missing(a),bm=missing(b);if(am!==bm)return am?1:-1;if(am&&bm)return compareId(a.id,b.id);const primary=compare(a.name,b.name);return primary?primary*sign:compareId(a.id,b.id);};}
```

## 使用不可变排序保留原始查询快照

Array.prototype.sort 会原地修改数组；可使用 [...rows].sort 或支持 ES2023 的 toSorted 返回新数组。保留原始查询顺序方便用户恢复默认排列，也避免影响依赖相同数组的统计模块。排序前验证 id 唯一且名称为字符串或 null，不能在比较器内部对任意不可信数据进行复杂容错。

```html
<div>
  <section><button type="button" data-asc>名称升序</button><button type="button" data-desc>名称降序</button><button type="button" data-reset>恢复默认</button><ol data-records></ol></section>
</div>
```

```javascript
function validateRows(rows){const ids=new Set();return rows.map(x=>{if(typeof x?.id!=='string'||ids.has(x.id)||!(x.name===null||typeof x.name==='string'))throw new Error('记录字段无效');ids.add(x.id);return {id:x.id,name:x.name};});}
function sortedRows(rows,settings){return [...rows].sort(makeComparator(settings));}
```

## 将排序状态与 DOM 渲染集中管理

下面示例使用表头按钮表达排序方向，并将 aria-sort 放在对应 th 上。排序只改变显示顺序，选中项应由 id 持有而非行下标。文本通过 textContent 写入。数据刷新后保留用户排序设置，但新数据仍重新校验；如果原始排序来自服务端，恢复默认应使用最新原始快照，而非第一次打开页面的旧数组。

```html
<div>
  <section data-directory><label>语言<select data-locale><option value="en">英文</option><option value="zh-Hans">中文</option></select></label><table><thead><tr><th data-name-header aria-sort="none"><button type="button" data-sort>名称</button></th><th>编号</th></tr></thead><tbody data-body></tbody></table><button type="button" data-reset>恢复默认</button></section>
</div>
```

```javascript
function mountDirectory(root,initial){let rows=validateRows(initial),direction=null;const life=new AbortController();const header=root.querySelector('[data-name-header]'),body=root.querySelector('[data-body]'),locale=root.querySelector('[data-locale]');
 function render(){const visible=direction?sortedRows(rows,{locale:locale.value,numeric:true,direction}):rows;header.setAttribute('aria-sort',direction==='asc'?'ascending':direction==='desc'?'descending':'none');const fragment=document.createDocumentFragment();for(const item of visible){const tr=document.createElement('tr');for(const value of [item.name??'未命名',item.id]){const td=document.createElement('td');td.textContent=value;tr.append(td);}fragment.append(tr);}body.replaceChildren(fragment);}
 root.querySelector('[data-sort]').addEventListener('click',()=>{direction=direction==='asc'?'desc':'asc';render();},{signal:life.signal});root.querySelector('[data-reset]').addEventListener('click',()=>{direction=null;render();},{signal:life.signal});locale.addEventListener('change',render,{signal:life.signal});render();return {replace(next){rows=validateRows(next);render();},dispose(){life.abort();}};
}
```

## 搜索匹配不能直接复用排序比较器

sort 的 locale 与 sensitivity 可以帮助判断整串文本是否等价，但它不是子串搜索算法。使用 compare(a,b)===0 不能代替 contains，Unicode 规范化、语言大小写转换和数字比较具有不同语义。若产品需要重音不敏感的搜索，应为搜索独立定义规则，并明确某些语言的折叠方式。下面只实现精确的前缀匹配辅助，不声称覆盖所有语言搜索需求。

```html
<div>
  <section><label>名称前缀<input type="search" name="prefix"></label><p>搜索规则与排序规则分别定义。</p></section>
</div>
```

```javascript
function prefixMatch(name,query,locale){return (name??'').normalize('NFC').toLocaleLowerCase(locale).startsWith(query.normalize('NFC').toLocaleLowerCase(locale));}
```

## 服务端分页必须在全量结果排序之后执行

如果服务器只返回第一页，浏览器再使用 Collator 对这页排序，并不能得到全量设备的第一页。例如 device-1 可能在下一页，客户端无法将它移动到当前页。全量排序需要由服务端实现与产品一致的规则，并使用稳定的平局键与游标。前端本地排序只适合完整数据集或明确标注为当前页排序。

```html
<div>
  <section><p data-sort-scope>当前页排序</p><button type="button" data-global-sort>对全部记录排序</button></section>
</div>
```

```javascript
function sortQuery({locale,numeric,direction}){return new URLSearchParams({sort:'name',locale,numeric:String(numeric),direction,tieBreak:'id'});}
```

## 比较器测试应覆盖不变量而不是所有语言结果

可以断言自然数字编号顺序、空名称置底、平局 id 稳定以及原始数组不变。对特定语言的排序结果，只有在固定 ICU 或浏览器环境并定义对应预期时才适合写严格快照测试。跨运行环境可测试比较器的反对称性与传递性，并记录 resolvedOptions 以定位语言配置差异。下面为小规模比较器性质测试。

```html
<div>
  <section><h3>排序验收</h3><ol><li>编号 2 位于 10 之前</li><li>未命名记录置底</li><li>相等名称按 id 排列</li></ol></section>
</div>
```

```javascript
const compare=makeComparator({locale:'en',numeric:true,direction:'asc'});const input=[{id:'b',name:'device-10'},{id:'a',name:'device-2'},{id:'z',name:null}];const result=sortedRows(input,{locale:'en',numeric:true,direction:'asc'});
console.assert(result.map(x=>x.id).join(',')==='a,b,z'&&input[0].id==='b');for(const a of input)for(const b of input){console.assert(Math.sign(compare(a,b))===-Math.sign(compare(b,a))||compare(a,b)===0&&compare(b,a)===0);for(const c of input)if(compare(a,b)<=0&&compare(b,c)<=0)console.assert(compare(a,c)<=0);}
```

## 为不同排序需求保留不同比较器

金额、日期、编号和自然语言名称不应一律转换为字符串后交给 Collator。金额使用整数比较，日期使用明确时区的时间值，纯机器编号遵循接口定义。自然排序的工程价值是使名称排序可解释、可测试，并在不改变原始数据的前提下产生一致展示。若服务端与客户端必须完全一致，需确认双方排序实现及版本，而不能只依赖同一个 locale 字符串。

```html
<div>
  <dl><dt>显示名称</dt><dd>Intl.Collator</dd><dt>金额</dt><dd>数值比较</dd><dt>唯一平局键</dt><dd>记录 ID</dd></dl>
</div>
```

```javascript
function compareAmount(a,b){return a.amountCents===b.amountCents?compareId(a.id,b.id):a.amountCents<b.amountCents?-1:1;}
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

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<!-- publisher:github-format=3 -->
