# Vite 应用部署到子目录后资源 404：base、资源导入与路由基路径排查

同一前端项目在开发服务器根路径正常运行，部署到服务器的 /console/ 子路径后却出现白屏。网络面板中既可能有 JavaScript chunk 404，也可能有路由刷新返回 404 或 API 请求落到错误目录。这些问题虽然现象相似，实际发生在构建资源路径、客户端路由和服务器路由三个不同层次。本文以 Vite 的通用 base 配置和 Vue Router 4 为例，使用一个可迁移部署的管理后台进行排查。

## 先识别失败请求的类型与来源

加载入口 HTML 成功不代表应用部署正确。首先查看 Network 面板中失败 URL 的完整路径、响应状态与 Content-Type。如果脚本请求返回 200 但正文是入口 HTML，浏览器仍会因模块 MIME 不正确而拒绝执行。客户端路由刷新错误则通常表现为直接访问子页面失败。不要用一个全局 301 把这些问题全部隐藏起来。

```html
<div>
  <section><h2>部署诊断</h2><dl><dt>当前地址</dt><dd data-current-url></dd><dt>入口路径</dt><dd data-base></dd><dt>失败资源</dt><dd data-failed-resource></dd></dl></section>
</div>
```

```javascript
function currentLocation(){return {origin:location.origin,pathname:location.pathname,baseURI:document.baseURI};}
```

## 让部署前缀通过构建配置注入

Vite base 用于重写构建中可以分析的资源路径，应用部署到固定目录时应设置相应公共基础路径。它不是 API 地址，也不会自动改变服务器实际目录。这里通过环境配置传入 DEPLOY_BASE，规范化为以斜杠开始和结束的绝对路径。部署目标明确时使用同一份构建配置，不在业务组件中到处拼接 /console/。

```html
<div>
  <section><label>部署目录<input name="base" value="/console/"></label><output data-normalized-base></output></section>
</div>
```

```typescript
// vite.config.ts
import {defineConfig,loadEnv} from 'vite';
function normalizeBase(raw:string){const value=raw.trim();if(value==='/')return '/';if(!/^\/(?:[A-Za-z0-9_-]+\/)*[A-Za-z0-9_-]+\/?$/.test(value))throw new Error('DEPLOY_BASE 必须是规范子目录');return value.endsWith('/')?value:value+'/';}
export default defineConfig(({mode})=>{const env=loadEnv(mode,process.cwd(),'');return {base:normalizeBase(env.DEPLOY_BASE||'/')};});
```

## 区分 import 资源和 public 目录资源

import 引用的图片、文档或其他资源可进入构建资源图，由 Vite 决定哈希路径或内联方式。public 中的文件按原名复制到产物根目录。动态拼接资源路径不一定能被构建器分析，例如从 API 返回文件名再拼接本地目录。对有限集合可通过 import.meta.glob 建立映射；对于服务器动态文件则使用明确的服务器资源协议。

```html
<div>
  <section><h3>用户手册</h3><a data-guide download>下载使用手册</a><img data-brand alt="应用标识"></section>
</div>
```

```typescript
import brandUrl from './assets/brand.svg';
import guideUrl from './assets/guide.pdf?url';
function bindResources(root:HTMLElement){root.querySelector<HTMLImageElement>('[data-brand]')!.src=brandUrl;root.querySelector<HTMLAnchorElement>('[data-guide]')!.href=guideUrl;}
const publicManifest=import.meta.env.BASE_URL+'manifest.webmanifest';
```

## 运行时路径统一从 BASE_URL 读取

import.meta.env.BASE_URL 是由 Vite 构建注入的基础路径，适合需要在运行时定位同一应用中的公开文件。若 base 是绝对 URL 或相对形式，拼接规则应相应调整；本文明确使用绝对路径形式。不要将任意用户输入作为路径片段直接拼接。下面的函数只支持单个公开文件名，避免越过应用约定的目录范围。

```html
<div>
  <section><h3>公开配置</h3><button type="button" data-load-manifest>读取版本说明</button><output data-release></output></section>
</div>
```

```typescript
function publicFile(name:string){if(!/^[\w.-]+$/.test(name)||name==='.'||name==='..')throw new Error('文件名无效');return new URL(import.meta.env.BASE_URL+name,location.origin).href;}
async function loadManifest(){const res=await fetch(publicFile('release.json'),{cache:'no-store'});if(!res.ok)throw new Error(`HTTP ${res.status}`);return res.json();}
```

## 客户端路由基路径必须与部署目录一致

Vue Router 的 createWebHistory 接受 base 参数。链接生成、push 和路径解析需要使用同一基础路径，否则浏览器可能导航到站点根路径。路由表中定义的是应用内路径，如 /orders，而不是重复写 /console/orders。路由基路径不是访问控制，后端仍需校验每个 API 的权限。

```html
<div>
  <nav aria-label="管理后台"><a href="/console/">概览</a><a href="/console/orders">订单</a></nav>
</div>
```

```typescript
import {createRouter,createWebHistory} from 'vue-router';
export const router=createRouter({history:createWebHistory(import.meta.env.BASE_URL),routes:[{path:'/',component:()=>import('./pages/Home.vue')},{path:'/orders',component:()=>import('./pages/Orders.vue')},{path:'/:pathMatch(.*)*',component:()=>import('./pages/NotFound.vue')}]});
```

## 服务器需要对导航回退而不是对所有资源回退

