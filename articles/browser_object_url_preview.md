# 浏览器本地文件预览实战：Blob URL 生命周期、图片解码与内存释放

管理后台经常允许用户选择多张图片并在提交前检查内容。若反复通过 FileReader 生成 Base64 字符串，预览数据会与文件本身一起驻留在应用状态中；如果采用 Blob URL 却忘记释放，也会在长时间编辑中积累资源。本文实现一个只在本地预览的图片选择器，不包含上传功能。各节 HTML 是界面独立片段；JavaScript 从文件校验逐步扩展到预览管理。

## 1. 选择 Blob URL 而不是把二进制编码进状态

File 是 Blob 的子类，可直接交给 URL.createObjectURL 生成浏览器内部引用。这个 URL 不是服务器路径，也不能跨会话当成永久文件地址。相比 Base64，它不需要先把整个文件转换为可显示的字符串；但仍然持有底层资源，因此创建和释放应当有配对关系。组件状态适合保存 File、预览地址、文件身份和处理状态，不应把预览字符串发送给后端当成附件。

```html
<div>
  <label>选择待预览图片 <input type="file" accept="image/png,image/jpeg,image/webp" multiple data-picker></label>
  <p data-picker-help>文件仅用于本地查看</p>
</div>
```

```javascript
function createPreviewEntry(file) {
  return { id: crypto.randomUUID(), file, url: URL.createObjectURL(file), state: 'loading' };
}
function releaseEntry(entry) {
  URL.revokeObjectURL(entry.url);
}
```

## 2. 在创建预览前检查文件约束

accept 属性主要帮助文件选择器筛选，不是安全校验。File.type 可能为空或不准确，前端文件校验只能作为交互反馈。需要为单文件大小、文件数量及当前批次总大小建立约束，防止用户误选非常大的文件集合。解码之后仍然要检查真实像素数量，因为压缩文件很小不代表解码内存也小。实际上传时服务端必须重新验证内容与格式。

```html
<div>
  <section aria-label="文件约束">
    <p>支持 JPEG、PNG、WebP</p>
    <ul data-file-errors></ul>
  </section>
</div>
```

```javascript
function validateFiles(files, { allowed, maxCount, maxBytes, maxTotalBytes }) {
  const errors = [];
  if (files.length > maxCount) errors.push('文件数量超过限制');
  let total = 0;
  for (const file of files) {
    total += file.size;
    if (!allowed.has(file.type)) errors.push(`${file.name}：类型不受支持`);
    if (file.size === 0 || file.size > maxBytes) errors.push(`${file.name}：大小不符合要求`);
  }
  if (total > maxTotalBytes) errors.push('文件总大小超过限制');
  return errors;
}
```

## 3. 正确处理图片异步解码

将 src 赋值之后，图片并不是立即就具备自然尺寸。需要等待 load 或调用 decode()，再读取 naturalWidth 和 naturalHeight。若同一个节点被快速替换，较早的解码 Promise 可能在较晚的选择之后结束。下面独立使用 Image 实例执行解码，让每次文件处理持有自身 URL；外层需要判断该条目是否仍属于当前选择，避免旧结果覆盖新界面。

```html
<div>
  <figure>
    <img data-preview-image alt="待确认的本地图片">
    <figcaption data-image-dimensions></figcaption>
  </figure>
</div>
```

```javascript
async function decodeEntry(entry, maxPixels) {
  const image = new Image();
  image.src = entry.url;
  await image.decode();
  const width = image.naturalWidth;
  const height = image.naturalHeight;
  if (!width || !height || width * height > maxPixels) {
    throw new Error('图片尺寸超出预览限制');
  }
  return { width, height };
}
```

## 4. 为选择批次建立版本号

用户在大图片解码过程中重新选择文件时，旧任务不能继续把处理结果写入界面。管理器保存一个递增版本号，重新选择时先释放旧资源并使旧批次失效；每次异步结束都校验版本与条目身份。被释放的 Blob URL 可能使原解码任务失败，所以捕获异常之后也必须先判定条目是否仍有效。仅仅在成功分支加入检查并不能阻止旧错误覆盖当前状态。

```html
<div>
  <section aria-label="选择结果">
    <output data-selection-status aria-live="polite"></output>
    <ul data-preview-list></ul>
  </section>
</div>
```

