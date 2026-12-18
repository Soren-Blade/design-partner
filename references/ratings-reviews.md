# 评分与评论（Ratings & Reviews）

> 快照 2026-12-18。取源：FTC 16 CFR Part 465（govinfo 全文，2026-01-01 版）、Apple HIG Ratings and reviews（.md，2026-12-18 全文）、W3C APG Rating Radio Group / Rating Slider（页内 2025-08-12 版）。Baymard / NN·g 仅取到检索摘要、未取全文（§8），其句只当行为线索；条款级合规只认 FTC 原文。**法域**：仅美国联邦；EU、中国等未取源，不得外推。

## §0 判层：评论区为决策服务，不是营销装饰

| 层 | 解决什么 | 必须出现 | 主要代价 |
|---|---|---|---|
| 列表/卡片摘要 | 多个候选中快速比较 | 均值 + 数量成对；数量 0 不显示星级 | 只看均分不看数量会误导（§3） |
| 详情页评论区 | 看分布、筛选、读原文 | 均值 + 数量 + 分布 + 筛选 + 列表 | 分布与筛选占版面；多评论需分页 |
| 评分输入 | 用户表达一次使用评价 | 语义可被读屏理解；采集不打断 | 星级/滑块需键盘与读屏实现（§4） |
| AI 摘要 | 汇总大量评论 | 醒目标记 + 免责声明 + 引原评论 + 含负面 | 隐藏负面或不可溯源即失去信任（§2） |

**判据**：比较多个候选 → 列表卡放均值 + 数量；判断这一个值不值得 → 详情页给分布 + 筛选 + 原文；自己打分 → 按值域选控件（§4）。**代价**：摘要放大却无原文入口则无法核验；藏起分布只给均分，低样本高分与上千条真实高分看起来一样可信（§1）。

## §1 显示：均值、数量、分布

1. **均值与数量成对**。「4.8 星」单独出现没有可比性；列表统一写 `4.8 (126)`（Baymard《Always Show the Number of User Ratings in List Items》检索摘要：*"The Star Average for Reviews Is Less Useful When Presented Alone"*；用户原话 *"if it has a high star rating but has a low number of reviews, that's not good"*；未取全文）。
2. **数量为 0**：不显示 0 星或空星图，显示「暂无评价」+「写评价」入口；用 5 颗全亮星撑场面等于伪造（本库裁决）。
3. **分布要图形化**：5 星→1 星逐档数量（histogram），每档可点击当筛选（Baymard《5 Requirements for the 'Ratings Distribution Summary'》摘要；未取到的条目不写）。
4. **分布筛选互斥**：选「4 星」= 只看 4 星；再选「3 星」是替换不是叠加。用 radio/链接语义，不用 checkbox（同页摘要：测试者一次只看一档）。
5. **范围与口径可见**：列表显示 10 条、总数 126 时分开写（总评价数 vs 当前视图数）；分布/均值/数量须同源同时间，只统计「最近 X 条」或某版本要写明（本库裁决；命名纪律见 `ux-writing.md`）。

## §2 AI 评论摘要：三条缺一不可

NN/g《AI Summaries of Reviews》仅取到检索摘要（§8）。
- **醒目标记 + 免责声明**：典型 Label（Customers Say / Customers Are Saying）与 Disclaimer；NN/g 摘要：信任需要 *"one that's large and salient enough to be noticed"*，不是只加个 Powered by AI 标签或免责声明。免责声明不能只放 tooltip 或链接后（与 FTC §465.1(c)(4) 同向，§5）。
- **必须暴露负面**（NN/g 建议 Expose the Negatives）；只摘好评是片面呈现。
- **必须可溯源**（NN/g 建议 Cite Your Sources，指回原评论）；无原文入口的摘要不能验收。
- **边界**：AI 摘要不替代均值/数量/分布（§1），不改写成商家口吻；只是进入原文的索引。
- **代价**：提炼错、漏负面、无法回溯时，用户会把整站评分都视为不可信；「三条缺一」＝不发布摘要。

## §3 排序：只按平均分是错的

