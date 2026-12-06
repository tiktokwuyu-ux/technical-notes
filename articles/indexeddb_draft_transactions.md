# IndexedDB 编辑器草稿实战：事务提交、版本升级与页面恢复

工单编辑页可能包含较长的文字和复杂选项。用户误关页面或网络断开时，只有保存在组件状态中的内容无法恢复。IndexedDB 能保存结构化对象，但 request 成功不代表事务已经提交。本文为纯文本工单编辑器设计本地草稿存储，重点处理事务、写入顺序、版本升级及恢复确认。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 确定草稿身份和存储范围

草稿应以账户、文档 ID 和表单版本共同确定，避免共享浏览器上另一个账户看到前一账户数据。对于新建工单可生成本地草稿 ID。草稿不是服务端已提交工单；需要在界面明确区分本地保存与服务器保存状态。

```html
<div>
  <section><h2>工单编辑</h2><label>标题<input name="title"></label><p role="status" data-draft-state></p></section>
</div>
```

```javascript
function draftKey(accountId,documentId){return [accountId,documentId];}
```

## 2. 在版本升级事务中建立对象仓库

对象仓库、索引等结构只能在 versionchange 事务中创建或修改。数据库打开时若其他标签页仍持有旧版本连接，升级可能 blocked。旧连接收到 versionchange 应关闭；新页面显示关闭其他编辑页的提示，而不是无限重新打开数据库。

```html
<div>
  <section role="status"><p data-db-state>正在初始化本地草稿</p><button type="button" data-reopen>重新连接</button></section>
</div>
```

```javascript
function openDraftDatabase(onBlocked){
  return new Promise((resolve,reject)=>{
    const req=indexedDB.open('ticket-drafts',2);
    req.onupgradeneeded=()=>{
      const db=req.result;
      if(!db.objectStoreNames.contains('drafts'))db.createObjectStore('drafts',{keyPath:['accountId','documentId']});
    };
    req.onblocked=onBlocked;
    req.onerror=()=>reject(req.error);
    req.onsuccess=()=>{const db=req.result;db.onversionchange=()=>db.close();resolve(db);};
  });
}
```

## 3. 等待整个事务完成再提示保存成功

IDBRequest 的 success 只说明该请求在事务内成功，之后其他请求仍可能导致整个事务回滚。保存函数应等待 tx.complete，abort 时拒绝 Promise。不要在事务内部等待与 IndexedDB 无关的异步网络操作，否则事务可能自动结束。创建请求后立即注册事务结果处理器。

```html
<div>
  <output data-save-status aria-live="polite">草稿尚未保存</output>
</div>
```

```javascript
function putDraft(db,record){
  return new Promise((resolve,reject)=>{
    const tx=db.transaction('drafts','readwrite');
    tx.oncomplete=()=>resolve();
    tx.onabort=()=>reject(tx.error??new Error('草稿事务取消'));
    tx.objectStore('drafts').put(record);
  });
}
```

## 4. 草稿快照必须是可序列化的业务数据

不要直接保存 DOM 节点或框架响应式代理。对于普通工单字段，显式提取字符串及选项数组，保留空字符串与未填写的区别。文件输入不属于本例恢复范围；若持久化文件，需要单独的容量、隐私和清理策略。复选框必须保存 checked，而不能只读取 value。

```html
<div>
  <form data-editor><label>主题<input name="title"></label><label>内容<textarea name="body"></textarea></label><label><input type="checkbox" name="urgent">紧急</label></form>
</div>
```

```javascript
function captureFields(form){
  return {title:form.elements.title.value,body:form.elements.body.value,urgent:form.elements.urgent.checked};
}
```

## 5. 串行写入并区分编辑版本与持久化版本

输入事件可防抖，但一次旧保存可能尚未完成，用户又修改字段。使用串行 Promise 队列写入快照；保存完成时只在其 revision 等于当前 revision 时展示“已保存”。当存储失败时，应保持 dirty 状态并允许再次保存，不让拒绝的 Promise 永久阻断队列。

```html
<div>
  <section><p role="status" data-state></p><button type="button" data-save>立即保存草稿</button></section>
</div>
```