```javascript
class PreviewStore {
  constructor(render, maxPixels) {
    this.render = render;
    this.maxPixels = maxPixels;
    this.version = 0;
    this.entries = new Map();
  }
  isCurrent(entry, version) {
    return this.version === version && this.entries.get(entry.id) === entry;
  }
  clear() {
    this.version++;
    const old = [...this.entries.values()];
    this.entries.clear();
    for (const entry of old) releaseEntry(entry);
    this.render([]);
  }
  async replace(files) {
    this.clear();
    const version = this.version;
    for (const file of files) {
      const entry = createPreviewEntry(file);
      this.entries.set(entry.id, entry);
    }
    this.render([...this.entries.values()]);
    for (const entry of [...this.entries.values()]) {
      if (!this.isCurrent(entry, version)) continue;
      try {
        const dimensions = await decodeEntry(entry, this.maxPixels);
        if (!this.isCurrent(entry, version)) continue;
        Object.assign(entry, dimensions, { state: 'ready' });
      } catch (error) {
        if (!this.isCurrent(entry, version)) continue;
        releaseEntry(entry);
        Object.assign(entry, { state: 'error', error: String(error) });
      }
      this.render([...this.entries.values()]);
    }
  }
  remove(id) {
    const entry = this.entries.get(id);
    if (!entry) return;
    this.entries.delete(id);
    releaseEntry(entry);
    this.render([...this.entries.values()]);
  }
}
```

## 5. 渲染文件名时避免解释为 HTML

文件名是用户可控制的文本，在页面上展示时不应拼接进 innerHTML。使用 textContent 和 DOM 节点方法可以避免把尖括号或引号解析为标记。预览地址由浏览器 API 生成，渲染时只对 ready 条目设置 src；错误条目则提供清晰说明。这里保留删除按钮的焦点身份，列表整体重绘时实际项目还应在删除后将焦点移动到合理的相邻控件。

```html
<div>
  <ul data-preview-list aria-label="图片预览列表"></ul>
  <p data-empty-state>尚未选择文件</p>
</div>
```

```javascript
function renderPreviewList(list, entries, onRemove) {
  const fragment = document.createDocumentFragment();
  for (const entry of entries) {
    const li = document.createElement('li');
    const name = document.createElement('p');
    name.textContent = entry.file.name;
    li.append(name);
    if (entry.state === 'ready') {
      const img = document.createElement('img');
      img.src = entry.url;
      img.alt = `预览：${entry.file.name}`;
      img.width = Math.min(entry.width, 160);
      const info = document.createElement('small');
      info.textContent = `${entry.width} × ${entry.height}`;
      li.append(img, info);
    } else {
      const status = document.createElement('p');
      status.textContent = entry.state === 'error' ? entry.error : '正在解码';
      li.append(status);
    }
    const remove = document.createElement('button');
    remove.type = 'button';
    remove.textContent = '移除';
    remove.setAttribute('aria-label', `移除 ${entry.file.name}`);
    remove.addEventListener('click', () => onRemove(entry.id));
    li.append(remove);
    fragment.append(li);
  }
  list.replaceChildren(fragment);
}
```

## 6. 不要在图片 load 后立即撤销预览地址

某些简单示例会在 img.onload 中立即 revokeObjectURL，这对于只需要一次加载的内部处理可能够用，但对用户还要点击查看、另存或重新加载的预览并不合适。资源应在该条目不再向用户暴露时释放。一个条目若同时被缩略图与大图查看器使用，应由同一个所有者管理，移除条目前关闭查看器；不要让两个组件各自创建和销毁同一个引用。

```html
<div>
  <dialog data-viewer>
    <figure><img data-full-preview alt="原始图片预览"></figure>
    <form method="dialog"><button>关闭预览</button></form>
  </dialog>
</div>
```

```javascript
function openViewer(dialog, entry) {
  if (entry.state !== 'ready') return;
  const image = dialog.querySelector('img');
  image.src = entry.url;
  dialog.dataset.entryId = entry.id;
  dialog.showModal();
}
function closeViewer(dialog) {
  if (dialog.open) dialog.close();
  dialog.querySelector('img').removeAttribute('src');
  delete dialog.dataset.entryId;
}
```

## 7. 处理重复选择相同文件

input 的 change 事件通常只在文件选择发生变化时触发。如果用户删除某个文件后想重新选择同一文件，保留原始 input 值可能导致事件不触发。将 FileList 复制为数组以后清空 input.value，使管理器独立持有文件引用。对于新选择不符合约束的情况，此处保留上一批合法预览，只显示错误；这种规则要与界面提示一致。

```html
<div>
  <input type="file" multiple accept="image/png,image/jpeg,image/webp" data-choose>
  <button type="button" data-clear>清空所有预览</button>
  <p role="alert" data-input-error></p>
</div>
```

```javascript
function bindPicker(input, store, constraints, showError) {
  const onChange = () => {
    const files = Array.from(input.files ?? []);
    input.value = '';
    if (!files.length) return;
    const errors = validateFiles(files, constraints);
    showError(errors.join('；'));
    if (!errors.length) void store.replace(files);
  };
  input.addEventListener('change', onChange);
  return () => input.removeEventListener('change', onChange);
}
```

