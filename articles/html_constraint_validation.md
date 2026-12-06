# HTML 表单校验实战：ValidityState、跨字段约束与服务端错误回填

账户配置表单既包含必填邮箱，也包含起止数值和异步保存。若完全手写错误判断，很容易遗漏原生输入类型、键盘提交和校验时机。Constraint Validation API 可以提供基础规则，并通过 setCustomValidity 扩展业务约束。下面实现区间配置表单，区分本地验证、服务端校验以及请求中的状态控制。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 使用原生属性表达单字段约束

required、type、min、max、step 和 pattern 是浏览器理解的基础约束。输入 type=number 时 value 仍然是字符串，valueAsNumber 在空值或无法解析时可能为 NaN。原生校验减少重复判断，但并不代替接口验证，也不保证所有浏览器的错误提示文字一致。

```html
<div>
  <form data-config><label>通知邮箱<input name="email" type="email" required></label><label>最小数量<input name="min" type="number" min="0" step="1" required></label><label>最大数量<input name="max" type="number" min="0" step="1" required></label><button>保存</button></form>
</div>
```

## 2. 通过 ValidityState 理解失败原因

validity 提供 valueMissing、typeMismatch、rangeUnderflow、stepMismatch 等标记。它们适合生成一致的业务提示或测试断言。不要只检查 value 是否为空，例如数字输入可能存在 badInput。对禁用元素，willValidate 可能为 false；不能假设所有表单元素都参与约束验证。

```html
<div>
  <label>每日上限<input type="number" name="limit" min="1" max="1000" required></label><p data-limit-error></p>
</div>
```

```javascript
function fieldError(input){
  const v=input.validity;
  if(v.valid)return '';
  if(v.valueMissing)return '此项必填';
  if(v.badInput)return '请输入有效数值';
  if(v.rangeUnderflow||v.rangeOverflow)return '数值超出允许范围';
  if(v.stepMismatch)return '数值步长不符合要求';
  return input.validationMessage;
}
```

## 3. 用 setCustomValidity 表达跨字段规则

最大值不得小于最小值属于两个字段之间的关系，单个 min 属性无法直接表达依赖。每次相关字段变化时重新计算错误；如果条件恢复合法，必须调用 setCustomValidity('') 清除旧错误，否则控件会持续无效。先确认两个数值都有效，再判断大小关系。

```html
<div>
  <fieldset><legend>数量范围</legend><label>最小值<input name="min" type="number" required></label><label>最大值<input name="max" type="number" required></label></fieldset>
</div>
```

```javascript
function validateRange(form){
  const min=form.elements.min,max=form.elements.max;
  const a=min.valueAsNumber,b=max.valueAsNumber;
  max.setCustomValidity(Number.isFinite(a)&&Number.isFinite(b)&&b<a?'最大值不能小于最小值':'');
}
```

## 4. 区分 checkValidity 和 reportValidity

checkValidity 返回布尔值并可能触发 invalid 事件；reportValidity 还请求浏览器展示校验反馈。常规输入期间只更新约束状态，不必每输入一个字符就弹出错误提示。用户提交时调用 reportValidity。若代码更改值，应主动同步依赖约束，因为程序化赋值不会自动触发 input 事件。

```html
<div>
  <button type="button" data-check>检查配置</button><output data-validity></output>
</div>
```

```javascript
function inspect(form){validateRange(form);return form.checkValidity();}
```

## 5. 正确处理 submit 与程序化提交

浏览器普通提交会先运行约束验证；无效表单可能根本不触发 submit 事件。需要在 input、change 和初始化时及时计算自定义约束。程序化触发提交使用 requestSubmit，而不是绕过校验及 submit 事件的 form.submit。为普通操作按钮明确 type=button。

```html
<div>
  <form id="config"><label>最小值<input name="min" type="number" min="0" required></label><label>最大值<input name="max" type="number" min="0" required></label><button type="submit">保存</button><button type="button" data-reset>重置</button></form>
</div>
```

```javascript
function bindRange(form){
  const life=new AbortController();
  const check=()=>validateRange(form);
  for(const type of ['input','change'])form.addEventListener(type,check,{signal:life.signal});
  form.addEventListener('reset',()=>queueMicrotask(check),{signal:life.signal});check();
  return ()=>life.abort();
}
```

