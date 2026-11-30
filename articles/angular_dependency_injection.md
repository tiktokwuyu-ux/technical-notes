# Angular 依赖注入实战：服务作用域、InjectionToken 与可替换架构

大型 Angular 应用中，一个组件可能依赖 API、权限、配置和日志服务。如果组件直接创建这些对象，测试和环境切换会变得困难。Angular 依赖注入让实例创建与使用分离。本文围绕工作台通知服务介绍提供者、注入令牌及实例生命周期。

## 1. 把业务依赖与展示分离

通知组件只需要读取记录和发送已读操作，不需要知道具体是 HTTP 接口还是测试数据源。

```html
<div>
  <section><h2>通知中心</h2><p>显示工作区消息</p></section>
</div>
```

```ts
export interface NoticeRepository {
  list(): Promise<Notice[]>;
  markRead(id: string): Promise<void>;
}
```

## 2. 为接口创建运行时令牌

TypeScript interface 会在编译后消失，不能直接充当 Angular 注入键。使用 InjectionToken 为接口建立运行时身份。

```html
<div>
  <p role="status">{{ status }}</p>
</div>
```

```ts
import { InjectionToken } from '@angular/core';
export const NOTICE_REPOSITORY = new InjectionToken<NoticeRepository>('NoticeRepository');
```

## 3. 通过 useClass 配置实现

提供者可以把令牌映射到具体实现。组件依赖抽象契约，实际实例由注入器管理。

```html
<div>
  <ul>@for (notice of notices; track notice.id) { <li>{{ notice.title }}</li> }</ul>
</div>
```

```ts
@Injectable()
export class HttpNoticeRepository implements NoticeRepository {
  // 在此实现 list 和 markRead，封装 HTTP 调用。
}
// 应用 providers 中配置：
{ provide: NOTICE_REPOSITORY, useClass: HttpNoticeRepository }
```

## 4. 在组件中使用 inject

inject 可以在 Angular 创建对象时的注入上下文中使用，例如字段初始化器。它不能任意放在之后触发的普通回调中调用。

```html
<div>
  <button type="button" (click)="refresh()">刷新通知</button>
</div>
```

```ts
private readonly repository = inject(NOTICE_REPOSITORY);
async refresh() { this.notices = await this.repository.list(); }
```

## 5. 选择应用级或组件级作用域

应用级服务适合共享会话和通用能力。组件级 providers 可以为每个独立编辑面板创建单独实例，并随该组件的生命周期结束。

```html
<div>
  <section><app-notice-panel /><app-notice-panel /></section>
</div>
```

```ts
@Component({ selector: 'app-notice-panel', providers: [NoticeSelectionService], templateUrl: './notice-panel.html' })
export class NoticePanelComponent {}
```

## 6. 通过 useValue 注入只读配置

接口地址或功能策略可以作为明确的配置对象提供，不必在每个组件内部重复写字符串。注入并不会自动使对象不可变。

```html
<div>
  <p>当前通知刷新策略：{{ config.refreshLabel }}</p>
</div>
```

```ts
export const NOTICE_CONFIG = new InjectionToken<Readonly<NoticeConfig>>('NoticeConfig');
const provider = { provide: NOTICE_CONFIG, useValue: Object.freeze(environment.noticeConfig) };
```

## 7. 利用 useFactory 组合依赖

工厂提供者适合根据注入的配置创建实例。保持工厂简单，不要把昂贵初始化或不可控网络写入藏在实例构造阶段。

```html
<div>
  <section><h3>消息来源</h3><p>{{ sourceLabel }}</p></section>
</div>
```

```ts
const provider = {
  provide: NOTICE_REPOSITORY,
  useFactory: () => createNoticeRepository(inject(NOTICE_CONFIG), inject(HttpClient))
};
```

## 8. 使用 useExisting 避免重复实例

如果两个令牌表示同一服务实例，可以使用 useExisting 建立别名。useClass 则可能创建另一个实例，从而导致状态重复。

```html
<div>
  <output>{{ unreadCount }}</output>
</div>
```

