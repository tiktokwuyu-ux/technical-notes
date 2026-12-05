# Angular HttpClient 实战：函数式拦截器、请求上下文与统一异常处理

管理系统通常有多个业务模块调用同一套 HTTP 接口。如果每个组件分别设置请求头、统计加载状态和处理错误，网络逻辑会逐渐分散。Angular HttpClient 的函数式拦截器可以集中处理横切职责，而 HttpContext 则可以为单个请求传递不需要发送给服务器的策略。本文围绕请求追踪、加载指示、有限重试以及权限错误处理建立清晰的网络层边界。

下列代码块按各节独立展示，实际接入时应结合相应的样式、脚本或组件文件。

## 1. 建立网络层与组件的职责边界

组件只关心加载结果与业务错误，不应依赖某个拦截器内部的状态变量。拦截器适合处理请求级公共行为；例如为内部 API 增加请求头，不能把所有响应结构强行改造成同一种格式。下面的模板表示库存读取场景。

```html
<div>
  <section class="inventory-panel"><h2>库存管理</h2><button type="button" (click)="reload()">刷新</button><p role="status">{{ status() }}</p></section>
</div>
```

```typescript
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
@Injectable({ providedIn: 'root' })
export class InventoryApi {
  private readonly http = inject(HttpClient);
  list() { return this.http.get<unknown>('/api/inventory'); }
}
```

## 2. 注册函数式拦截器

独立启动配置中通过 provideHttpClient 和 withInterceptors 指定执行链。注册顺序影响请求处理顺序，也影响响应返回时的嵌套顺序。以下代码假定 requestTrace 和 loadingInterceptor 是已经定义好的函数式拦截器。

```html
<div>
  <main class="app-shell"><header>业务系统</header><router-outlet></router-outlet></main>
</div>
```

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { App } from './app';
import { requestTrace, loadingInterceptor } from './interceptors';
bootstrapApplication(App, { providers: [provideHttpClient(withInterceptors([requestTrace, loadingInterceptor]))] });
```

## 3. 通过 clone 创建修改后的请求

HttpRequest 的常用配置采用不可变模式，修改请求头时应调用 clone，而不是直接赋值。示例只给应用约定的相对 API 路径添加追踪头，并保留调用方已经提供的追踪标识。该标识用于诊断，不代表业务幂等键。

```html
<div>
  <section class="request-detail"><h2>请求诊断</h2><dl><dt>请求标识</dt><dd>由应用网络层生成</dd></dl></section>
</div>
```

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
export const requestTrace: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith('/api/') || req.headers.has('X-Request-ID')) return next(req);
  return next(req.clone({ setHeaders: { 'X-Request-ID': crypto.randomUUID() } }));
};
```

## 4. 通过 HttpContext 声明静默请求

后台定时同步不一定需要显示全局加载遮罩。使用 HttpContextToken 定义策略，调用方按需设置。它与 HTTP 请求头不同，不会直接作为网络字段发送。

```html
<div>
  <aside class="sync-indicator"><p role="status">后台同步不阻塞当前操作。</p></aside>
</div>
```

```typescript
import { HttpContext, HttpContextToken, HttpClient } from '@angular/common/http';
export const SILENT_REQUEST = new HttpContextToken<boolean>(() => false);
export function refreshSilently(http: HttpClient) {
  return http.get<unknown>('/api/inventory', { context: new HttpContext().set(SILENT_REQUEST, true) });
}
```

## 5. 并发加载采用计数而非布尔值

多个请求同时进行时，第一个完成不能让全局 loading 直接归零。通过计数维护活动请求数量，并在 finalize 中处理完成、错误和取消。该示例用 defer 确保每次实际订阅都独立增加计数。

```html
<div>
  <section class="network-status" aria-live="polite"><p>进行中的请求：{{ tracker.active() }}</p></section>
</div>
```

```typescript
import { inject, Injectable, signal } from '@angular/core';
import { HttpInterceptorFn } from '@angular/common/http';
import { defer, finalize } from 'rxjs';
import { SILENT_REQUEST } from './request-context';
@Injectable({ providedIn: 'root' })
export class LoadingTracker {
  private readonly count = signal(0);
  readonly active = this.count.asReadonly();
  begin() { this.count.update(n => n + 1); }
  end() { this.count.update(n => n - 1); }
}
export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const tracker = inject(LoadingTracker);
  if (req.context.get(SILENT_REQUEST)) return next(req);
  return defer(() => {
    tracker.begin();
    return defer(() => next(req)).pipe(finalize(() => tracker.end()));
  });
};
```

## 6. 错误映射不应吞掉原始失败

catchError 可以把 HTTP 错误转换为更明确的应用错误，但若返回一个虚构的空列表，就可能让调用方把失败误判为库存为零。拦截器可以记录或分类，最终仍让组件收到失败。