- **问题**：只按平均分排，2 条评价的 5.0 会排在 18 条评价的 4.6 前；Baymard 摘要 *"nearly all users will find the first product to be a less trustworthy choice and are far more likely to explore the product with 18 ratings"*（未取全文）。
- **规则**：默认排序不得把「高均分、低样本」放到「略低均分、高样本」之前而不提示数量。二选一：①按「均值 + 数量」可信度加权（权重是**本库建议**，非官方公式，须写明口径）；②不加权则每条都显示数量。两者都不做＝误用。
- **代价**：加权会改变「最高分」的直觉预期（5.0 可能不在第一）；口径须自解释，并允许切到「按评分」（本库裁决）。
- **反例**：标题写「评分最高」，实际按均值从高到低，前五项全是 1–2 条评价——标题与数据不符，用户不再信任排序（本库裁决）。

## §4 评分控件与无障碍（W3C APG）

- **值域选控件**：选项 **> 7** 用 `slider` / `spinbutton` / `combobox` / `listbox`；**≤ 7** 可用 radio group（APG Rating Slider 页原文）。5 星用 radio group；10 档满意度用 slider。
- **Radio group**（APG Rating Radio Group）：容器 `role=radiogroup` 不聚焦；Tab 落到已选项，无选中则第一个；roving tabindex（组内一个 `tabindex=0`，其余 `-1`）；`Space` 选中；`Right`/`Down` 移到并选中下一项（末尾回第一）；`Left`/`Up` 移到并选中上一项（第一回末尾）。
- **可读名称**：每个 radio 的 `aria-label` 说出档位（如 "one star" … "five stars"）；`aria-checked` 与视觉同步。
- **焦点与高对比**：焦点环 2px，且与星边框至少留 2px 间距；`forced-colors` 下 SVG 描边用 `currentColor`、内联 SVG 加 `role="none"`（APG 示例）。
- **Slider（10 档）**：`aria-valuemin=0` 可表示「未评分」；`aria-valuetext` 传「当前值 + 最大值 + 含义」，最大值含义只在初始化和失焦时播报；`Right`/`Up` +1、`Left`/`Down` −1、`PageUp`/`PageDown` ±2 步、`Home` 最小、`End` 最大。
- **反例**：5 个普通 `<button>` 无 `radiogroup` 语义；只 hover 亮星不更新 `aria-checked`；只靠颜色/填充区分选中；鼠标能点、键盘不能选。
- **边界/代价**：APG 示例自述非生产代码，落地须真机 + 读屏走查（`accessibility.md` §2 键盘 / §3 语义）；比普通按钮多些语义与状态代码，省掉读屏不可用的返工。

## §5 合规红线（美国联邦 FTC 16 CFR Part 465，2026-01-01 版）

> 仅美国联邦；其他法域未取证，不得外推。以下是「设计动作 ↔ 条文」，不是法律意见。

1. **不得虚构/买假评论**（§465.2）：不得写、造、卖实质性虚假评论（虚构评论者、使用经历或评价）；不能留「内部批量生成好评」「好评返现换评价」的入口或模板。`consumer review` 含无文字的星级评分，只刷星级同样在规（§465.1(d)）。
2. **不得为获得特定情感（好评或差评）提供激励**（§465.4）：明示或暗示都不行；积分换好评、赠品换差评等开关与文案不该做。
3. **内部人须显著披露**（§465.5）：高管、经理、员工写评论或传播推荐语须显著披露关系；「身份/关系」字段要可见，不能藏在折叠里。
4. **受控评论站不得冒充独立**（§465.6）：商家控制或运营的评论网站不能包装成独立第三方。
5. **不得压制评论**（§465.7）：(a) 不得用无依据的法律威胁、恐吓、公开虚假指控阻止或要求删评论；(b) 若基于评分或负面语气隐藏评论，**不得明示或暗示展示的评论代表提交的多数或全部**。允许的同等过滤只有三类（§465.7(b)(1)–(3)）：含商业秘密/保密信息、诽谤/骚扰/辱骂/低俗/色情、他人私密信息或肖像、歧视、明显虚假或误导；合理认为虚假；与所售商品/服务完全无关。隐藏逻辑须按同一标准用于所有评论；若「只显示 X 星以上」或「仅推荐评论」是默认，须放弃「全部/多数」措辞；「4.8 星（基于 1,200 条）」等数字要与实际展示/统计集合对齐。
6. **披露必须清晰显眼**（§465.1(c)）：按大小、对比度、位置、时长等；面向儿童、老人等按该群体理解（(c)(8)）。交互电子媒介中的披露必须不可避免；(c)(4) 明确规定需点击链接或悬停图标才看到的不算。→ 付费推广、激励换评、AI 摘要的「AI 生成/未验证」不能只放 tooltip 或角标后（与 NN/g "large and salient" 同向，§2）。
7. **代价/边界**：把「过滤垃圾评论」做成「只留好评」会触发 465.7；但 465.7 也明白允许上述同等过滤。边界不在「删不删」，而在**是否按评分/语气差别对待，以及是否如实描述展示范围**。