历史路由需要在直接访问 /console/orders 时返回应用入口，但不存在的静态 chunk 应返回真正 404。以 Nginx root 指向站点父目录为例，构建 dist 内容部署在其 console 子目录，资源单独匹配。以下配置展示路径契约，实际站点须根据既有虚拟主机和目录调整，不能把整个域名所有未知请求转为入口。

```html
<div>
  <section><h3>直接导航测试</h3><a href="/console/orders">直接打开订单</a><p>缺失静态资源应返回资源错误。</p></section>
</div>
```

```nginx
location = /console { return 308 /console/; }
location ^~ /console/assets/ { try_files $uri =404; }
location = /console/index.html { add_header Cache-Control "no-cache"; try_files $uri =404; }
location /console/ { try_files $uri $uri/ /console/index.html; }
```

如果 public 还有独立的文件类型或子目录，应为它们设置明确的 404 规则，不能假定此配置覆盖全部静态路径。

## API 地址是另一条独立配置

有的后台使用站点根路径 /api/，有的通过独立域名或应用前缀访问。Vite base 不应直接当成 API_BASE。对于同源 API，明确提供一个相对站点根的路径配置；跨域 API 则需要配置 CORS 和认证方式。示例限制 API 前缀为站点内路径，调用者只传经过业务定义的资源名称。

```html
<div>
  <section><h3>订单服务</h3><button type="button" data-api-check>检查连接</button><p role="status" data-api-state></p></section>
</div>
```

```typescript
const apiBase=import.meta.env.VITE_API_BASE||'/api/';
function apiUrl(resource:'orders'|'profile'){if(!/^\/(?:[\w-]+\/)*$/.test(apiBase))throw new Error('API 前缀无效');return new URL(apiBase+resource,location.origin);}
async function readOrders(){const response=await fetch(apiUrl('orders'));if(!response.ok)throw new Error(`HTTP ${response.status}`);return response.json();}
```

## 动态导入失败不能只靠反复刷新

版本切换时，旧页面可能请求已经删除的哈希 chunk。Vite 提供 vite:preloadError 事件帮助应用观察预加载失败。不要一遇到错误就无限 reload；真正的基础路径配置错误无法通过刷新修复。应显示可恢复界面，并在保留草稿后由用户决定是否刷新。服务器也应保留过渡期内的旧构建资源。

```html
<div>
  <section><p role="alert" data-chunk-error hidden>页面模块未能加载</p><button type="button" data-reload>保存工作后刷新</button></section>
</div>
```

```typescript
function bindChunkError(root:HTMLElement,canReload:()=>boolean){const controller=new AbortController();const alert=root.querySelector<HTMLElement>('[data-chunk-error]')!;window.addEventListener('vite:preloadError',()=>{alert.hidden=false;},{signal:controller.signal});root.querySelector('[data-reload]')!.addEventListener('click',()=>{if(canReload())location.reload();},{signal:controller.signal});return ()=>controller.abort();}
```

## 使用生产构建验证多个路径入口

开发服务器自动处理了许多导航和资源请求，无法完全模拟生产站点。将相同构建产物部署到测试子目录，验证入口、深层路由直接访问、异步加载、静态文档下载和 API 请求。下列 Playwright 测试采用外部配置的 BASE_URL，记录实际失败请求；断言时不要将正常业务接口的预期 404 与静态资源错误混为一谈。

```html
<div>
  <section><h3>部署验收</h3><ol><li>入口加载</li><li>订单路由刷新</li><li>异步模块可用</li><li>缺失资源返回错误</li></ol></section>
</div>
```

```typescript
import {test,expect} from '@playwright/test';
test('deep route loads under deployed prefix',async({page})=>{const base=process.env.TEST_BASE_URL;if(!base)throw new Error('缺少测试地址');const failed:string[]=[];page.on('response',r=>{if(r.request().resourceType()==='script'&&r.status()>=400)failed.push(r.url());});await page.goto(new URL('orders',base).href);await expect(page.getByRole('heading',{name:'订单'})).toBeVisible();expect(failed).toEqual([]);});
```

## 从产物检查到线上响应建立定位顺序

先检查 dist/index.html 中的资源地址是否与部署前缀一致，再确认服务器目录与 URL 对应关系，随后检查客户端路由 base，最后独立检查 API 前缀。每一步都用实际请求验证，不要同时修改多个配置导致无法判断原因。若同一产物必须部署到任意子目录，应另行设计相对资源、运行时配置和路由策略，不能直接假设 base:'./' 能解决所有深层路由场景。

```html
<div>
  <dl><dt>构建基础路径</dt><dd data-build-base></dd><dt>路由基础路径</dt><dd data-router-base></dd><dt>API 路径</dt><dd data-api-base></dd></dl>
</div>
```

```bash
npm run build
find dist -maxdepth 2 -type f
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

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-recruitment-channel-conversion-analysis/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-training-feedback-system/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-data-privacy-access-control/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-creator-pipeline-status-management/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-dance-live-content-interaction-plan/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-needs-employee-audit-logs/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/personalize-tiktok-creator-outreach-by-live-content/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/tiktok-chat-streamer-improvisation-training/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-month-action-plan/>

<https://www.yxtiktok.com/blog/find-largest-dropoff-tiktok-agency-recruitment-funnel/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/assess-tiktok-creator-live-positioning-from-profile/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-live-pk-interaction-planning/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<!-- publisher:github-format=3 -->
