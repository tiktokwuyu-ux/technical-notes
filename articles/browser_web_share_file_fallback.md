# Web Share API 文件分享实战：能力检测、用户激活与下载回退

移动端报表页面可能希望把已生成的文件交给系统分享面板，同时桌面浏览器或不支持文件分享的环境仍需要下载入口。直接调用 navigator.share({files}) 并假设所有浏览器都支持，会导致按钮报错；将文件异步生成后再自动调用分享，也可能因失去瞬时用户激活而失败。本文实现文件准备、分享与下载回退的独立流程，使用明确的文件类型和大小限制，不承诺系统分享目标或真实送达结果。

## 区分链接分享与文件分享能力

navigator.share 可用于文本、链接或文件，但支持的字段与环境有关。文件分享应针对实际 ShareData 调用 navigator.canShare，不能仅通过 navigator.share 是否存在判断。API 也可能受安全上下文、Permissions Policy、嵌入环境或用户设置影响。应用应保留传统下载入口，而不是根据浏览器名称做硬编码判断。

```html
<div>
  <section><h2>报表文件</h2><button type="button" data-prepare>准备文件</button><button type="button" data-share disabled>分享文件</button><a data-download hidden>下载文件</a><p role="status" data-state></p></section>
</div>
```

```typescript
function canShareFile(file:File){try{return typeof navigator.share==='function'&&typeof navigator.canShare==='function'&&navigator.canShare({files:[file]});}catch{return false;}}
```

## 在用户点击分享之前准备文件

Web Share 调用通常要求瞬时用户激活。若按钮处理函数先执行较长的 fetch、导出或异步转换，再调用 navigator.share，浏览器可能已经不再认可该用户激活。将导出准备和分享拆成两个操作：先取得完整 File，再启用分享按钮；实际分享点击直接调用 API，中间不等待新的网络请求。

```html
<div>
  <section><h3>准备报表</h3><progress data-prepare-progress></progress><button type="button" data-export>生成文件</button><output data-file-ready></output></section>
</div>
```

```typescript
interface PreparedReport {file:File;reportId:string;}
function csvField(value:string){return '"'+value.replaceAll('"','""')+'"';}
function createReport(reportId:string,rows:readonly {id:string;count:number}[]):PreparedReport{
 if(!/^[A-Za-z0-9_-]+$/.test(reportId))throw new Error('报表编号无效');
 if(!rows.every(row=>/^[A-Za-z0-9_-]+$/.test(row.id)&&Number.isSafeInteger(row.count)&&row.count>=0))throw new Error('报表记录无效');
 const content=['id,count',...rows.map(row=>[csvField(row.id),String(row.count)].join(','))].join('\r\n');
 return {reportId,file:new File([content],`report-${reportId}.csv`,{type:'text/csv;charset=utf-8'})};
}
```

该 CSV 只允许受约束编号和非负整数；如果导出任意文本给电子表格应用，还需独立处理公式注入风险与业务编码规则。

## 对远程下载的文件验证来源与大小

某些报表由服务器生成，需要先通过受保护的下载接口取得 Blob。客户端不能依据文件扩展名就认定响应安全，也不能无界读取巨大响应。以下函数要求同源报表 API、期望 Content-Type 和大小限制；Content-Length 只是辅助，因为它可能缺失或与实际解码后的字节数不同。因此逐块读取并检查累积大小，超限即取消。

```html
<div>
  <section><dl><dt>文件类型</dt><dd data-type></dd><dt>文件大小</dt><dd data-size></dd></dl><p role="alert" data-load-error></p></section>
</div>
```

```typescript
async function fetchReport(reportId:string,maxBytes:number,signal:AbortSignal):Promise<PreparedReport>{
 if(!/^[A-Za-z0-9_-]+$/.test(reportId)||!Number.isSafeInteger(maxBytes)||maxBytes<1)throw new Error('报表参数无效');
 const res=await fetch(`/api/reports/${encodeURIComponent(reportId)}/download`,{signal,cache:'no-store'});if(!res.ok)throw new Error(`HTTP ${res.status}`);
 if(res.headers.get('Content-Type')?.split(';')[0].trim().toLowerCase()!=='text/csv'||!res.body)throw new Error('报表格式无效');
 const reader=res.body.getReader();let size=0;const chunks:BlobPart[]=[];
 try{while(true){const {done,value}=await reader.read();if(done)break;size+=value.byteLength;if(size>maxBytes)throw new Error('报表超出大小限制');chunks.push(new Uint8Array(value).buffer);}return {reportId,file:new File(chunks,`report-${reportId}.csv`,{type:'text/csv'})};}finally{try{await reader.cancel();}catch{}reader.releaseLock();}
}
```