```javascript
function makeDraftWriter(db,report){
  let tail=Promise.resolve(),version=0,saved=0;
  return {
    edit(){version++;report('尚有未保存修改');},
    save(record){
      const revision=version;
      const snapshot=structuredClone({...record,updatedAt:Date.now()});
      const task=tail.catch(()=>{}).then(()=>putDraft(db,snapshot));
      tail=task;
      return task.then(()=>{saved=revision;if(saved===version)report('本地草稿已保存');},error=>{report('本地保存失败');throw error;});
    },
    dirty:()=>saved!==version
  };
}
```

## 6. 恢复前检查草稿版本与远程数据冲突

如果服务端工单在其他设备更新，直接恢复本地旧字段可能覆盖新数据。记录草稿基于的远程 revision，并在加载服务器数据后比较。显示恢复选项或差异，不自动覆盖已在当前页面输入的内容。表单 schemaVersion 不兼容时需要转换或丢弃提示。

```html
<div>
  <section role="alert"><h3>发现本地草稿</h3><p data-draft-time></p><button type="button" data-restore>恢复草稿</button><button type="button" data-keep-server>保留服务器内容</button></section>
</div>
```

```javascript
function restoreDecision(draft,remoteRevision,schemaVersion){
  if(!draft)return 'none';
  if(draft.schemaVersion!==schemaVersion)return 'migration-required';
  return draft.baseRevision===remoteRevision?'offer-restore':'conflict';
}
```

## 7. 读取和删除同样等待事务结束

读取使用 readonly 事务，事务结束后再向调用方返回结果。删除草稿通常发生在工单真正提交成功以后，不能在发送网络请求时就删除。若本地删除失败，可以记录待清理状态并重新尝试，不要把服务器已经成功的工单改成失败。

```html
<div>
  <section><button type="button" data-submit>正式提交工单</button><button type="button" data-discard>放弃本地草稿</button></section>
</div>
```

```javascript
function readOrDelete(db,key,remove=false){
  return new Promise((resolve,reject)=>{
    const tx=db.transaction('drafts',remove?'readwrite':'readonly');
    const store=tx.objectStore('drafts');
    const req=remove?store.delete(key):store.get(key);
    tx.oncomplete=()=>resolve(req.result);
    tx.onabort=()=>reject(tx.error??new Error('事务取消'));
  });
}
```

## 8. 处理配额不足和私密浏览模式

IndexedDB 可用性、配额和清理策略因浏览器而异，不能承诺永久保留草稿。QuotaExceededError 等异常要显示真实状态，允许用户复制文字或导出本地文件。不要为了释放空间无差别删除其他账户或其他业务的数据库；草稿保留期限应由业务定义。

```html
<div>
  <section role="alert"><p>本地存储不可用时，请保留编辑内容。</p><button type="button" data-export>导出文本</button></section>
</div>
```

```javascript
async function estimateStorage(){
  if(!navigator.storage?.estimate)return null;
  const {usage,quota}=await navigator.storage.estimate();
  return {usage,quota};
}
```

## 9. 测试事务回滚与连续编辑

测试在同一个 readwrite 事务中先写入合法草稿，再执行违反约束的请求或主动 abort，断言旧记录没有被部分覆盖。另测写入中继续输入、关闭旧版数据库连接和恢复冲突。页面测试不应只检查 input 值，而应重新打开数据库读取最后一个成功提交的快照。

```html
<div>
  <section><h3>草稿恢复验收</h3><ol><li>编辑后保存</li><li>重新打开页面恢复</li><li>事务失败时不显示已保存</li></ol></section>
</div>
```

```javascript
const tx=db.transaction('drafts','readwrite');
tx.objectStore('drafts').put(testRecord);
tx.abort(); // 测试代码随后读取原记录，验证未提交的修改不存在。
```

## 10. 页面离开不能依赖最后一刻异步保存

beforeunload 或 pagehide 不保证任意异步数据库操作完成。应该在正常编辑期间及时保存，显式保存按钮等待事务；页面仍有未保存修改时按需提示。卸载时停止定时器并清除监听器，已提交事务正常结束后关闭数据库。可靠草稿设计依赖提前持久化，而不是退出事件的侥幸执行。

```html
<div>
  <section><p role="status" data-leave-state></p><button type="button" data-save-and-leave>保存并离开</button></section>
</div>
```

```javascript
async function saveAndLeave(writer,record,navigate){await writer.save(record);if(!writer.dirty())navigate();}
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

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<!-- publisher:github-format=3 -->
