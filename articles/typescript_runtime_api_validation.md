# TypeScript 接口数据实战：unknown、类型守卫与运行时校验

前端调用接口时，为 response.json() 标注 TypeScript 类型不会自动校验服务器返回的数据。字段缺失、数值类型变化和嵌套对象结构错误都可能在运行时产生异常。本文以库存查询为例，将网络边界设为 unknown，通过类型守卫和解析函数建立可信数据，并把校验失败转换为明确的界面状态。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 区分类型声明与真实数据

接口类型描述应用期望的结构，但不能改变实际响应。应先把网络输入接收为 unknown，再验证字段。以下库存卡片只能在数量校验成功后展示数值。

```html
<div>
  <article class="stock-card"><h2 data-product-name>库存商品</h2><output data-stock-count>待加载</output></article>
</div>
```

```typescript
type Product = { id: string; name: string; stock: number };
async function readUnknown(response: Response): Promise<unknown> {
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const body: unknown = await response.json();
  return body;
}
```

## 2. 先判断对象边界

typeof null 的结果是 object，数组也属于对象。因此在读取字段之前应排除 null 和数组。守卫这里只用于 JSON 对象的结构检查，不把它当作判断任意 JavaScript 对象安全性的工具。

```html
<div>
  <section class="stock-response"><h2>响应检查</h2><p data-shape-status role="status">等待数据</p></section>
</div>
```

```typescript
function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}
```

## 3. 校验数值的业务范围

只判断 typeof value === number 无法排除 NaN、Infinity 或负数。库存应为非负安全整数；金额、百分比或权重则需要各自的领域约束，不能共用一条模糊的数字校验。

```html
<div>
  <section class="quantity-preview"><label>当前库存<output data-quantity>未确认</output></label><p data-quantity-error role="alert"></p></section>
</div>
```

```typescript
function isStock(value: unknown): value is number {
  return typeof value === 'number' && Number.isSafeInteger(value) && value >= 0;
}
```

## 4. 构建可读的记录解析函数

类型谓词由开发者保证正确性，编译器不会验证守卫是否真的检查了所有字段。对于接口边界，可以直接构造经过验证的 DTO，这样额外字段也不会不经处理地传播到组件。

```html
<div>
  <article class="product-preview"><h2 data-name></h2><p>编号：<span data-product-id></span></p><p>库存：<output data-stock></output></p></article>
</div>
```

```typescript
function parseProduct(value: unknown): Product {
  if (!isRecord(value) || typeof value.id !== 'string' || !value.id || typeof value.name !== 'string' || !isStock(value.stock)) {
    throw new TypeError('Invalid product payload');
  }
  return { id: value.id, name: value.name, stock: value.stock };
}
```

## 5. 数组响应逐条验证

Array.isArray 只验证容器，不验证其中的记录。对库存列表而言，静默丢弃非法记录可能造成统计错误，所以此处选择任意一条不合格就拒绝整批数据，并把错误交给上层处理。

```html
<div>
  <section class="stock-list"><h2>库存列表</h2><ul data-stock-items></ul><p data-list-error role="alert"></p></section>
</div>
```

```typescript
function parseProducts(value: unknown): Product[] {
  if (!Array.isArray(value)) throw new TypeError('Expected an array');
  return value.map((item: unknown) => parseProduct(item));
}
```

## 6. 处理可选字段和 null

字段缺失与显式 null 在接口中可能有不同含义。示例约定备注可缺失但如果存在必须是字符串；如果服务端允许 null，应在类型及解析函数中明确体现，而非使用非空断言绕过。

```html
<div>
  <article class="product-note"><h3>库存备注</h3><p data-note>暂无备注</p></article>
</div>
```

```typescript
type ProductWithNote = Product & { note?: string };
function parseProductWithNote(value: unknown): ProductWithNote {
  const product = parseProduct(value);
  if (!isRecord(value)) throw new TypeError('Invalid record');
  const note = value.note;
  if (note === undefined) return product;
  if (typeof note !== 'string') throw new TypeError('Invalid note');
  return { ...product, note };
}
```

## 7. 在网络层统一建立可信边界

组件无需反复判断 stock 是否为数字。API 模块完成 HTTP 状态处理、JSON 读取和结构校验，之后才将明确类型交给展示层。错误提示应避免直接展示内部服务响应。

```html
<div>
  <section class="inventory-actions"><button type="button" data-refresh>刷新库存</button><p data-load-status role="status"></p></section>
</div>
```

```typescript
async function loadProducts(signal: AbortSignal): Promise<Product[]> {
  const response = await fetch('/api/products', { signal });
  return parseProducts(await readUnknown(response));
}
```

## 8. 错误对象也来自 unknown

catch 中捕获的值可能是 Error、字符串或其他对象。使用 instanceof Error 获取常见错误描述，但向用户显示的内容应按业务分类映射；不要直接把任意对象拼进 HTML。

