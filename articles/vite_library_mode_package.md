# Vite Library Mode 构建 TypeScript 组件工具库：依赖外置、类型声明与包导出

团队准备把订单后台使用的 React 数据选择组件和纯 TypeScript 辅助函数发布为内部 npm 包。开发项目中直接引用源码可以正常运行，但打包后消费者可能遭遇 React 重复实例、类型声明丢失、深层路径不可导入等问题。本文构建一个仅发布 ESM 的小型工具库，使用 Vite Library Mode 与 TypeScript 声明输出，重点是产物与 package.json 之间的真实契约，而不是只让 npm run build 成功。

## 先划分公开入口与内部实现

库的入口应是明确的公共 API，不要把整个 src 目录作为默认可导入范围。将领域选择函数和 React 组件分别放在模块中，由入口选择性导出。类型通过 export type 声明，避免把只存在于编译阶段的类型误当运行时导出。消费者需要的依赖不应来自应用私有别名或后台环境变量。

```html
<div>
  <section><h2>记录选择组件</h2><label><input type="checkbox">选择当前记录</label><output data-selected-count></output></section>
</div>
```

```typescript
// src/selection.ts
export function toggleId(ids:readonly string[],id:string):string[]{return ids.includes(id)?ids.filter(x=>x!==id):[...ids,id];}
export interface SelectionItem {id:string;label:string;}
// src/index.ts 可分别 export {toggleId} 与 export type {SelectionItem}。
```

## 组件应使用消费者的 React 实例

React 组件库通常将 react 声明为 peerDependency，使消费者使用兼容的 React 实例。若打包时将另一份 React 连同 Hooks 一起嵌入，可能导致不合法 Hook 调用或重复运行时。peerDependencies 只是安装契约，不自动保证构建器外置依赖；还要配置实际打包外部模块，包括 react/jsx-runtime 等子路径。

```html
<div>
  <section><h3>选择状态</h3><label><input type="checkbox" name="row">记录 A</label><p>选择状态由调用方管理。</p></section>
</div>
```

```tsx
// src/SelectionList.tsx
import type {SelectionItem} from './selection';
export function SelectionList({items,selected,onToggle}:{items:readonly SelectionItem[];selected:ReadonlySet<string>;onToggle:(id:string)=>void}){
 return <ul>{items.map(item=><li key={item.id}><label><input type="checkbox" checked={selected.has(item.id)} onChange={()=>onToggle(item.id)}/>{item.label}</label></li>)}</ul>;
}
```

## 通过 Library Mode 生成稳定入口文件

Vite 库模式适合将 JavaScript 模块打包为供其他项目消费的文件。这里仅输出 ESM，并明确 fileName 以便 package exports 指向真实产物。配置 external 为匹配函数，同时覆盖 React 和其子路径。不同 Vite 主版本可能提供不同底层构建选项；本文使用支持 build.rollupOptions 的常见配置形式，升级时应以锁定版本为准。

```html
<div>
  <section><h3>库产物</h3><ul><li>dist/index.js</li><li>dist/index.d.ts</li></ul><output data-build-state></output></section>
</div>
```

```typescript
// vite.config.ts
import {defineConfig} from 'vite';import react from '@vitejs/plugin-react';import {fileURLToPath} from 'node:url';
export default defineConfig({plugins:[react()],build:{lib:{entry:fileURLToPath(new URL('./src/index.ts',import.meta.url)),formats:['es'],fileName:()=> 'index.js'},rollupOptions:{external:id=>/^react(?:-dom)?(?:\/|$)/.test(id)}}});
```

## 声明文件需要独立生成和校验

Vite 默认的 TypeScript 转换不等于完整类型检查，也不会自动为每个公共 API 输出 .d.ts。使用 tsc --emitDeclarationOnly 独立生成类型声明，并将 rootDir、outDir 与包导出一致。构建顺序应先由 Vite 输出 JS，再由 tsc 输出声明，避免 Vite 清空目录时删除刚生成的类型文件。声明中引用的内部类型也应随包发布。

```html
<div>
  <section><h3>类型契约</h3><p>调用方获得选择记录与回调的类型提示。</p><output data-type-status></output></section>
</div>
```

```json
{
 "compilerOptions":{"target":"ES2022","module":"ESNext","moduleResolution":"Bundler","jsx":"react-jsx","strict":true,"declaration":true,"emitDeclarationOnly":true,"rootDir":"src","outDir":"dist"},
 "include":["src/**/*.ts","src/**/*.tsx"]
}
```

```bash
vite build
tsc -p tsconfig.lib.json
```

## package.json 的 exports 需要指向已存在的文件

仅设置 main 不一定能覆盖现代 ESM 消费方式。使用 exports 为根入口声明 types 和 import，同时保留 types 字段兼容部分工具。本文不发布 CommonJS，所以不伪造 require 入口。react 在 peerDependencies 中声明支持范围，同时在开发环境安装用于测试的版本。具体版本号应由团队确认并通过消费者兼容测试。

```html
<div>
  <section><h3>公共入口</h3><code>@team/record-selection</code><p>该包仅提供 ESM 入口。</p></section>
</div>
```