## 下载回退使用 Object URL 并管理生命周期

File 是 Blob 的一种，URL.createObjectURL 可创建供下载链接使用的本地 URL。重复准备文件时应回收旧 URL，页面销毁时也要清理。不要在创建链接后立刻 revoke，再期待用户点击仍可下载。实际下载过程可能异步，因此用户触发下载后不应立即销毁其 URL；此处在替换或组件关闭时清理，符合文件保持可下载的使用场景。

```html
<div>
  <section><h3>下载回退</h3><a data-download download hidden>下载已准备文件</a><p>文件分享不可用时可直接下载。</p></section>
</div>
```

```typescript
function bindDownload(link:HTMLAnchorElement){let url:string|null=null;function clear(){if(url!==null)URL.revokeObjectURL(url);url=null;link.removeAttribute('href');link.hidden=true;}function set(file:File){clear();url=URL.createObjectURL(file);link.href=url;link.download=file.name;link.hidden=false;}return {set,clear};}
```

## 点击处理函数同步发起分享调用

调用 navigator.share 应从真实用户操作直接触发。canShare 检查是同步的，可在 click 时再次判断当前文件是否仍支持。Promise resolve 只意味着浏览器按平台定义完成分享交接流程，不保证接收方成功收到或保存文件。用户取消常表现为 AbortError，但也可能有其他平台原因；应展示中性的未完成状态，而不是错误地声称发送成功。

```html
<div>
  <section><button type="button" data-share>打开系统分享</button><p role="status" data-share-result></p><a data-download>下载文件</a></section>
</div>
```

```typescript
function sharePrepared(file:File,report:(message:string)=>void):Promise<void>{
 if(!canShareFile(file)){report('文件分享不可用，请使用下载');return Promise.resolve();}
 try{return navigator.share({files:[file],title:file.name}).then(()=>report('系统分享流程已结束')).catch(error=>{report(error instanceof DOMException&&error.name==='AbortError'?'分享未完成或已取消':'无法打开分享，请使用下载');});}
 catch{report('无法打开分享，请使用下载');return Promise.resolve();}
}
```

## 控制重复点击与旧文件身份

用户准备 A 后又准备 B，A 的下载可能更晚结束。控制器使用 generation 和 AbortController 防止旧文件替换新选择。分享进行中应禁用重复分享与文件替换，以免系统面板仍引用旧文件而 UI 显示新文件。以下实现将准备和分享分别管理，分享结果回调只在所属文件仍有效时显示。

```html
<div>
  <section data-report-share><button type="button" data-prepare>准备报表</button><button type="button" data-share disabled>分享文件</button><a data-download hidden>下载文件</a><p role="status" data-status></p></section>
</div>
```

```typescript
function mountReportShare(root:HTMLElement,load:(signal:AbortSignal)=>Promise<PreparedReport>){
 const prepare=root.querySelector<HTMLButtonElement>('[data-prepare]')!,share=root.querySelector<HTMLButtonElement>('[data-share]')!,status=root.querySelector<HTMLElement>('[data-status]')!;const download=bindDownload(root.querySelector<HTMLAnchorElement>('[data-download]')!);const life=new AbortController();let active:PreparedReport|null=null,generation=0,owner:AbortController|null=null,sharing=false;
 const message=(s:string)=>{status.textContent=s;};
 async function prepareFile(){if(sharing)return;const token=++generation;owner?.abort();owner=new AbortController();active=null;download.clear();share.disabled=true;message('准备文件中');try{const result=await load(owner.signal);if(token!==generation)return;active=result;download.set(result.file);share.disabled=!canShareFile(result.file);message(share.disabled?'文件已准备，可下载':'文件已准备，可分享或下载');}catch{if(token===generation)message('文件准备失败');}}
 prepare.addEventListener('click',()=>void prepareFile(),{signal:life.signal});share.addEventListener('click',()=>{if(!active||sharing)return;const token=generation;sharing=true;share.disabled=true;prepare.disabled=true;void sharePrepared(active.file,s=>{if(token===generation)message(s);}).finally(()=>{sharing=false;if(token===generation){prepare.disabled=false;share.disabled=!active||!canShareFile(active.file);}});},{signal:life.signal});
 return ()=>{++generation;life.abort();owner?.abort();download.clear();active=null;};
}
```