## 8. 需要缩略图时才进行二次编码

HTML 图片设置较小的显示宽度不会自动减少源图片的解码成本。如果需要生成真正较小的预览，可以使用 createImageBitmap 和 Canvas 缩放后输出 Blob。编码类型与质量不是绝对保证，调用方需要检查输出结果。生成缩略图的地址同样需要回收；如果只是临时查看少量图片，不一定值得增加这一层复杂度。下面只返回 Blob，不在函数内部创建预览 URL。

```html
<div>
  <section aria-label="缩略图设置">
    <label>缩略图最长边 <input type="number" min="32" max="512" value="256" data-thumbnail-size></label>
    <output data-thumbnail-result></output>
  </section>
</div>
```

```javascript
async function makeThumbnail(file, maxSide) {
  if (!Number.isInteger(maxSide) || maxSide < 1) throw new RangeError('无效尺寸');
  const bitmap = await createImageBitmap(file);
  try {
    const ratio = Math.min(1, maxSide / Math.max(bitmap.width, bitmap.height));
    const canvas = document.createElement('canvas');
    canvas.width = Math.max(1, Math.round(bitmap.width * ratio));
    canvas.height = Math.max(1, Math.round(bitmap.height * ratio));
    const context = canvas.getContext('2d');
    if (!context) throw new Error('无法创建画布');
    context.drawImage(bitmap, 0, 0, canvas.width, canvas.height);
    return await new Promise((resolve, reject) => {
      canvas.toBlob(blob => blob ? resolve(blob) : reject(new Error('编码失败')), 'image/webp', 0.8);
    });
  } finally { bitmap.close(); }
}
```

## 9. 组件退出时清理全部资源

单页应用路由切换不一定销毁整个 document，因此不能依赖浏览器在页面关闭时自动回收 URL。页面级管理器需要返回 dispose 方法，移除事件监听、关闭查看器并清空预览。若路由采用缓存，离开时是否保留预览由产品规则决定，但所有权不能消失：缓存淘汰时仍应调用清理函数。以下组合代码通过参数注入元素和限制，不依赖全局选择器。

```html
<div>
  <section data-preview-root>
    <label>添加图片 <input type="file" multiple data-picker></label>
    <button type="button" data-clear>清空</button>
    <p role="alert" data-error></p><ul data-list></ul>
  </section>
</div>
```

```javascript
function mountPreview(root, constraints, dialog) {
  const input = root.querySelector('[data-picker]');
  const list = root.querySelector('[data-list]');
  const clear = root.querySelector('[data-clear]');
  const store = new PreviewStore(entries => {
    if (dialog?.open && !entries.some(e => e.id === dialog.dataset.entryId)) closeViewer(dialog);
    renderPreviewList(list, entries, id => {
      if (dialog?.dataset.entryId === id) closeViewer(dialog);
      store.remove(id);
    });
  }, constraints.maxPixels);
  const unbind = bindPicker(input, store, constraints, text => {
    root.querySelector('[data-error]').textContent = text;
  });
  const reset = () => { if (dialog) closeViewer(dialog); store.clear(); };
  clear.addEventListener('click', reset);
  return () => {
    unbind();
    clear.removeEventListener('click', reset);
    reset();
  };
}
```

## 10. 检查内存与快速切换的回归问题

浏览器内存诊断不能只看 JavaScript 堆，因为图片解码缓冲区可能由浏览器其他内部资源管理。先通过包装 createObjectURL 与 revokeObjectURL 的测试依赖统计资源生命周期，再结合开发者工具观察多次选择、删除和路由切换后的内存趋势。测试中应包含损坏图片、连续选择、删除正在解码的条目、清空后重新选择及同名不同文件。以下计数器适合独立单元测试，不需要修改全局 URL 对象。

```html
<div>
  <section aria-label="资源验收">
    <dl><dt>创建次数</dt><dd data-created></dd><dt>释放后仍持有</dt><dd data-live></dd></dl>
  </section>
</div>
```

```javascript
function trackedUrls(api = URL) {
  const live = new Set();
  return {
    create(blob) {
      const url = api.createObjectURL(blob);
      live.add(url);
      return url;
    },
    release(url) {
      api.revokeObjectURL(url);
      live.delete(url);
    },
    count: () => live.size
  };
}
// 在测试版本中将 createPreviewEntry/releaseEntry 的 URL 操作注入此对象，
// 完成 clear 或 dispose 后断言 count() === 0。
```

## 总结

Blob URL 预览的关键不只是创建地址，而是明确资源所有者、解码状态和销毁时机。文件约束、批次版本、渲染安全与路由清理组合起来，才能使长时间使用的文件编辑器保持稳定。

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

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<!-- publisher:github-format=3 -->
