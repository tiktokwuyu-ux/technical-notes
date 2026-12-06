# Angular ng-content 多插槽实战：如何设计可复用的审批面板组件

审批、退款和工单页面通常具有相同的标题、正文、操作区和状态提示，却需要完全不同的业务表单。把这些内容做成一个拥有几十个 Input 的通用组件，很快就会出现难以维护的条件分支。本文使用 Angular standalone 组件设计一个审批面板，明确内容投影与模板实例化的区别。代码采用 Angular 17 及以上的控制流语法，示例中的审批服务由业务应用实现。

## 从输入属性膨胀开始划分组件责任

面板能够管理折叠、忙碌状态和通用结构，却不应该知道退款金额如何计算。业务内容由调用方定义，面板只声明它能容纳的区域。最初可以将两个页面的重复结构写出来，确认它们具有真正一致的交互契约，而非仅仅外观相似。若一个操作必须依赖表单校验，校验仍然留在表单拥有者中。

```html
<div>
  <article><header><h2>退款审批</h2></header><form><label>原因<textarea name="reason"></textarea></label><button>提交</button></form></article>
</div>
```

```typescript
export interface PanelState {
  title: string;
  busy: boolean;
  expanded: boolean;
}
```

## 默认插槽与选择器插槽的分发规则

ng-content 的 select 按选择器匹配投影节点。模板编译时决定节点的投影位置，而不是每次运行时根据业务状态重新分类。未匹配任何选择器的节点只有在存在默认插槽时才有去处。避免在多个插槽之间使用含义重叠的选择器；给不同职责声明专用属性。

```html
<div>
  <section><h2 panelTitle>复核订单</h2><p>订单已付款</p><button panelActions type="button">查看凭证</button></section>
</div>
```

```typescript
import {Component} from '@angular/core';
@Component({selector:'review-panel',standalone:true,template:`
  <article>
    <header><ng-content select="[panelTitle]"></ng-content></header>
    <section><ng-content></ng-content></section>
    <footer><ng-content select="[panelActions]"></ng-content></footer>
  </article>`})
export class ReviewPanel {}
```

## 投影内容的绑定上下文仍属于调用方

即使按钮最终出现在面板的 footer 中，按钮的事件和表达式依然在声明它的父组件上下文中求值。这个行为非常适合表单，因为父组件可以直接读取 FormGroup，不必将整套表单状态传给面板。不要为了让面板调用按钮而通过 DOM querySelector 找到内容中的节点，再手工模拟 click。

```html
<div>
  <section><label>审核说明<textarea name="note"></textarea></label><button type="button" data-approve>同意</button></section>
</div>
```

```html
<review-panel>
  <h2 panelTitle>订单审核</h2>
  <label>说明 <textarea [formControl]="note"></textarea></label>
  <button panelActions type="button" [disabled]="note.invalid" (click)="approve()">同意</button>
</review-panel>
```

## 用输出事件暴露面板自己的操作

折叠是面板内部的交互，业务页面需要知道何时折叠可以监听输出事件。这里将面板实现为受控组件：expanded 由父组件提供，子组件只请求改变。若父组件拒绝该请求，面板仍保持原状态。这比维护 Input 与内部副本再用生命周期钩子同步更清楚。

```html
<div>
  <header><button type="button" aria-expanded="true" data-toggle>收起详情</button><h2>审批详情</h2></header>
</div>
```

```typescript
import {Component,Input,Output,EventEmitter} from '@angular/core';
@Component({selector:'controlled-panel',standalone:true,template:`
 <article><header><ng-content select="[panelTitle]"></ng-content>
 <button type="button" [attr.aria-expanded]="expanded" (click)="expandedChange.emit(!expanded)">{{expanded?'收起':'展开'}}</button></header>
 <section [hidden]="!expanded"><ng-content></ng-content></section>
 <footer><ng-content select="[panelActions]"></ng-content></footer></article>`})
export class ControlledPanel {
 @Input() expanded=true;
 @Output() expandedChange=new EventEmitter<boolean>();
}
```

## 为什么不能依赖条件 ng-content 做延迟初始化