```html
<div>
  <aside class="inventory-error"><p data-error role="alert"></p><button type="button" data-retry>重新加载</button></aside>
</div>
```

```typescript
function describeFailure(error: unknown): string {
  if (error instanceof DOMException && error.name === 'AbortError') return '请求已取消';
  if (error instanceof TypeError) return '数据读取或校验失败';
  return '暂时无法加载库存';
}
```

## 9. 校验通过仍需安全渲染

字符串通过类型校验不代表可以当成 HTML 使用。展示商品名称应使用 textContent 或框架默认的转义插值。授权、价格和库存扣减依然需要由服务端进行最终判断。

```html
<div>
  <article class="safe-stock"><h2 data-safe-name></h2><output data-safe-stock></output></article>
</div>
```

```typescript
function renderProduct(root: HTMLElement, product: Product): void {
  const name = root.querySelector('[data-safe-name]');
  const stock = root.querySelector('[data-safe-stock]');
  if (name) name.textContent = product.name;
  if (stock) stock.textContent = String(product.stock);
}
```

## 10. 用非法输入反向验证契约

测试解析函数时应构造 null、缺失字段、字符串数字、负数、超出安全整数范围和合法零库存。以下是可直接执行的断言示例，不代表已运行过完整项目的测试。

```html
<div>
  <section class="contract-checks"><h2>接口契约验证</h2><ul><li>零库存属于合法结果</li><li>字符串数字不自动转换</li><li>非法记录阻止整批展示</li></ul></section>
</div>
```

```typescript
function checkProductContract(): void {
  if (parseProduct({ id: 'p1', name: '配件', stock: 0 }).stock !== 0) throw new Error('zero rejected');
  for (const invalid of [null, {}, { id: 'p1', name: '配件', stock: '5' }, { id: 'p1', name: '配件', stock: -1 }]) {
    let rejected = false;
    try { parseProduct(invalid); } catch { rejected = true; }
    if (!rejected) throw new Error('invalid payload accepted');
  }
}
```

## 总结

TypeScript 的静态类型应建立在可信的运行时数据之上。将 unknown 限制在输入边界，通过解析函数明确结构、范围和可选字段规则，再让组件消费验证后的模型，比在整个项目中散布 as 类型断言更可维护。

- 从党性入手 抓住作风问题本质
- 暴雨暴雪来了！大降温
- 小区禁止外卖上楼 机器人送1次0.99元
- 世界最快高铁列车完成设计定型
- 甲亢哥现身上海跳闪身步
- 国乒将与日本争冠
- “山野系男明星”越来越多
- L-15E高级教练机“回娘家”
- 独居女孩遇害：房东2天后发现异常报警
- 国务院安委会对福建隧道火灾挂牌督办
- 女明星不一定要穿裙子一样漂亮
- 日常接触购物小票会致癌？谣言
- “大巴司机开小门逃跑 没通知乘客”
- 王楚钦爆冲名场面
- 7岁女童叼风车摔倒 木棍直插脖颈
- 重卡女司机在长沙开嗓 唱进全国十强
- 娜扎被裙子勒红了
- 南京通报“女子怀疑大爷偷拍”
- 陆军特战队超萌小摩托全网求同款
- 李乃文：我算计朱瞻基 我是计算基
- 甲亢哥现身上海外滩打太极
- 田曦薇红毯造型像把丝巾裹身上
- 卡卡现身重庆 球迷扛20多斤相框追星
- 这些证书能抵个税
- 娜扎红毯被喊全名的反应
- 物业费涨价 业主该不该交
- 小区飘下大量百元钞票 目击者发声
- 比尔盖茨炮轰马斯克
- 长沙气温狂飙至30℃ 12月穿短袖
- 王楚钦神仙球
- 尖叫之夜田曦薇姜珮瑶撞衫
- 22岁男生爬山失联28天家属发声
- 国乒8-1击败德国队
- 80孃孃团：把生活过成自己喜欢的样子
- 盖茨：AI抢饭碗不是危言耸听
- 已有车主收到特斯拉FSD推送
- 浙江发现万年云湖遗址
- 林允造型被调侃像扑棱蛾子
- 赛前张雪儿子宣誓忘词 台下欢呼打气
- 遇害华人厨师家属发声：捐献其器官
- 薛之谦确诊单耳疲劳性失聪
- 张雨霏打破100米蝶泳短池亚洲纪录
- 22岁男子网购石膏粉自制牙套被卡
- 沈腾和白鹿像过年来串亲戚的
- 尖叫之夜杨紫C位
- 我们可能低估了周杰伦的赚钱能力
- 田曦薇尖叫之夜第三套造型
- 曾加价也要买的国产大众CC正式停产
- 林诗栋蒯曼3比0横扫德国组合
- 美国今年麻疹确诊病例接近7000例

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-new-creator-coaching-payback-period/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-platforms-disagree/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-agency-handle-creator-live-violation/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-funnel-from-lead-to-join/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<!-- publisher:github-format=3 -->
