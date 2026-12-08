# 日历与重复日程：把「每周三」做成可编辑、可解释的系列

> 适用：日程、预约、打卡、排班、周期任务。与 `date-time-input.md`（日期怎么填）分工：本文只答「一排事件怎么表达、改一个还是改一串、结束在哪」。源见 §6，2026-12-08 核验。

## §0 三问

1. **重复是用户意图还是系统默认**？默认自动重复＝隐藏的批量创建，用户发现时已错 N 场。
2. **改「这一次」还是「这一串」**，界面能不能在动手前说清？
3. **系列会无限延伸吗**，搜索、导出、通知、同步谁兜底？

## §1 规则表达：六种模式 + 两个必填键

- `daily` / `weekly` / `absoluteMonthly` / `relativeMonthly` / `absoluteYearly` / `relativeYearly`，`interval` 必填。「每月最后一个周五」= relativeMonthly + `daysOfWeek`=FR + `index`=last。
- relative 多选 `daysOfWeek` 时事件落在「first day that satisfies the pattern」——「每月第 1 和第 3 个周一」不是一条规则，UI 多选须提示会并到第一个满足日。
- `weekly` 的 `firstDayOfWeek`（默认 sunday）决定「每周」从哪天起算。日历列头、周视图起点、存储必须同源，否则「每周日」在周一起始的视图里落到错列。
- 「每 2 周」的锚点是系列 `startDate`，不是用户点选那天；改起止日期不得悄悄平移相位。

## §2 结束条件：三选一，默认要有尽头

- 三种：到某日（`endDate`，含端点）/ 无限（`noEnd`）/ 限次数（`numbered`，正整数）。`endDate` 是「最后一个 ≤ 该日的匹配日」，末场未必等于该日期：文案写「共 N 次」或「至某日」只能选一。
- 工程约定：外部用户默认限次数或 `endDate`=1 年；`noEnd` 只给内部工具——无界系列在搜索、导出、通知里没有上界。
- `startDate` 必须等于首场开始；改开始时间＝新建系列并迁移例外，别原地改。

## §3 编辑范围：一次 / 这一串 / 此次及以后

- Outlook 三选项逐字：**Edit the one event in the series / Edit series / Edit this and all following events**；经典 Outlook 先问 just this one event 还是 entire series。
- 数据模型：`seriesMaster` + `occurrence` + `exception`（改过）+ `cancelled`（取消）。`instances` 不含已取消实例；「取消本次」与「删除系列」是两个动词。
- 「此次及以后」＝旧系列截断 + 新系列继承，必须能表达 split；实现成「整串改 + 给前面补例外」，后续每一次都会错。
- 例外按 `originalStart` 归位：移动过的场次仍占原日期槽并标「已移至 10:30」，否则日历凭空多一条、原槽消失。

## §4 时间：全天、时区、夏令时

- 全天：start/end 都取当地午夜且同一时区（Graph 对单日/多日同一要求）。跨时区按日期渲染，不按 UTC 时刻，否则西半球用户提前一天看到。
- 系列存墙上时间 + IANA 时区（「每周一 09:00」），不存 UTC——DST 后仍是 09:00；跨时区会议才存 instant。`recurrenceTimeZone` 缺省随事件时区，导出/迁移必须带上。
- 春季空档、秋季重复按 `date-time-input.md` §6；系列里出现不存在的墙上时刻，整条规则顺延并标注，不要只改那一次。

## §5 反例与自检

反例：默认「永不结束」；「每月最后一个周五」用 31 日近似；改一次却改了整串且无二次确认；取消＝删除本次；移动过的场次在原槽留 ghost。

自检：① 改这一次会不会误伤整串，动手前看得见吗？② 结束条件写次数还是写日期，数据与文案一致吗？③ 例外移动后，原日期与新日期都解释得清吗？④ DST 切换后仍落在同一墙上时间吗？

## 出处

- Microsoft Graph `recurrencePattern`（2024-08-08）、`recurrenceRange`（2026-07-03）、`event`（2025-05-15），learn.microsoft.com，2026-12-08 HTTP 200
- Microsoft Support《Change an appointment, meeting, or event in Outlook》，2026-12-08 HTTP 200
- Google/Apple 官方页抓取失败，相关表述**未验证**，未引用