投影不是懒加载机制。Angular 会创建投影内容，不能指望在 ng-content 外层加条件就避免昂贵子组件初始化。上例明确使用 hidden 只隐藏内容并保留表单状态。如果审核附件只有展开后才允许下载，应该让调用方将内容作为 TemplateRef 提供，由面板决定何时实例化，而不是把网络请求藏在普通投影组件的构造函数中。

```html
<div>
  <section><button type="button" data-load-attachments>展开并加载附件</button><ul data-attachments></ul></section>
</div>
```

```typescript
import {Component,Input,TemplateRef} from '@angular/core';
import {NgTemplateOutlet} from '@angular/common';
@Component({selector:'lazy-panel',standalone:true,imports:[NgTemplateOutlet],template:`
 <button type="button" (click)="opened=!opened" [attr.aria-expanded]="opened">附件</button>
 @if(opened){<ng-container [ngTemplateOutlet]="body"></ng-container>}`})
export class LazyPanel {
 @Input({required:true}) body!:TemplateRef<unknown>;
 opened=false;
}
```

## 向模板传递有限上下文

有些调用方需要知道面板是否忙碌，这时 TemplateRef 的上下文可以提供有限的状态。不要将面板实例本身交给调用方，让调用方随意修改内部成员。下面的类型约定表达两个字段，实际模板类型推断若需要更严格可以封装具有 ngTemplateContextGuard 的结构指令。使用 NgTemplateOutlet 时上下文名称必须与 let 声明一致。

```html
<div>
  <section><p role="status" data-busy>正在审核</p><button type="button" disabled>提交</button></section>
</div>
```

```html
<ng-template #body let-busy="busy" let-id="reviewId">
  <p>审核编号：{{id}}</p>
  <button [disabled]="busy" (click)="submit(id)">提交</button>
</ng-template>
<ng-container [ngTemplateOutlet]="body"
  [ngTemplateOutletContext]="{busy: pending, reviewId: currentId}"></ng-container>
```

## 设计可选标题与缺失区域的行为

在复用组件时，应预先决定没有操作区是否允许。组件不能因为没有插槽内容而生成一个可聚焦的空按钮。对于必须存在的标题，采用必填 Input 可以把错误提前到模板编译阶段；对于任意复杂标题，则约定调用方提供真实标题元素。两种接口不必同时暴露，否则会产生优先级冲突。

```html
<div>
  <article><h2>只读审批记录</h2><p>该记录已完成，无可用操作。</p></article>
</div>
```

```typescript
import {Component,Input} from '@angular/core';
@Component({selector:'readonly-panel',standalone:true,template:`<article><h2>{{title}}</h2><ng-content></ng-content></article>`})
export class ReadonlyPanel { @Input({required:true}) title!:string; }
```

## 内容查询适合约束协议而非修改业务 DOM

若面板需要与可投影的子区域协作，例如统计登记的审批步骤，可以使用专用指令和 ContentChildren。查询结果的范围与 descendants 选项有关，不能穿透其他组件的私有视图。不要将任意原生元素的存在作为业务状态来源。下例只读取声明的步骤标识，调用方仍负责步骤完成条件。

```html
<div>
  <ol><li data-review-step="identity">验证身份</li><li data-review-step="amount">核对金额</li></ol>
</div>
```

```typescript
import {Component,Directive,Input,ContentChildren,QueryList} from '@angular/core';
@Directive({selector:'[reviewStep]',standalone:true})
export class ReviewStep { @Input({required:true}) reviewStep!:string; }
@Component({selector:'step-panel',standalone:true,template:`<ng-content></ng-content>`})
export class StepPanel {
 @ContentChildren(ReviewStep,{descendants:true}) steps!:QueryList<ReviewStep>;
 get stepIds(){return this.steps.toArray().map(step=>step.reviewStep);}
}
```

## 集成测试验证投影和事件上下文

只测试面板自身的空模板，无法发现错误的插槽选择器。测试应该定义一个真实宿主，将不同标题、输入和按钮投影进去，再检查 footer 中按钮触发的是宿主方法。异步保存时由宿主控制 busy，验证面板重复点击不会使校验规则失效。以下是 Jasmine 风格的独立 TestBed 示例。

