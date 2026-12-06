# FormData 多附件上传实战：字段重复、请求边界、取消与幂等提交

工单系统需要提交标题、描述及多个附件。直接把 File 放进 JSON 通常不会得到预期二进制内容；FormData 配合 multipart/form-data 可以让文件与普通字段在同一请求中发送。本文设计工单创建流程，分清浏览器编码、服务端校验、失败重试和取消等待的边界。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 先定义服务端接收字段

服务端约定 title、description 与可重复的 attachments 字段。多文件上传可能约定 attachments[]，也可能约定同名 attachments，必须以前后端接口契约为准。浏览器不会替服务端推断字段命名。每个输入需要 name，禁用输入不会作为成功控件提交。

```html
<div>
  <form data-ticket><label>标题<input name="title" required></label><label>描述<textarea name="description"></textarea></label><label>附件<input type="file" name="attachments" multiple></label></form>
</div>
```

```javascript
function attachments(form) {
  return new FormData(form).getAll('attachments').filter(v=>v instanceof File && v.name!=='');
}
```

## 2. 区分 append、set 与 getAll

append 可以保留同名的多个值，set 会替换该键的已有值，get 只取得第一个值。对复选框组与附件字段不能直接用 Object.fromEntries 转换为普通对象，否则重复字段会丢失。需要把多值显式表示为数组，再按业务规则处理。

```html
<div>
  <fieldset><legend>工单分类</legend><label><input name="tags" type="checkbox" value="network">网络</label><label><input name="tags" type="checkbox" value="client">客户端</label></fieldset>
</div>
```

```javascript
const fd=new FormData();
fd.append('tags','network'); fd.append('tags','client');
console.assert(fd.getAll('tags').length===2);
fd.set('tags','backend');
console.assert(fd.getAll('tags').length===1);
```

## 3. 不手写 multipart Content-Type

Fetch 根据 FormData 自动生成 Content-Type 和 boundary。手动指定 multipart/form-data 而没有正确 boundary，服务端可能无法解析。若已有请求封装默认把所有 body 转 JSON 或设置 application/json，需要针对 FormData 跳过该处理。认证信息按接口约定设置，不改变 multipart 边界。

```html
<div>
  <section><h3>提交编码</h3><p>文件和文本由浏览器统一编码。</p><button type="button" data-send>提交工单</button></section>
</div>
```

```javascript
function postTicket(body,signal,key) {
  return fetch('/api/tickets',{method:'POST',body,signal,headers:{'Idempotency-Key':key}});
}
```

## 4. 在创建请求前验证文件约束

accept 是文件选择提示，不是格式验证；File.type 与扩展名也可能不准确。客户端仅做快速反馈，服务器必须重新检查大小、实际内容、文件名及访问权限。检查单文件大小、文件数量及总大小，并让约束与服务器公开契约一致。不要把空文件选择控件生成的占位 File 当成真实附件。

```html
<div>
  <section aria-label="附件限制"><p data-limits></p><ul data-validation-errors></ul></section>
</div>
```

```javascript
function validateAttachments(files,limits) {
  if(files.length>limits.count)throw new Error('附件过多');
  let total=0;
  for(const file of files){
    total+=file.size;
    if(file.size>limits.perFile || file.size===0)throw new Error(`附件大小无效：${file.name}`);
    if(!limits.types.has(file.type))throw new Error(`附件类型不支持：${file.name}`);
  }
  if(total>limits.total)throw new Error('附件总大小超限');
}
```

## 5. 提交前生成不可变业务快照

用户可能在请求开始后继续编辑表单，直接重试当前表单会把不同内容带到相同业务身份中。创建请求时先捕获 FormData，再将其与逻辑操作的幂等键绑定。示例重新构造附件字段，保留其余成功控件。一次新业务操作生成新键，网络错误导致的同操作重试使用原始快照和原键。

```html
<div>
  <section><h2>工单提交</h2><button type="submit" data-submit>提交</button><button type="button" data-cancel>取消等待</button><p role="status" data-status></p></section>
</div>
```

```javascript
function captureTicket(form,limits) {
  if(!form.reportValidity())return null;
  const body=new FormData(form);
  const files=body.getAll('attachments').filter(v=>v instanceof File && v.name!=='');
  validateAttachments(files,limits);
  body.delete('attachments');
  for(const file of files)body.append('attachments',file,file.name);
  return {key:crypto.randomUUID(),body};
}
```

## 6. 组织请求状态和重试入口

