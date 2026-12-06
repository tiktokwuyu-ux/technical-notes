# Web Crypto API 文件 SHA-256 校验实战：摘要格式、内存限制与可信清单

管理后台提供离线数据包或插件资源下载时，用户希望确认文件是否与发布清单一致。仅比较文件名称和大小不足以检测字节变化，而将整个文件转换成 Base64 再计算摘要会增加额外内存。本文使用 Web Crypto 的 crypto.subtle.digest 对文件进行 SHA-256 校验，重点讨论可信摘要来源、二进制编码、取消语义以及大文件限制。摘要校验不是数字签名或来源身份验证。

## 区分内容完整性与发布者身份

SHA-256 将任意输入映射为 32 字节摘要。若文件任一字节变化，通常得到不同摘要。但如果攻击者同时控制文件和发布清单，替换两者即可绕过简单对比。因此期望摘要必须来自可信发布渠道；需要离线证明来源时还需独立签名和受信公钥，不能只依赖哈希值。本文假设发布清单通过应用已有认证渠道取得。

```html
<div>
  <section><h2>数据包完整性校验</h2><input type="file" data-file><label>期望 SHA-256<input name="expected" autocomplete="off" maxlength="64"></label><button type="button" data-verify>校验文件</button></section>
</div>
```

```typescript
interface ReleaseManifest {name:string;size:number;sha256:string;releaseId:string;}
```

## 规范化摘要的文本表示

SHA-256 的十六进制形式固定为 64 个字符，每个字节对应两个十六进制位。大小写可以规范化，但不能容忍长度不足或非法字符。某些工具输出 Base64，不应把它直接按 hex 解析。这里发布清单明确使用小写 hex，并拒绝不合法格式；期望摘要为空时不能继续校验。

```html
<div>
  <section><h3>发布清单摘要</h3><code data-expected-digest></code><p role="alert" data-digest-error></p></section>
</div>
```

```typescript
function normalizeDigest(value:string){const normalized=value.trim().toLowerCase();if(!/^[0-9a-f]{64}$/.test(normalized))throw new Error('SHA-256 摘要必须为 64 位十六进制');return normalized;}
function toHex(buffer:ArrayBuffer){return [...new Uint8Array(buffer)].map(byte=>byte.toString(16).padStart(2,'0')).join('');}
```

## 对原始字节计算而不是转换后的文本

File.arrayBuffer 返回文件字节。若先调用 file.text，某些字节可能经过 UTF-8 解码、BOM 处理或非法序列替换，得到的内容不再是原始字节。校验时应直接将 ArrayBuffer 传给 digest。Web Crypto 的 subtle API 需要受支持的安全上下文；功能检测失败时明确提示不可用，不提供弱散列替代。

```html
<div>
  <section><dl><dt>文件名称</dt><dd data-name></dd><dt>文件大小</dt><dd data-size></dd></dl><output data-calculated></output></section>
</div>
```

```typescript
async function sha256(buffer:ArrayBuffer){if(!globalThis.crypto?.subtle)throw new Error('当前环境不支持 Web Crypto');return toHex(await crypto.subtle.digest('SHA-256',buffer));}
```

## 清单解析与文件大小前置校验

期望大小不匹配时不必继续读取整个文件。文件名称仅用于提示，因为用户可能重命名合法文件；是否要求文件名一致由发布流程决定。大小和摘要必须对应同一个 releaseId，不能从两个不同版本的清单分别读取。下面解析发布数据，验证安全整数与摘要格式，复制出最小必要字段。

```html
<div>
  <section><h3>版本信息</h3><output data-release></output><output data-expected-size></output><p data-size-result></p></section>
</div>
```

```typescript
function parseManifest(raw:unknown):ReleaseManifest{if(!raw||typeof raw!=='object')throw new Error('发布清单无效');const p=raw as Record<string,unknown>;if(typeof p.name!=='string'||typeof p.releaseId!=='string'||typeof p.sha256!=='string'||typeof p.size!=='number'||!Number.isSafeInteger(p.size)||p.size<0)throw new Error('清单字段无效');return {name:p.name,releaseId:p.releaseId,size:p.size,sha256:normalizeDigest(p.sha256)};}
```

## 实现有文件上限的校验控制器

crypto.subtle.digest 没有原生增量输入接口，需要完整 BufferSource。即使摘要实现由浏览器内部执行，读取超大文件仍可能造成内存压力。应先根据支持设备和业务约定设置 maxBytes，超限时改用其他受控方案。下面在开始任务时捕获文件和清单，并通过 generation 防止旧任务晚完成后覆盖新选择。取消是逻辑取消，不承诺停止已经开始的 digest 运算。

```html
<div>
  <section data-checker><input type="file" data-file><button type="button" data-verify>开始校验</button><button type="button" data-cancel>取消</button><p role="status" data-status></p><code data-actual></code></section>
</div>
```

```typescript
type VerifyResult={kind:'match'|'mismatch';digest:string}|{kind:'error';message:string};
function createVerifier(maxBytes:number,report:(result:VerifyResult)=>void,status:(s:string)=>void){
 if(!Number.isSafeInteger(maxBytes)||maxBytes<1)throw new Error('大小上限无效');let run=0,closed=false;
 async function verify(file:File,manifest:ReleaseManifest){if(closed)return;const token=++run;try{const expected=normalizeDigest(manifest.sha256);if(file.size!==manifest.size)throw new Error('文件大小与清单不符');if(file.size>maxBytes)throw new Error('文件超过浏览器校验上限');status('读取文件');const buffer=await file.arrayBuffer();if(token!==run||closed)return;status('计算 SHA-256');const digest=await sha256(buffer);if(token!==run||closed)return;report({kind:digest===expected?'match':'mismatch',digest});}catch(error){if(token===run&&!closed)report({kind:'error',message:error instanceof Error?error.message:'校验失败'});}}
 function cancel(){++run;if(!closed)status('校验已取消');}
 function dispose(){closed=true;++run;}
 return {verify,cancel,dispose};
}
```