```json
{
 "name":"@team/record-selection","version":"1.0.0","type":"module","files":["dist"],
 "exports":{".":{"types":"./dist/index.d.ts","import":"./dist/index.js"}},"types":"./dist/index.d.ts",
 "peerDependencies":{"react":"^18.2.0 || ^19.0.0"},"scripts":{"build":"vite build && tsc -p tsconfig.lib.json"}
}
```

## 不向消费者泄露内部路径和不稳定模块

若业务希望支持独立函数入口，可以显式增加子路径 exports，并配置独立构建入口及声明文件，而不是让消费者 import dist/internal 文件。这里根入口足够使用，所以仅公开稳定名称。未来修改内部目录时，消费者无需随之修改导入路径。类型声明也应避免未解析的 @/ 别名，因为消费项目的 tsconfig 不一定知道同一映射。

```html
<div>
  <section><h3>选择工具</h3><button type="button" data-toggle>切换选中</button><output data-current-selection></output></section>
</div>
```

```typescript
// src/index.ts
export {toggleId} from './selection';
export type {SelectionItem} from './selection';
export {SelectionList} from './SelectionList';
```

## 用真正的 npm 包验证而不是只测试仓库源码

npm link 或 monorepo workspace 可能解析到本地源文件和额外依赖，掩盖缺失产物问题。npm pack 生成 tarball，检查包中是否只有允许的产物，再安装到独立测试应用。消费者需要安装兼容 React、TypeScript 等依赖，测试构建工具从包 exports 解析实际 JS 和声明。私有配置、环境文件和测试夹具不应进入发布包。

```html
<div>
  <section><h3>打包检查</h3><ul data-pack-files></ul><p role="status" data-package-result></p></section>
</div>
```

```bash
npm run build
npm pack --dry-run
npm pack
```

## 消费组件验证真实的数据契约

在独立应用中使用组件，确保 React 事件更新父状态，纯函数能够通过相同入口导入。Set 适合传给组件进行快速选择查询，但修改时应创建新引用或使用稳定的状态更新机制。该测试页不依赖库的内部文件，能够发现公开入口遗漏导出或类型不匹配。

```html
<div>
  <section><h3>消费端示例</h3><ul><li><label><input type="checkbox">订单 A</label></li><li><label><input type="checkbox">订单 B</label></li></ul><output data-selected></output></section>
</div>
```

```tsx
import {useState} from 'react';import {SelectionList,toggleId,type SelectionItem} from '@team/record-selection';
export function Example({items}:{items:SelectionItem[]}){const [ids,setIds]=useState<string[]>([]);return <><SelectionList items={items} selected={new Set(ids)} onToggle={id=>setIds(old=>toggleId(old,id))}/><output>{ids.length}</output></>;}
```

## 检查依赖图与声明类型的实际解析结果

运行消费者的 tsc 和生产构建，查看 React 依赖树；若出现多份 React，需要结合 package manager 的解析路径、peer 范围及 bundler 产物判断，不能仅凭 npm ls 的缩进断言错误。还可以在组件测试中挂载选择组件，触发输入并检查父状态。下面为通用检查命令，测试项目需提供相应脚本与 tsconfig。

```html
<div>
  <section><h3>发布验收</h3><ol><li>ESM 可导入</li><li>声明可解析</li><li>React 不嵌入重复运行时</li><li>选择交互正确</li></ol></section>
</div>
```

```bash
npm ls react react-dom
npx tsc --noEmit
npm run build
```

## 版本升级围绕公开 API 而非内部实现

破坏性修改包括删除导出、收窄回调类型、改变返回值含义或不再支持某个 peer 版本。即使库的 JS 文件很小，也不能省略消费端测试。发布前在支持的 React 版本矩阵中验证，并记录当前实际测试版本。若需要同时支持 CJS，则应新增真实 CJS 构建及相应类型解析测试，而不是把 ESM 文件指给 require。

```html
<div>
  <dl><dt>模块格式</dt><dd>ESM</dd><dt>公开类型</dt><dd>SelectionItem</dd><dt>依赖约定</dt><dd>由消费应用提供 React</dd></dl>
</div>
```

```typescript
import type {SelectionItem} from '@team/record-selection';
const sample:SelectionItem={id:'order-1',label:'订单一'};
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

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-essential-team-roles/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-dm-live-room-recruitment-risks/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-contact-message-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-pre-live-checklist/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/manual-vs-software-tiktok-streamer-recruitment/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-agency-many-leads-low-signup-rate/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<https://www.yxtiktok.com/blog/find-tiktok-creators-for-small-agency-development/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-communities/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-streamer-rejects-agency-advice/>

<https://www.yxtiktok.com/blog/prioritize-tiktok-creators-by-live-activity-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-game-streamer-audience-interaction/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/single-country-tiktok-agency-creator-pipeline/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-referral-recruitment/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/build-tiktok-agency-creator-selection-criteria/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/reduce-duplicate-work-multiple-tiktok-agency-accounts/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<!-- publisher:github-format=3 -->
