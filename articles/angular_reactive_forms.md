# Angular Reactive Forms 实战：动态字段、交叉校验与复杂表单

业务资料表单可能包含多个联系人、动态地址和依赖其他字段的校验。如果每个输入都由手写 DOM 监听器管理，状态会迅速分散。Angular Reactive Forms 将表单结构表示为可操作的控件模型。本文采用类型化表单设计联系人管理模块。

## 1. 建立表单模型

Reactive Forms 的核心是控件模型而不是 HTML。先明确字段类型、默认值和约束，再绑定模板。

```html
<div>
  <form [formGroup]="form"><label>名称 <input formControlName="name"></label></form>
</div>
```

```ts
readonly form = new FormGroup({
  name: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
  contacts: new FormArray<FormGroup<ContactControls>>([])
});
```

## 2. 在 standalone 组件中导入模块

独立组件需要在 imports 中声明 ReactiveFormsModule。模板里的 formGroup 和 formControlName 才能识别表单模型。

```html
<div>
  <form [formGroup]="form" (ngSubmit)="save()"><button type="submit">保存资料</button></form>
</div>
```

```ts
@Component({ standalone: true, imports: [ReactiveFormsModule], templateUrl: './profile.html' })
export class ProfileComponent { /* 表单模型与事件方法 */ }
```

## 3. 明确字段错误的展示时机

表单初始为空时不必立即显示全部错误。通常在字段被触碰或提交尝试后才展示反馈。

```html
<div>
  <label>名称 <input formControlName="name" [attr.aria-invalid]="name.invalid && name.touched"></label>
  @if (name.invalid && name.touched) { <p role="alert">请输入名称</p> }
</div>
```

`name` 可以作为 `form.controls.name` 的 getter。提交失败时调用 markAllAsTouched，使用户能够定位尚未完成的字段。

## 4. 定义类型化联系人组

FormArray 的元素可以是同一类型的 FormGroup。以独立工厂创建每个联系人，避免共享同一个控件实例。

```html
<div>
  <fieldset><legend>联系人</legend><label>邮箱 <input type="email" formControlName="email"></label></fieldset>
</div>
```

```ts
type ContactControls = { email: FormControl<string>; primary: FormControl<boolean> };
function createContact(): FormGroup<ContactControls> {
  return new FormGroup({ email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }), primary: new FormControl(false, { nonNullable: true }) });
}
```

## 5. 动态新增和删除联系人

使用 FormArray 的 push、removeAt 等方法管理控件，而不是直接修改 controls 数组。这能让框架正确维护控件关系和状态。

```html
<div>
  <button type="button" (click)="addContact()">新增联系人</button>
</div>
```

```ts
addContact() { this.form.controls.contacts.push(createContact()); }
removeContact(index: number) { this.form.controls.contacts.removeAt(index); }
```

## 6. 在模板中渲染动态控件

循环中通过 formGroupName 关联当前控件组。追踪控件实例可以减少删除中间行时的身份错配。

```html
<div>
  <section formArrayName="contacts">
    @for (contact of form.controls.contacts.controls; track contact; let i = $index) {
      <fieldset [formGroupName]="i"><label>邮箱 <input formControlName="email"></label><button type="button" (click)="removeContact(i)">删除</button></fieldset>
    }
  </section>
</div>
```

## 7. 实现跨字段校验

如果业务要求最多一个主要联系人，校验应放在整个联系人数组上，而不是某个邮箱字段。校验函数返回错误对象或 null。

```html
<div>
  @if (form.controls.contacts.hasError('multiplePrimary')) { <p role="alert">只能指定一个主要联系人</p> }
</div>
```

```ts
const onePrimary: ValidatorFn = control => {
  const values = control.value as { primary: boolean }[];
  return values.filter(value => value.primary).length > 1 ? { multiplePrimary: true } : null;
};
form.controls.contacts.addValidators(onePrimary);
form.controls.contacts.updateValueAndValidity();
```

## 8. 处理异步校验的等待状态

邮箱是否已被使用可能需要远程验证。AsyncValidatorFn 应返回 Promise 或 Observable，并处理网络异常；不能把无法验证直接等同于合法。

```html
<div>
  @if (form.pending) { <p role="status">正在校验输入</p> }
  <button type="submit" [disabled]="form.pending">保存</button>
</div>
```

远程唯一性校验可能具有竞态，服务端仍需最终唯一约束。可使用 updateOn: 'blur' 减少每次键入带来的请求。

## 9. 区分 value 与 getRawValue

禁用控件通常不参与父控件的 value 聚合。若业务确实需要包含禁用字段，可以读取 getRawValue，再显式选择需要提交的字段。

```html
<div>
  <p>系统标识由服务器管理，不能直接编辑。</p><input formControlName="name" aria-label="资料名称">
</div>
```

```ts
save() {
  if (this.form.invalid || this.form.pending) { this.form.markAllAsTouched(); return; }
  const input = this.form.getRawValue();
  void this.profileService.save({ name: input.name, contacts: input.contacts });
}
```