## §6 采集时机（Apple HIG Ratings and reviews，2026-12-18 取 .md 全文）

- **只在用户表现出参与/使用后请求**：如完成一关、完成重要任务；**避免首次启动或 onboarding 期间**（HIG：*"avoid asking... during the first launch or during onboarding"*——判断不足时请求也更易留负面）。
- **不要打断正在进行的任务**：找自然停顿点（HIG：*"avoid interrupting the user's task"*）；游戏/操作中途弹「去评分」是反例。
- **避免 pester**：两次请求至少间隔「一周到两周」（HIG："at least a week or two"）；优先由重大事件触发，而非定时弹窗。
- **优先用系统评分 prompt**：iOS/iPadOS/macOS 系统自带，单次点按可反馈或关闭，可全局关闭；系统自动限制同一 app 在 365 天内最多 3 次（HIG：*"three occurrences per app within a 365-day period"*）。自定义弹窗须自守同样频率与可退出边界。
- **重置 summary rating 的代价**：可为新版本重置、只统计重置后的评分，让分数反映当前版本；但会减少总评价数、可能降低下载意愿（HIG：*"weigh the benefits... against the disadvantage"*）。重置须记入版本说明，不与旧版本分数直接比较。
- **反例/判据**：启动即弹、每页弹、关闭后再弹、阻断式 modal。出现请求时用户是否刚完成有价值的事？两次是否间隔≥1–2 周或仅由重大事件触发？

## §7 验收（PASS/FAIL）

1. 每个评分出现处，均值旁有数量；数量 0 时不出现伪造星级。
2. 分布筛选互斥，选中一档能清除回全部；筛选后总数与范围标注一致。
3. 排序默认不把低样本高均分排在前面而不显示数量／不说明加权口径。
4. AI 摘要若存在：醒目标记 + 免责声明（不需悬停/点击才见）+ 含负面 + 能点回原评论；缺一即 FAIL。
5. 评分控件键盘可达：Tab/Space/方向键按 §4 工作；读屏能读出档位与选中状态；焦点可见、高对比正常。
6. 采集不早于首次有意义使用；两次间隔≥1–2 周或仅事件触发；可关闭；系统 prompt 优先。
7. 过滤/隐藏规则没有按评分或负面语气差别对待；无「代表全部/多数」的虚假暗示。
8. 无激励换评、无虚构评论运营入口；内部人/关联评论有显著披露（若适用）。
9. 「重置为新版本评分」若存在，分数口径与版本说明一致，不与旧版本混比。
10. 来源未取的数值/平台规则不写进实现（对照 §8 与 SOURCES）。

## §8 取源限制（未验证）

- **Baymard 三篇**（User Ratings 数量、Ratings Average + Number 排序、Ratings Distribution Summary）：页面可访问但仅取到标题与检索摘要，未取正文全文；只引用摘要中可核对的句子，摘要里的百分比（5%、39%）未逐字核对，不引用。
- **NN/g《AI Summaries of Reviews》**：仅检索摘要；"large and salient"、Label/Disclaimer/Expose the Negatives/Cite Your Sources 为摘要表述，未取得完整文章。
- **Google Search Central 结构化数据（review snippet / aggregate rating）**：2026-12-18 多次抓取超时（Connect Timeout），未取到原文，不引用其规则。
- FTC 条文取自 govinfo 的 CFR-2026-title16-vol1-part465 全文（HTML，页面日期 2026-01-01，89 FR 68077, Aug. 22, 2024）；中国、EU、英国等评论/评分法规未取源，本文件不写。
- W3C APG 两页取到全文（Rating Radio Group / Rating Slider，页内最后更新 2025-08-12；自述示例非生产代码）；Apple HIG .md 2026-12-18 取到全文。

---

**接线**：`SKILL.md` §4 路由（评分、评论、星级、评价数量、AI 评论摘要、FTC 评论合规）· `content-findability.md`（评论列表作为搜索对象）· `empty-states.md`（零评价）· `design-ethics-inclusion.md`（披露与 dark patterns）· `ux-writing.md`（评论/免责声明文案）。