## 不要把每个分块的摘要拼接成文件摘要

对于大文件，可以使用文件流和支持增量 SHA-256 的经过验证的实现，例如受审查的库或 WebAssembly 模块。每个 chunk 单独调用 subtle.digest，再拼接这些摘要，得到的并不是整个文件的标准 SHA-256。若协议使用 Merkle Tree 或分块校验，则应明确不同算法与清单格式。下面仅展示增量接口约定，不提供未经验证的密码算法实现。

```html
<div>
  <section><h3>大文件模式</h3><p>使用支持增量 SHA-256 的受审查实现。</p><progress data-read-progress></progress></section>
</div>
```

```typescript
interface IncrementalSha256 {update(chunk:Uint8Array):void;finalHex():string;}
async function hashWithImplementation(file:File,hash:IncrementalSha256,signal:AbortSignal,progress:(n:number)=>void){const reader=file.stream().getReader();let bytes=0;const abort=()=>{void reader.cancel(signal.reason).catch(()=>{});};signal.addEventListener('abort',abort,{once:true});try{while(true){if(signal.aborted)throw signal.reason;const {done,value}=await reader.read();if(signal.aborted)throw signal.reason;if(done)break;hash.update(value);bytes+=value.byteLength;progress(bytes);}return normalizeDigest(hash.finalHex());}finally{signal.removeEventListener('abort',abort);try{await reader.cancel();}catch{}reader.releaseLock();}}
```

## Worker 可以提供更清楚的任务隔离

如果需要在独立 worker 中读取文件和计算摘要，可以将 File 对象作为结构化消息发送，并由 worker 执行读取。结束 worker 可防止旧任务继续发送消息，但不应承诺所有浏览器立即回收内存。与主线程方案一样，应在任务创建前检查大小，限制同时执行的校验任务数量。下面只展示 worker 端的消息处理，宿主仍需按 jobId 校验结果。

```html
<div>
  <section><p role="status" data-worker-state>文件校验任务</p><output data-job-id></output><button type="button" data-stop-worker>停止任务</button></section>
</div>
```

```typescript
// digest.worker.ts，使用 WebWorker 类型环境。
self.addEventListener('message',async(event:MessageEvent<{jobId:string;file:File;maxBytes:number}>)=>{const {jobId,file,maxBytes}=event.data;try{if(file.size>maxBytes)throw new Error('文件过大');const digest=await sha256(await file.arrayBuffer());self.postMessage({jobId,kind:'done',digest});}catch(error){self.postMessage({jobId,kind:'error',message:error instanceof Error?error.message:'摘要失败'});}});
```

## 校验结果不能作为上传文件的安全判定

匹配摘要只说明当前文件与所信任清单中的字节一致，并不证明文件无恶意内容，也不能替代服务器权限、格式检查或安全分析。显示匹配结果时应注明具体 releaseId，避免用户将一个版本的通过结果误认为另一个版本。重新选择文件或刷新清单后，应清除旧的通过状态。

```html
<div>
  <section><h3>完整性结果</h3><p role="status" data-result></p><output data-verified-release></output><code data-digest></code></section>
</div>
```

```typescript
function resultLabel(result:VerifyResult){if(result.kind==='error')return result.message;return result.kind==='match'?'字节摘要与指定清单一致':'字节摘要与指定清单不一致';}
```

## 使用标准测试向量验证摘要实现

已知空字节序列和 ASCII 字符串 abc 的 SHA-256 可作为固定测试向量。这不是性能测试，而是对十六进制编码和输入字节处理的基本校验。还应覆盖包含 NUL、非 UTF-8 字节以及同一文件名但不同内容的文件。下面测试在支持 Web Crypto 的浏览器环境执行，TextEncoder 仅用于构造明确的测试输入。

```html
<div>
  <section><h3>摘要验收</h3><ol><li>空字节标准向量</li><li>ASCII abc 标准向量</li><li>错误摘要拒绝</li></ol></section>
</div>
```

```typescript
async function assertVectors(){const empty=await sha256(new ArrayBuffer(0));console.assert(empty==='e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855');const abc=await sha256(Uint8Array.of(97,98,99).buffer);console.assert(abc==='ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad');}
```

## 为实际发布建立完整验收链

可信清单、文件字节、摘要格式和结果展示都必须属于同一个版本。发布人员应在构建产物完成后生成清单，并通过受保护渠道提供；浏览器只负责校验用户选择的实际文件。针对大文件，明确上限和增量实现，不伪造进度百分比。对普通 digest 操作，展示读取中和计算中即可；它没有通用的原生百分比回调。

```html
<div>
  <dl><dt>算法</dt><dd>SHA-256</dd><dt>摘要编码</dt><dd>十六进制</dd><dt>可信范围</dt><dd>当前发布清单对应的字节</dd></dl>
</div>
```

```typescript
function verifySize(file:File,manifest:ReleaseManifest){return file.size===manifest.size;}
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

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<!-- publisher:github-format=3 -->