## 6. 发送接口前构建类型正确的业务数据

通过原生约束后仍要按接口契约构造数据，例如邮箱字符串、整数 min 和 max。FormData 所有普通输入值都是字符串，不能直接当成数字发送。避免隐式 Number('') 得到 0，确保数值为安全整数并符合服务端范围。身份和权限由服务端负责。

```html
<div>
  <section><h3>保存配置</h3><p role="status" data-saving></p><button type="submit">提交设置</button></section>
</div>
```

```javascript
function configurationPayload(form){
  const min=form.elements.min.valueAsNumber,max=form.elements.max.valueAsNumber;
  if(!Number.isSafeInteger(min)||!Number.isSafeInteger(max)||min<0||max<min)throw new Error('无效的数量范围');
  return {email:form.elements.email.value,min,max};
}
```

## 7. 不让服务端错误永久阻塞字段

服务器可能返回邮箱已存在或区间超出账户权限。可以把字段错误回填到独立状态或 setCustomValidity，但使用后者必须在对应字段修改时清除。不要在跨字段验证中无意清掉仍然有效的服务端错误。下面将服务端错误单独显示，避免与本地关系校验共享一个 customError 槽位。

```html
<div>
  <label>邮箱<input name="email" type="email" aria-describedby="server-email-error"></label><p id="server-email-error" data-server-error="email"></p>
</div>
```

```javascript
function showServerErrors(form,errors){
  for(const node of form.querySelectorAll('[data-server-error]')){
    const field=node.dataset.serverError;
    node.textContent=typeof errors?.[field]==='string'?errors[field]:'';
  }
}
```

## 8. 请求期间锁定提交而不是整个数据模型

防止重复提交时可禁用提交按钮，但不要在构造 FormData 之前禁用所有输入，因为 disabled 控件不会参与数据提取。异步保存完成后应恢复按钮并区分已确认成功、服务端业务失败和网络结果未知。若允许编辑期间继续输入，应使用提交版本防止旧错误回填到新值。

```html
<div>
  <section><button type="submit" data-submit>保存</button><p role="status" data-result></p><p role="alert" data-request-error></p></section>
</div>
```

```javascript
function bindSubmit(form,save,report){
  let pending=false;const submit=form.querySelector('[data-submit]');
  form.addEventListener('submit',async event=>{
    event.preventDefault();if(pending)return;
    validateRange(form);if(!form.reportValidity())return;
    const payload=configurationPayload(form);pending=true;submit.disabled=true;
    try{await save(payload);report('保存成功');}
    catch{report('保存结果未确认，请检查配置状态');}
    finally{pending=false;submit.disabled=false;}
  });
}
```

## 9. 从用户行为覆盖校验回归

测试输入空字符串、非数字、负数、最大值小于最小值，再修改最小值使错误恢复。验证 Enter 提交、reset、程序化赋值和 requestSubmit。断言 max.validity.customError 在合法后变回 false。不要依赖浏览器原生提示的具体中文措辞，因为它可能受系统语言影响。

```html
<div>
  <section><h3>配置验收</h3><ol><li>非法区间不能提交</li><li>修正后清除自定义错误</li><li>服务端拒绝不会显示成功</li></ol></section>
</div>
```

```javascript
form.elements.min.value='10';form.elements.max.value='5';validateRange(form);
console.assert(form.elements.max.validity.customError);
form.elements.max.value='12';validateRange(form);
console.assert(!form.elements.max.validity.customError);
```

## 10. 明确客户端校验的安全边界

客户端校验可被绕过，服务器必须独立检查数据格式、权限、并发版本及业务约束。原生 API 的价值是提供合理的输入体验和统一的校验入口，不是安全防护。对于复杂表单可在同一校验服务中集中业务规则，再让原生字段约束承担适合它的部分。

```html
<div>
  <section><p>本地检查通过后仍需等待服务器确认。</p><output data-confirmed-version></output></section>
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

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-creator-weeks-performance-decline/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<!-- publisher:github-format=3 -->
