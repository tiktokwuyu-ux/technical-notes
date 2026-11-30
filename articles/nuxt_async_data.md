# Nuxt useAsyncData 实战：服务端数据预取、请求去重与刷新控制

Nuxt 应用的页面往往需要在首次渲染时读取数据，并在客户端交互后重新请求。如果同一份数据分别在服务器和组件挂载阶段获取，容易造成重复访问和状态闪烁。本文以 Nuxt 3/4 的 useAsyncData 常用接口为基础，设计产品目录读取模块，重点讨论缓存键、错误恢复与请求边界。

## 1. 把数据读取与展示分离

列表页面先明确加载、成功、空状态和失败四种界面。组件不应依赖某个全局 loading 变量判断所有请求。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/76418c12ac0758d3987580462ce057d664688372">
  <section><h1>产品目录</h1><p>按分类浏览产品数据</p></section>
</div>
```

## 2. 使用 useAsyncData 组织读取

useAsyncData 返回 data、status、error 和刷新方法等响应式值。处理函数应返回可序列化且明确的数据，而不是依赖副作用改变其他状态。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/d20a4ef58f781077cdf42606deadb704e041699e">
  <ul><li v-for="product in data?.items ?? []" :key="product.id">{{ product.name }}</li></ul>
</div>
```

```vue
<script setup lang="ts">
type Product = { id: string; name: string };
const { data, status, error, refresh } = await useAsyncData('products', () => $fetch<{ items: Product[] }>('/api/products'));
</script>
```

## 3. 缓存键必须表达数据身份

多个调用使用相同 key 时可能共享状态，因此 key 应反映资源及参数。不同分类如果共享一个固定 key，就可能错误复用结果。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/cedc8253b2750a0b31800e5be4d570c6ac666958">
  <label>分类 <select v-model="category"><option value="all">全部</option><option value="hardware">硬件</option></select></label>
</div>
```

```ts
const category = ref('all');
const key = computed(() => `products:${category.value}`);
const { data } = await useAsyncData(key, () => $fetch('/api/products', { query: { category: category.value } }));
```

## 4. 为加载与错误建立独立界面

不要把 data 为 undefined 直接解释成没有记录。状态可能是尚未开始、请求中或失败。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/f7fb53f771a9cd0b32c7b7206177a5f51ac94d67">
  <p v-if="status === 'pending'" role="status">正在加载目录</p>
  <p v-else-if="error" role="alert">目录读取失败</p>
  <p v-else-if="status === 'success' && !data?.items.length">当前没有产品</p>
</div>
```

## 5. 使用 refresh 明确触发重新读取

管理员修改目录后，页面可以通过 refresh 获取当前 key 对应的最新结果。不要在 watchEffect 中同时反复调用 refresh 和修改其依赖。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/7cd950c7ae4dbe0fcf4eed58d3136e3d39070abb">
  <button type="button" :disabled="status === 'pending'" @click="refresh()">刷新列表</button>
</div>
```

## 6. 选择适合的请求去重策略

同一个 key 短时间触发多个读取时，dedupe 可控制重复执行策略。defer 适合已有读取时复用等待，cancel 适合希望取消或替代之前读取的情况。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/4759071e38859cf641eaf059b4a791d334cc119c">
  <p aria-live="polite">{{ status === 'pending' ? '正在更新数据' : '当前数据已就绪' }}</p>
</div>
```

```ts
const result = await useAsyncData('catalog-summary', () => $fetch('/api/catalog/summary'), { dedupe: 'defer' });
```

## 7. 避免把副作用放进数据处理函数

useAsyncData 的读取函数可能随导航或重新验证执行多次。写入订单、发送通知和增加业务计数不应放在读取处理函数里。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/893c790be6c761f08885628d340c77d3517298d1">
  <button type="button" @click="saveFavorite(product.id)">收藏产品</button>
</div>
```

收藏操作应使用独立写入函数，并在服务器确认成功后刷新对应数据。读取请求的去重不等于写入操作的幂等。

## 8. 缩小传给客户端的数据结构

列表只需要 ID、名称和展示状态时，不必返回整个后台商品对象。可在接口层裁剪字段，也可以使用 transform 对已授权的公开结果做转换。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/b79a134c126e9bd7f27da79f2a33bbad350b7ef1">
  <article v-for="item in data?.items ?? []" :key="item.id"><h3>{{ item.name }}</h3><p>{{ item.available ? '可用' : '暂不可用' }}</p></article>
</div>
```

真正的敏感字段过滤必须在服务端完成。客户端 transform 不能代替权限校验，也不能阻止接口原始响应被读取。

## 9. 处理服务器和浏览器的运行边界

首次页面渲染和客户端导航可能使用不同运行环境。不要在处理函数里无条件访问 window，也不要把私人服务凭据加入公开运行时配置。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/5687b48cf61c04b9e0b75d455ec8aede8ace71f6">
  <p>当前目录：{{ data?.label ?? '等待数据' }}</p>
</div>
```

需要基于用户会话的请求，应由可信服务端接口处理，并遵循应用的 Cookie 转发和认证契约。避免跨用户共享私人响应。

## 10. 验证同 key 调用与重复请求

测试分类切换、重复刷新、网络失败恢复和首次服务端渲染。使用浏览器 Network 检查是否发生不必要的重复请求，并核对每个 key 的数据身份。

```vue
<div id="https://github.com/tiktokwuyu-ux/technical-notes/commit/c0ec79cfc95bc481145d72a4e705799aa2e7cbcf">
  <section><p>记录数：{{ data?.items.length ?? 0 }}</p><button v-if="error" @click="refresh()">重新读取</button></section>
</div>
```

使用同 key 的调用应保持处理函数及相关选项一致。不同模块若有独立数据语义，则应该采用不同 key。

## 总结

useAsyncData 将 Nuxt 页面数据读取、序列化及更新状态统一起来。正确设计缓存键、请求去重和服务端边界，比在组件中重复维护 loading 与 data 副本更有助于长期维护。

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

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-live-diamonds-stability-vs-one-day-peak/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-host-review-meeting-metrics/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-fan-club-features/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-maintenance-schedule/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/clean-invalid-stale-tiktok-creator-lead-records/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-country-ranking-find-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-agency-contract-checklist/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/daily-tiktok-agency-recruitment-report-kpis/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<!-- publisher:github-format=3 -->