## 不可用时提供明确的链接分享或下载选项

有些环境只支持 URL 分享，而不能分享文件。若报表链接是受登录保护的短期链接，用户分享给别人可能无法访问；应用不能擅自将私有下载地址转换为公开链接。本文只在业务已提供明确可分享 URL 时使用链接分享。否则保留文件下载，不将文件数据上传到第三方服务作为所谓兼容回退。

```html
<div>
  <section><h3>其他方式</h3><a data-download-link>下载文件</a><button type="button" data-share-link hidden>分享已授权链接</button></section>
</div>
```

```typescript
function shareAllowedLink(url:URL,allowOrigin:string){if(url.origin!==allowOrigin||url.protocol!=='https:')return Promise.reject(new Error('链接不符合分享范围'));if(typeof navigator.share!=='function')return Promise.reject(new Error('链接分享不可用'));return navigator.share({url:url.href});}
// 允许来源检查只是辅助，调用者必须另行确认该链接可被接收者访问且不泄露会话凭证。
```

## iframe 与权限策略的限制需要在部署时验证

页面若嵌入其他站点，Web Share 可能受到 Permissions Policy 限制。是否允许由父文档及响应策略共同决定，不能仅凭 iframe 中出现 navigator.share 就保证调用成功。应在实际嵌入环境检查能力与错误分支，使用下载回退。若部署需要允许受信子页面使用分享能力，父页面应仅对相应功能和受信范围授权。

```html
<div>
  <section><iframe title="报表分享预览" data-report-frame allow="web-share"></iframe><p>嵌入页面仍需要通过实际能力检测。</p></section>
</div>
```

```typescript
function shareCapability(file:File|null){if(!file)return 'not-ready';return canShareFile(file)?'file-share-available':'download-only';}
```

## 测试能力检测、取消和下载链接清理

自动化测试可以注入共享适配层或使用测试环境中的 navigator mock 验证控制流程，但真实系统分享界面通常需要设备人工验收。至少检查 canShare false、share rejection、准备文件失败、旧任务迟到，以及连续准备文件时 Object URL 是否回收。不要根据测试 mock 声称特定操作系统或分享目标已通过。以下是下载链接生命周期的浏览器辅助测试。

```html
<div>
  <section><h3>分享验收</h3><ol><li>不支持分享时下载仍可用</li><li>取消后可以再次选择</li><li>重新准备后替换下载文件</li></ol><a data-test-download hidden>测试下载</a></section>
</div>
```

```typescript
function assertDownloadLink(link:HTMLAnchorElement){const control=bindDownload(link);try{control.set(new File(['a'],'a.csv',{type:'text/csv'}));const first=link.href;control.set(new File(['b'],'b.csv',{type:'text/csv'}));console.assert(first!==link.href&&link.download==='b.csv'&&!link.hidden);}finally{control.clear();}console.assert(link.hidden&&!link.hasAttribute('href'));}
```

## 产品交付以用户能取得文件为目标

分享能力是渐进增强，不是报表导出的唯一通道。文件准备完成后应同时保留明确下载方式，分享按钮依据实际 File 动态启用。涉及私有数据时，应用还要告知用户分享文件将交给系统选定目标；用户应主动触发，而非后台自动发出。整个流程的可靠性来自独立准备、真实用户激活、能力检测、资源清理与可用的回退路径。

```html
<div>
  <dl><dt>文件准备</dt><dd>完成后启用操作</dd><dt>系统分享</dt><dd>真实用户点击</dd><dt>不支持或取消</dt><dd>保留下载入口</dd></dl>
</div>
```

```typescript
function actionState(file:File|null,sharing:boolean){return {canDownload:file!==null,canShare:!sharing&&file!==null&&canShareFile(file),canPrepare:!sharing};}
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

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<!-- publisher:github-format=3 -->