以下控制器在同一时间只允许一项提交，保留未确认结果的快照。服务端必须实现幂等键的作用域、相同请求的结果复用及不同内容冲突处理，前端设置请求头本身不提供幂等保证。成功后清除快照；网络异常、取消或非成功状态不自动创建新键，先根据业务错误决定是否重试。

```html
<div>
  <section><p role="status" data-status></p><button type="button" data-retry>重试同一次提交</button><button type="button" data-new>放弃旧操作并创建新工单</button></section>
</div>
```

```javascript
function ticketSubmission(report) {
  let pending, active;
  async function send(snapshot) {
    if(active || !snapshot)return;
    pending=snapshot;
    const controller=active=new AbortController();
    report('提交中');
    try {
      const response=await postTicket(snapshot.body,controller.signal,snapshot.key);
      if(!response.ok)throw new Error(`HTTP ${response.status}`);
      const result=await response.json();
      if(typeof result?.id!=='string')throw new Error('响应缺少工单编号');
      pending=undefined; report(`已创建工单 ${result.id}`);
    } catch {
      report(controller.signal.aborted?'已停止等待，结果待确认':'未确认提交结果，可重试同一操作');
    } finally {active=undefined;}
  }
  return {
    start:snapshot=>{if(!pending)return send(snapshot);},
    retry:()=>send(pending),
    cancel:()=>active?.abort(),
    // 只有用户确认旧操作的结果，才能放弃快照。
    discard:()=>{if(!active)pending=undefined;}
  };
}
```

## 7. 上传进度和服务端处理进度不是一回事

Fetch 的常规 FormData 上传没有通用的上传进度回调。需要传输进度时可使用 XMLHttpRequest.upload 的 progress 事件，事件中的 loaded 与 total 描述传输阶段，只有 lengthComputable 为真才显示百分比。上传结束后仍应等待 HTTP 响应，服务端解压、扫描和持久化可能继续执行。

```html
<div>
  <section><progress data-progress max="100" aria-label="附件传输进度"></progress><output data-phase>等待上传</output></section>
</div>
```

```javascript
function showUploadProgress(xhr,progress,phase) {
  xhr.upload.addEventListener('progress',event=>{
    if(event.lengthComputable && event.total>0)progress.value=100*event.loaded/event.total;
    else progress.removeAttribute('value');
  });
  xhr.upload.addEventListener('load',()=>{phase.textContent='等待服务器处理';});
}
```

## 8. 取消等待不能宣称服务端已经回滚

请求取消后，服务器可能已经收到全部文件或创建工单。提示应区分“停止等待”和“工单已取消”，后者需要服务端取消或查询接口。根据幂等键查询最终状态或重试同操作，避免重复创建。若业务支持取消上传任务，需要独立任务身份与服务端协议。

```html
<div>
  <section role="alert"><p>本地已停止等待，工单状态尚待确认。</p><button type="button" data-check>查询处理结果</button></section>
</div>
```

```javascript
async function lookupSubmission(key,signal) {
  const response=await fetch('/api/ticket-operations/'+encodeURIComponent(key),{signal});
  if(!response.ok)throw new Error(`HTTP ${response.status}`);
  return response.json(); // 服务端需实际提供此查询契约
}
```

## 9. 用测试核对重复字段和未知结果

单元测试可用 File 构造器生成小型测试数据，检查多个同名附件是否保留。浏览器集成测试应覆盖超过限制、服务器拒绝、网络断开但服务端已成功、同一键重试以及编辑后创建新任务。验证服务端只产生一个工单，而非只验证前端按钮变回可用。

```html
<div>
  <section><h3>上传验收</h3><ol><li>两个同名附件字段</li><li>取消后查询结果</li><li>原键重试不重复创建</li></ol></section>
</div>
```

```javascript
const testBody=new FormData();
testBody.append('attachments',new File(['a'],'a.txt',{type:'text/plain'}));
testBody.append('attachments',new File(['b'],'b.txt',{type:'text/plain'}));
console.assert(testBody.getAll('attachments').every(x=>x instanceof File));
console.assert(testBody.getAll('attachments').length===2);
```

## 10. 提交完成后才清理表单与附件引用

成功确认后再清空表单，并释放可能存在的文件预览资源。失败或结果未知时保留用户输入与逻辑提交快照；退出页面会丢失内存中的 File，若要跨重载恢复，需另行设计本地持久化与隐私策略。FormData 解决编码问题，可靠上传还依赖字段契约、真实状态和服务端幂等。

```html
<div>
  <section><h3>工单结果</h3><p data-ticket-id></p><button type="button" data-create-another>创建下一条工单</button></section>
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

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-daily-recruitment-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/agency-owner-recruiters-software-role-permissions/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<!-- publisher:github-format=3 -->