## 10. 验证动态结构与校验规则

测试至少包含新增删除、重复主要联系人、非法邮箱、空数组和禁用字段。模板测试应确认错误提示与具体控件关联。

```html
<div>
  <section aria-label="保存结果"><p role="status">{{ saveStatus }}</p></section>
</div>
```

服务端返回字段级错误时，应通过明确的错误映射定位相应控件，不要直接把任意服务端字符串转换成模板代码。

## 总结

Reactive Forms 的优势在于可以将复杂表单表达为结构化模型。类型化控件、FormArray 和分层校验使动态表单更可维护；最终保存仍依赖独立的权限、接口校验和业务约束。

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

<https://www.yxtiktok.com/blog/why-agencies-should-not-rely-only-on-tiktok-top-rankings/>

<https://www.yxtiktok.com/blog/assign-tiktok-creator-leads-country-language-stage/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-messages-lose-trust/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-creator-with-limited-history/>

<https://www.yxtiktok.com/blog/filter-overseas-tiktok-creators-by-language/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-to-joining-sop/>

<https://www.yxtiktok.com/blog/can-individual-apply-tiktok-live-creator-network/>

<https://www.yxtiktok.com/blog/high-gift-high-growth-stable-tiktok-creator-types/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-first-100-creator-leads-plan/>

<https://www.yxtiktok.com/blog/prevent-tiktok-agency-recruiter-duplicate-contact/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-promise-contract-check/>

<https://www.yxtiktok.com/blog/agency-invite-sent-creator-not-accepted-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-live-agency-differentiated-creator-offer/>

<https://www.yxtiktok.com/blog/three-tier-tiktok-creator-lead-priority-system/>

<https://www.yxtiktok.com/blog/tiktok-live-match-pk-rules/>

<https://www.yxtiktok.com/blog/what-is-tiktok-live-backstage-agency-functions/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-creator-relationship/>

<https://www.yxtiktok.com/blog/tiktok-creator-segment-recruitment-difficulty-value/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-support-pitch/>

<https://www.yxtiktok.com/blog/tiktok-diamonds-vs-creator-rewards/>

<https://www.yxtiktok.com/blog/tiktok-creator-network-cross-region-compliance/>

<https://www.yxtiktok.com/blog/normal-invite-only-creator-agency-choice/>

<https://www.yxtiktok.com/blog/tiktok-singing-live-setlist-interaction/>

<https://www.yxtiktok.com/blog/how-tiktok-agency-prove-identity-to-creator/>

<https://www.yxtiktok.com/blog/tiktok-streamer-live-schedule-reminder-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-recruitment-message-cooperation-terms/>

<https://www.yxtiktok.com/blog/why-recheck-creator-eligibility-before-contact/>

<https://www.yxtiktok.com/blog/tiktok-streamer-not-responding-agency/>

<https://www.yxtiktok.com/blog/tiktok-creator-discovery-ranking-live-profile-workflow/>

<https://www.yxtiktok.com/blog/why-high-earning-tiktok-creators-may-not-fit-agency/>

<https://www.yxtiktok.com/blog/small-tiktok-live-agency-priority-creator-types/>

<https://www.yxtiktok.com/blog/tiktok-live-ranking-find-creators/>

<https://www.yxtiktok.com/blog/evaluate-tiktok-live-leaderboard-for-recruitment-list/>

<https://www.yxtiktok.com/blog/tiktok-new-vs-experienced-streamer-outreach/>

<https://www.yxtiktok.com/blog/tiktok-agency-streamer-feedback-follow-up/>

<https://www.yxtiktok.com/blog/tiktok-dm-requests-privacy-creator-contact/>

<https://www.yxtiktok.com/blog/tiktok-live-league-tiers-creator-discovery/>

<https://www.yxtiktok.com/blog/tiktok-new-streamer-training-curriculum/>

<https://www.yxtiktok.com/blog/tiktok-part-time-vs-full-time-streamer-management/>

<https://www.yxtiktok.com/blog/tiktok-pk-gifts-live-data-review/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-call-creator-needs-questions/>

<https://www.yxtiktok.com/blog/new-tiktok-agency-creator-pool-and-roles/>

<https://www.yxtiktok.com/blog/why-tiktok-agency-deduplicate-creator-uid/>

<https://www.yxtiktok.com/blog/solo-vs-team-tiktok-agency-recruitment-workflow/>

<https://www.yxtiktok.com/blog/unified-tiktok-creator-recruitment-records/>

<https://www.yxtiktok.com/blog/tiktok-agency-cross-country-invite-region-rules/>

<https://www.yxtiktok.com/blog/tiktok-agency-first-recruitment-dm-scripts/>

<https://www.yxtiktok.com/blog/tiktok-agency-creator-tiered-management/>

<https://www.yxtiktok.com/blog/tiktok-pk-live-recruitment/>

<https://www.yxtiktok.com/blog/growth-vs-established-tiktok-creators-recruitment-talk/>

<!-- publisher:github-format=3 -->