```html
<div>
  <section class="request-error"><p role="alert">读取库存失败，请稍后重试。</p><button type="button" (click)="reload()">重试</button></section>
</div>
```

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';
export const errorInterceptor: HttpInterceptorFn = (req, next) => next(req).pipe(
  catchError((error: unknown) => {
    if (error instanceof HttpErrorResponse) console.debug('HTTP failure', error.status);
    return throwError(() => error);
  })
);
```

## 7. 限制自动重试的请求范围

读取请求和写入请求的风险不同。以下示例仅对 GET 的暂时性错误启用有限重试，且只适用于业务确认可以重复读取的接口。对 429 应按服务端 Retry-After 等约束设计独立策略，不应简单提高重试频率。

```html
<div>
  <section class="read-recovery"><h2>库存读取恢复</h2><p>短暂连接故障时可重新读取库存，不自动重复提交订单。</p></section>
</div>
```

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { retry, throwError, timer } from 'rxjs';
export const readRetry: HttpInterceptorFn = (req, next) => {
  if (req.method !== 'GET' || !req.url.startsWith('/api/inventory')) return next(req);
  return next(req).pipe(retry({ count: 2, delay: (error, attempt) => {
    if (error instanceof HttpErrorResponse && [0, 502, 503, 504].includes(error.status)) return timer(250 * 2 ** (attempt - 1));
    return throwError(() => error);
  } }));
};
```

## 8. 认证状态与请求重试分离

401 表示当前请求缺少有效认证信息或认证已失效等情况，403 则可能是权限不足。不要对所有错误循环刷新 Token。若应用使用刷新机制，应避免刷新请求本身再次进入刷新流程，并对并发刷新做合并；Cookie 会话还需要独立处理 CSRF 防护。

```html
<div>
  <section class="auth-notice"><h2>会话需要确认</h2><p>当前操作未获得有效认证。</p><button type="button" (click)="signIn()">重新登录</button></section>
</div>
```

```typescript
import { HttpErrorResponse } from '@angular/common/http';
export function classifyHttpError(error: unknown): string {
  if (!(error instanceof HttpErrorResponse)) return 'unknown';
  if (error.status === 401) return 'authentication';
  if (error.status === 403) return 'forbidden';
  if (error.status === 0) return 'transport';
  return 'http';
}
```

## 9. 组件卸载时取消订阅

对不再需要的请求，应结束对应订阅。takeUntilDestroyed 可将订阅与组件生命周期绑定；取消订阅可以中止尚未完成的客户端 HTTP 请求，但不能保证已经到达服务端的写入操作被撤销。

```html
<div>
  <section class="inventory-summary"><h2>库存摘要</h2><p>离开页面时释放当前读取操作。</p></section>
</div>
```

```typescript
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { InventoryApi } from './inventory-api';
@Component({ selector: 'app-inventory-summary', template: '<h2>库存摘要</h2>' })
export class InventorySummary {
  private readonly api = inject(InventoryApi);
  private readonly destroyRef = inject(DestroyRef);
  load() { this.api.list().pipe(takeUntilDestroyed(this.destroyRef)).subscribe({ next: data => console.debug('received inventory', Array.isArray(data)), error: () => console.debug('load failed') }); }
}
```

## 10. 针对拦截器链编写可重复的测试

使用 HttpTestingController 验证请求头、静默策略以及错误传播。测试提供者应先注册正常 HttpClient 再注册测试后端。测试中不应该真实调用线上 API，也不应把测试成功误认为部署环境已经完成验证。

```html
<div>
  <section class="http-test-cases"><h2>网络层验证</h2><ul><li>内部请求包含追踪标识</li><li>外部资源请求不增加内部请求头</li><li>失败与取消后加载计数恢复</li></ul></section>
</div>
```

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpClient, provideHttpClient, withInterceptors } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { requestTrace } from './interceptors';
export function checkTraceInterceptor(): void {
  TestBed.configureTestingModule({ providers: [provideHttpClient(withInterceptors([requestTrace])), provideHttpClientTesting()] });
  const http = TestBed.inject(HttpClient);
  const mock = TestBed.inject(HttpTestingController);
  http.get('/api/inventory').subscribe();
  const req = mock.expectOne('/api/inventory');
  if (!req.request.headers.has('X-Request-ID')) throw new Error('missing trace header');
  req.flush([]);
  mock.verify();
}
```

## 总结

拦截器适合集中处理网络横切逻辑，但不能变成所有业务规则的存放位置。保持请求策略显式、错误不被吞掉、加载计数与订阅生命周期对称，并严格区分可安全重试的读取与有副作用的写入请求，才能构建可预测的 Angular 网络层。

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

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<!-- publisher:github-format=3 -->
