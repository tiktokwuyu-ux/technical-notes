# Next.js Route Handlers 实战：接口边界、参数校验与统一错误响应

在 Next.js 项目中，前端有时需要面向浏览器或外部客户端提供 HTTP 接口。Route Handlers 使用 Web 标准 Request 和 Response 对象处理请求。本文以工作记录接口为例，讨论路由定义、请求校验、权限、错误契约和可测试性。

## 1. 明确 HTTP 接口的职责

Route Handler 适合作为外部请求边界。内部数据访问函数不必为了在服务器使用而绕行同一应用的 HTTP 接口。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/fe110286a84374724bf24554b23aef731c10a2c7">
  <section><h2>工作记录</h2><p>通过统一接口读取和创建记录</p></section>
</div>
```

```text
app/api/records/route.ts
lib/records/service.ts
lib/auth/session.ts
```

## 2. 定义 GET 请求

GET 接口读取数据时仍需验证会话。返回字段应经过业务层筛选，不应直接序列化数据库中的全部列。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <ul>{records.map(item => <li key={item.id}>{item.title}</li>)}</ul>
</div>
```

```ts
export async function GET(request: Request) {
  const user = await authenticate(request);
  if (!user) return Response.json({ code: 'UNAUTHORIZED' }, { status: 401 });
  const records = await listVisibleRecords(user.id);
  return Response.json({ items: records });
}
```

## 3. 解析并验证查询参数

URLSearchParams 返回字符串或 null，不能直接作为数据库分页数量使用。限定整数范围，避免异常输入扩大查询负载。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c67ad9feb927a1c3c728a53bd04418c3bf624e63">
  <label>每页数量 <select value={limit} onChange={changeLimit}><option value="20">20</option><option value="50">50</option></select></label>
</div>
```

```ts
function parseLimit(url: URL) {
  const raw = url.searchParams.get('limit') ?? '20';
  const limit = Number(raw);
  if (!/^\d+$/.test(raw) || !Number.isInteger(limit) || limit < 1 || limit > 100) return null;
  return limit;
}
```

## 4. 正确处理 POST 请求体

request.json 可能因为无效 JSON 抛出异常。应先检查请求类型，再验证解析后的未知数据，不要直接断言为业务类型。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <form onSubmit={createRecord}><label>标题 <input name="title" required maxLength={120} /></label><button>创建</button></form>
</div>
```

```ts
let payload: unknown;
try { payload = await request.json(); }
catch { return Response.json({ code: 'INVALID_JSON' }, { status: 400 }); }
if (!isValidRecordInput(payload)) return Response.json({ code: 'INVALID_INPUT' }, { status: 422 });
```

## 5. 区分认证与资源授权

已登录用户不一定有权修改指定记录。资源查询必须包含用户或租户范围，权限判断不能依赖请求体中的 ownerId。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4f9a787a218b40a582497a6234eb752663a6306b">
  <section><p>当前工作区：{workspaceName}</p><button disabled={!canCreate}>新增记录</button></section>
</div>
```

服务端使用认证会话确定用户身份，再由权限服务校验资源范围。Cookie 认证的写入接口还应按部署环境处理 CSRF 风险。

## 6. 建立稳定的错误响应契约

前端需要稳定错误码而不是数据库异常字符串。将预期业务错误映射到合适 HTTP 状态，未知异常记录在服务端并返回一般性错误。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  {error && <p role="alert">{errorMessage(error.code)}</p>}
</div>
```

```ts
function conflict() {
  return Response.json({ code: 'RECORD_CONFLICT', message: '记录状态已变化' }, { status: 409 });
}
```

## 7. 为写入操作设计幂等边界

重复点击和网络重试可能产生多次请求。对于创建记录，可以使用服务端唯一约束或经校验的请求键，确保同一业务意图不重复创建。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cc161de407f18c17088cb3532b8784fb6cbe3fe9">
  <button type="submit" disabled={submitting}>{submitting ? '提交中' : '创建记录'}</button>
</div>
```

前端按钮禁用只是交互保护。服务器需在事务内验证幂等键与用户、请求内容的绑定，并明确冲突时返回的结果。

## 8. 明确响应缓存策略

含有用户数据的读取接口通常不应进入公共缓存。框架版本、路由配置和代理层都可能影响缓存，因此应明确声明所需行为。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/0e8282925a6a8a9c894c6e06617f6575ce9101e9">
  <p>数据更新时间：{updatedAt}</p><button onClick={reload}>刷新</button>
</div>
```

```ts
return Response.json({ items }, { headers: { 'Cache-Control': 'private, no-store' } });
```

## 9. 让前端区分网络与业务错误

fetch 在收到 HTTP 错误状态时通常仍会返回 Response。前端应根据状态和约定的响应体进行错误处理，避免把所有失败都描述为网络断开。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/097eae212646aab4eb3f7216f9e635b589692066">
  <section role="status">{loading ? '正在读取' : '读取结束'}</section>
</div>
```

```ts
const response = await fetch('/api/records');
const result = await response.json();
if (!response.ok) throw new ApiError(response.status, result.code);
```

## 10. 以 HTTP 边界进行验收

验证无凭据、权限不足、无效 JSON、非法分页、重复提交和正常数据。还要检查接口错误不会暴露 SQL、路径或内部凭据。

```jsx
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/ff03ff0cbae91e018fc6cb04c5e41e7c80a1b835">
  <dl><dt>请求状态</dt><dd>{status}</dd><dt>错误码</dt><dd>{code ?? '无'}</dd></dl>
</div>
```

测试时可以直接构造 Request 调用 handler，但还需要部署环境的集成测试验证代理、Cookie 和运行时配置。

## 总结

Route Handlers 的重点是清晰的 HTTP 契约。将身份校验、参数验证、数据访问和错误转换分离，并为写入操作建立服务端幂等保障，能够使 Next.js 接口在多种客户端场景下保持稳定。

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

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-live-awkward-silence-topic-switching/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/multi-country-tiktok-agency-team-language-allocation/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-offboarding-leads-handover/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<!-- publisher:github-format=3 -->