```html
<div>
  <section><h3>测试宿主</h3><button data-test-approve type="button">批准</button><output data-count>0</output></section>
</div>
```

```typescript
import {Component} from '@angular/core';
import {TestBed} from '@angular/core/testing';
@Component({standalone:true,imports:[ReviewPanel],template:`<review-panel><h2 panelTitle>测试</h2><button panelActions (click)="count=count+1">批准</button></review-panel>`})
class Host {count=0;}
it('projects actions and retains host binding',()=>{
 const fixture=TestBed.createComponent(Host);fixture.detectChanges();
 const button=fixture.nativeElement.querySelector('footer button') as HTMLButtonElement;
 button.click();expect(fixture.componentInstance.count).toBe(1);
});
```

## 验收真实的复用边界

把退款审核替换为资料审核时，公共面板不应出现 if refund 或 if profile 一类分支。检查展开后输入是否保留、懒加载内容是否按预期销毁、操作按钮是否由业务状态控制，以及无操作模式是否保留正常阅读顺序。普通内容投影负责结构，TemplateRef 负责实例化时机，业务组件拥有状态和提交协议。这三类责任独立后，新增一种审批表单不需要修改公共面板。

```html
<div>
  <section><h3>验收记录</h3><dl><dt>标题</dt><dd>由宿主提供</dd><dt>提交</dt><dd>宿主拥有</dd><dt>折叠</dt><dd>面板请求改变</dd></dl></section>
</div>
```

```typescript
const supportedPanelVariants=['refund','profile','order'] as const;
type ReviewKind=typeof supportedPanelVariants[number];
function titleFor(kind:ReviewKind):string {
 return {refund:'退款审核',profile:'资料审核',order:'订单审核'}[kind];
}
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

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-live-replay-review-method/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/talk-to-new-tiktok-live-creator-needs/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-streamer-recruitment-channels-by-country/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/find-tiktok-live-creators-streaming-now/>

<https://www.yxtiktok.com/blog/tiktok-streamer-flexible-live-scheduling/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-communication-tips/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-revenue-sources/>

<https://www.yxtiktok.com/blog/remote-tiktok-agency-team-shared-creator-data/>

<https://www.yxtiktok.com/blog/tiktok-agency-invite-not-found-troubleshooting/>

<https://www.yxtiktok.com/blog/avoid-duplicate-tiktok-creator-collection-and-followup/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-violation-consequences/>

<https://www.yxtiktok.com/blog/reassess-long-unfollowed-tiktok-creator-leads/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-channels/>

<https://www.yxtiktok.com/blog/tiktok-live-creator-network-vs-mcn-shop/>

<https://www.yxtiktok.com/blog/compare-tiktok-live-rankings-across-countries/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-live-schedule/>

<https://www.yxtiktok.com/blog/why-tiktok-creator-invite-eligibility-changes/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-staff-tool-budget/>

<https://www.yxtiktok.com/blog/tiktok-host-recruitment-cost-per-signed-creator/>

<https://www.yxtiktok.com/blog/top-vs-mid-tier-tiktok-live-creators-agency/>

<https://www.yxtiktok.com/tutorials/tiktok-ios-non-jailbreak-dm-tutorial/>

<https://www.yxtiktok.com/blog/tiktok-live-feed-creator-recruitment/>

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-segmented-management/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/how-to-check-tiktok-creator-agency-invite-eligibility/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-onboarding-handoff/>

<https://www.yxtiktok.com/blog/creator-already-in-other-network-new-invite/>

<https://www.yxtiktok.com/blog/why-invitable-tiktok-creator-may-not-join/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-agency-budget-training-vs-recruitment-reach/>

<https://www.yxtiktok.com/blog/select-tiktok-entertainment-live-creator-content-types/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/cost-structure-recruit-established-vs-new-live-creators/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/tiktok-live-follow-cta-without-pressure/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-entertainment-live-opening-retention/>

<https://www.yxtiktok.com/tutorials/tiktok-live-ranklist-tutorial/>

<!-- publisher:github-format=3 -->