```ts
const providers = [HttpNoticeRepository, { provide: NOTICE_REPOSITORY, useExisting: HttpNoticeRepository }];
```

## 9. 管理服务内部订阅生命周期

组件作用域服务可能拥有 Observable 订阅或外部事件。可以利用 DestroyRef 或 takeUntilDestroyed，使资源随对应注入上下文清理。

```html
<div>
  <p aria-live="polite">{{ connectionStatus }}</p>
</div>
```

```ts
private readonly destroyRef = inject(DestroyRef);
connect() {
  this.events.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(event => this.apply(event));
}
```

## 10. 利用替代提供者测试业务

测试不需要启动真实网络服务。将接口令牌替换为 fake 实现，验证组件如何处理正常结果、空数据和失败。

```html
<div>
  <section><p>{{ notices.length }} 条通知</p></section>
</div>
```

```ts
TestBed.configureTestingModule({ providers: [{ provide: NOTICE_REPOSITORY, useValue: fakeRepository }] });
expect(TestBed.inject(NOTICE_REPOSITORY)).toBe(fakeRepository);
```

## 总结

依赖注入的主要价值是明确实例所有权和可替换边界。使用类型化令牌、合理的提供者作用域及生命周期清理，可以让 Angular 服务在复杂项目中保持一致且便于测试。

- 保护好传承好利用好非物质文化遗产
- 中国人真是“走到哪种到哪”
- 05后女大学生反向代购月入6万多
- 圆满成功！神舟二十三号返回全记录
- 3名游客误入婚宴随礼300元入席
- 美国家长骑中国产三蹦子接孩子放学
- 金正恩将访华
- 李在明登山鞋底突然掉了
- “小蓝姐姐”谈美琪扮演者离世
- 黄景瑜800多万点赞神图
- 张杰：我洋气不了
- 谣言扰人心 正道定前程
- “日中永不再战之碑”最该立在东京
- 武汉市委书记调整
- 短剧男主角讨薪2000元
- 路人借吴磊自行车拍照未认出本人
- 女孩模仿男同学只能说一模一样
- 震撼画面！神二十三带回一条金色星河
- 免疫力长期低下 癌症风险会升高
- 今年前冬冷后冬暖
- 美国通胀的火烧到黄金身上
- 向鹏黄友政加盟德甲联赛
- 张本智和27拍极限对轰
- 为何推销电话总能“精准”打来
- 31名工人苯中毒24年后陷工伤认定困局
- 青稚白小纯 沙漠否认火锅局承认
- 世界第1松岛领衔日乒对阵埃及
- 何洁曾说艺人赚钱并不多
- 大城市正在拼命建机场
- 中国男篮不慌不行了
- 混团世界杯勒布伦兄弟出战
- 王楚钦：相信队友但不依赖队友
- 航天员在太空连摸鼻子都可能出错
- 杜特尔特将受审 已记不得家人名字
- IG官宣Assum离队
- 巴航天员吟诵“更上一层楼”获回应
- 航天员着陆后的第一顿热饭菜单
- 坏回暖真来了 南方多省将达30度
- 外国游客砍价 假装离开再求抹零
- 干部“卧底”送外卖 重点在真跑真干
- 混团世界杯：美国vs罗马尼亚
- 广州通报半挂车被拦司机攻击执法人员
- 考编培训乱象调查
- 金价反弹 有人一犹豫多掏近3000元
- 乘客静音车厢打掼蛋 乘务员未制止
- 手游《愤怒的小鸟》将重返中国大陆市场
- 中缅跨国马拉松要求选手须戴定位器
- 明星带货不一定真的是明星带货
- 十余家轮胎企业集体涨价
- 超5亿人爱上 户外运动为何如此火热

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-agency-turnover-revenue-gross-net-profit/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-live-cohost-chatting-tips/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-streamer-performance-decline-recovery-plan/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<https://www.yxtiktok.com/blog/tiktok-agency-one-on-one-streamer-support/>

<https://www.yxtiktok.com/blog/avoid-spam-repeated-dm-tiktok-agency-recruitment/>

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-manager-performance-kpis/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<!-- publisher:github-format=3 -->
