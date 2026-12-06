# Canvas 图表尺寸错误排查：ResizeObserver、高分屏与绘图坐标系统

数据面板中的 Canvas 图表经常随侧栏开合、窗口分割或设备像素比例变化而改变可用空间。仅监听 window resize 无法覆盖所有容器变化；只调整 canvas 元素显示大小又可能让图形模糊。下面使用容器观察、逻辑尺寸计算与独立绘制函数实现可重复挂载的图表模块。

各节界面片段用于说明对应的交互或数据边界，分别阅读；代码块中的局部示例以同节描述的变量和接口为前提。

## 1. 明确显示尺寸与位图尺寸是两个概念

Canvas 的 width 和 height 属性控制内部位图尺寸，元素在文档中的实际显示尺寸由布局决定。两者比例不一致会发生缩放。以 CSS 像素作为业务绘图坐标，内部位图使用设备像素比例计算，鼠标命中测试也保持逻辑坐标，不需要把所有数据点乘以设备比例。

```html
<div>
  <figure data-chart-host><canvas data-chart aria-label="近七天访问趋势"></canvas><figcaption>按日统计的访问量</figcaption></figure>
</div>
```

```javascript
function bitmapSize(width,height,ratio){return {width:Math.round(width*ratio),height:Math.round(height*ratio)};}
```

## 2. 观察真正决定可用面积的容器

如果观察 Canvas 自身，同时在回调中调整其固有尺寸，可能反复改变被观察对象的尺寸，导致通知循环。更稳妥的是让宿主拥有独立明确的显示空间，再观察宿主的 content box。窗口大小只是影响布局的一个因素，父容器重排同样应触发重绘。

```html
<div>
  <section data-panel><h2>趋势图</h2><figure data-chart-host><canvas data-chart></canvas></figure><button type="button" data-expand>展开详情</button></section>
</div>
```

```javascript
function observeHost(host,notify){
 const observer=new ResizeObserver(entries=>{for(const entry of entries)if(entry.target===host)notify(entry.contentRect.width,entry.contentRect.height);});
 observer.observe(host);return ()=>observer.disconnect();
}
```

## 3. 重置绘图上下文并建立逻辑坐标

修改 canvas.width 或 canvas.height 会清空位图并重置上下文状态。每次实际改变尺寸后重新设置 transform；不要连续调用 scale，否则比例会累积。宽高取整后真实比例可能略有差异，应根据实际位图尺寸与逻辑尺寸计算 x、y 缩放。

```html
<div>
  <figure><canvas data-chart width="300" height="150" aria-label="逻辑坐标示例"></canvas><output data-size></output></figure>
</div>
```

```javascript
function prepare(canvas,w,h,ratio){
 if(w<=0||h<=0)return null;
 const size=bitmapSize(w,h,ratio);
 if(size.width<1||size.height<1)return null;
 if(canvas.width!==size.width)canvas.width=size.width;
 if(canvas.height!==size.height)canvas.height=size.height;
 const ctx=canvas.getContext('2d');if(!ctx)throw new Error('Canvas 2D 不可用');
 ctx.setTransform(canvas.width/w,0,0,canvas.height/h,0,0);
 ctx.clearRect(0,0,w,h);return ctx;
}
```

## 4. 将数据归一化独立于绘图

图表横坐标由数据点数量和绘图区决定，纵坐标由数值范围决定。只有一个数据点时不能除以 n-1；全部数值相等时也不能除以零。过滤非法数据时注意是否需要保留缺失日期的间隔。下面假设输入已按时间顺序排列且均为有限数字。

```html
<div>
  <table><caption>趋势数据原值</caption><thead><tr><th>日期</th><th>数量</th></tr></thead><tbody data-values></tbody></table>
</div>
```

```javascript
function project(values,w,h,padding){
 if(!values.length||w<=2*padding||h<=2*padding)return [];
 if(values.some(v=>!Number.isFinite(v)))throw new TypeError('非法数值');
 const min=Math.min(...values),max=Math.max(...values);
 return values.map((v,i)=>({x:padding+(values.length===1?.5:i/(values.length-1))*(w-2*padding),y:padding+(max===min?.5:(max-v)/(max-min))*(h-2*padding)}));
}
```

## 5. 使用单个动画帧合并多次尺寸与数据变化

观察器回调可能连续收到多个尺寸变化，数据源也可能在同一帧更新。绘图函数读取最后一次尺寸和最新数据即可，不需要为每个事件立即绘制。销毁时取消尚未执行的帧，避免引用已经卸载的 Canvas。下面展示核心管理器，draw 为业务图表绘制函数。

```html
<div>
  <figure data-chart-host><canvas data-chart></canvas><figcaption data-update-state>图表等待数据</figcaption></figure>
</div>
```

```javascript
function createChart(host,canvas,draw){
 let width=0,height=0,values=[],frame=null,disposed=false;
 function schedule(){if(disposed||frame!==null)return;frame=requestAnimationFrame(()=>{frame=null;const ratio=window.devicePixelRatio||1;const ctx=prepare(canvas,width,height,ratio);if(ctx)draw(ctx,width,height,values);});}
 const disconnect=observeHost(host,(w,h)=>{width=w;height=h;schedule();});
 window.addEventListener('resize',schedule);
 return {setData(next){values=[...next];schedule();},destroy(){disposed=true;disconnect();window.removeEventListener('resize',schedule);if(frame!==null)cancelAnimationFrame(frame);}};
}
```

## 6. 绘制路径时避免残留上一次状态

每次绘制明确设置颜色、线宽并调用 beginPath，否则旧路径可能被再次描边。空数组与太小的容器应显示替代信息，不画错误坐标。单点数据需要单独绘制圆点，不能依赖只有 moveTo 的路径出现可见线段。

```html
<div>
  <figure><canvas data-chart aria-label="数值折线"></canvas><p data-empty hidden>暂无数据</p></figure>
</div>
```

```javascript
function drawTrend(ctx,w,h,values){
 const points=project(values,w,h,16);if(!points.length)return;
 ctx.strokeStyle='#145a9c';ctx.lineWidth=2;ctx.beginPath();
 points.forEach((p,i)=>i?ctx.lineTo(p.x,p.y):ctx.moveTo(p.x,p.y));ctx.stroke();
 if(points.length===1){ctx.beginPath();ctx.arc(points[0].x,points[0].y,3,0,Math.PI*2);ctx.fill();}
}
```

## 7. 指针命中测试使用显示坐标

clientX、clientY 减去 Canvas 的矩形起点可以得到相对于显示区域的位置。在无边框、无旋转变换的前提下，再根据逻辑尺寸与矩形尺寸的比例进行转换。复杂变换需要独立逆矩阵处理，不能假设矩形永远与逻辑坐标相等。

```html
<div>
  <section><canvas data-chart></canvas><output data-hover-value aria-live="polite"></output></section>
</div>
```

```javascript
function toChartPoint(canvas,event,w,h){const r=canvas.getBoundingClientRect();return r.width&&r.height?{x:(event.clientX-r.left)*w/r.width,y:(event.clientY-r.top)*h/r.height}:null;}
```

## 8. 处理设备像素比例变化和资源上限

跨屏移动浏览器、页面缩放可能改变 devicePixelRatio，容器 CSS 像素尺寸却不一定改变。可以用分辨率媒体查询变化或窗口 resize 重新安排绘制，必要时重新注册当前分辨率查询。高分屏位图内存随面积和比例平方增长，生产环境应根据产品尺寸上限限制总像素数。

```html
<div>
  <section><dl><dt>逻辑尺寸</dt><dd data-logical></dd><dt>位图尺寸</dt><dd data-bitmap></dd></dl></section>
</div>
```

```javascript
function cappedRatio(w,h,deviceRatio,maxPixels){return w>0&&h>0?Math.min(deviceRatio,Math.sqrt(maxPixels/(w*h))):1;}
```

## 9. 图表的可访问替代与数据错误

Canvas 像素本身不具备可供辅助技术理解的数据表语义。对于业务决策图表，同时提供摘要和可展开的原始数据表。数据请求失败不能保留一个看起来仍然有效的旧图而不提示；如果保留旧图，应标明其更新时间和过期状态。

```html
<div>
  <details><summary>查看趋势数据表</summary><table><thead><tr><th>日期</th><th>访问量</th></tr></thead><tbody data-accessible-values></tbody></table></details>
</div>
```

## 10. 验证容器变化与反复挂载

测试时不只改变浏览器宽度，还应独立改变面板大小、隐藏后重新显示、切换显示器比例并重复挂载卸载。使用已知输入测试 project 的坐标边界；比较位图尺寸与逻辑尺寸，不依赖肉眼判断是否清晰。对于大量数据，先测量绘图耗时再决定抽样算法。

```html
<div>
  <section><h3>尺寸验证</h3><button type="button" data-toggle-panel>切换面板宽度</button><output data-diagnostics></output></section>
</div>
```

```javascript
console.assert(project([5],100,80,10)[0].y===40);
console.assert(project([],100,80,10).length===0);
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

<https://www.yxtiktok.com/blog/calculate-tiktok-creator-recruitment-conversion-rate/>

<https://www.yxtiktok.com/blog/tiktok-live-events-vs-campaigns/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/early-signs-streamer-unhappy-with-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-multi-account-invite-risk/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruiter-performance-kpis/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/tiktok-backstage-normal-vs-premium-invite/>

<https://www.yxtiktok.com/blog/tiktok-creator-pre-signing-info-minimization/>

<https://www.yxtiktok.com/blog/tiktok-creator-no-reply-recruitment-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-entertainment-gaming-shopping-creators/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/why-tiktok-live-ranking-differs-from-real-performance/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/creator-not-interested-agency-recruitment-status/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/screen-tiktok-creator-public-live-content-policy-risk/>

<https://www.yxtiktok.com/blog/tiktok-coins-gifts-diamonds-difference/>

<https://www.yxtiktok.com/blog/benefits-of-joining-tiktok-live-agency/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-incentive-communication/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-backstage-creator-management-relationship/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-event-participation/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/schedule-cross-timezone-tiktok-creator-recruiting-team/>

<https://www.yxtiktok.com/blog/tiktok-agency-low-live-hours-diagnosis/>

<https://www.yxtiktok.com/blog/which-live-metrics-tiktok-agency-should-evaluate/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-agency-multilingual-recruitment-script-library/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/tiktok-short-video-creator-recruitment/>

<https://www.yxtiktok.com/blog/does-higher-tiktok-live-league-mean-better-recruit/>

<https://www.yxtiktok.com/blog/assess-third-party-tiktok-live-ranking-coverage/>

<https://www.yxtiktok.com/blog/tiktok-live-welcome-viewers-scripts/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-streamer-income-expectations-management/>

<https://www.yxtiktok.com/blog/record-tiktok-creator-invite-check-history/>

<https://www.yxtiktok.com/blog/tiktok-followers-vs-live-engagement-recruiting/>

<!-- publisher:github-format=3 -->
