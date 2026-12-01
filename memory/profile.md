# 用户画像（规则层）

> 本文件只放被 ≥2 条证据支持、且经用户确认的规则。

## 字段

| 字段 | 含义 | 取值 |
| --- | --- | --- |
| rule | 一条可执行的设计规则 | 一句话，写清触发条件与动作 |
| domain | 所属域 | 布局 / 字体排印 / 色彩 / 动效 / 组件 / 内容 / 合规 / 流程 |
| first_seen | 首次出现的证据 | journal.jsonl:N |
| confirmations | 独立证据条数 | 整数，≥2 |
| evidence_refs | 支持该规则的证据行 | journal.jsonl:3,7 |
| status | 状态 | active / weakened / retired |

## 当前规则
| rule | domain | first_seen | confirmations | evidence_refs | status |
| --- | --- | --- | --- | --- | --- |
| 设计设置页时先问「能不能不做」：能自动获取或跟随系统的（深浅色、语言、输入设备）不设；少数人才改的不设，把默认做好；任务内临时选择就地做；只有跨会话且无法自动获取的才成为设置项 | 组件 | journal.jsonl:75 | 2 | journal.jsonl:75,journal.jsonl:77 | active |
| 做个人中心/我的页先判页面类型：回答「我是谁、我有什么」的是个人中心，回答「产品怎么运行」的是设置页；同一条目不得两处都能改；注销必须在产品内可发起、不埋进条款页。 | 流程 | journal.jsonl:76 | 2 | journal.jsonl:76,journal.jsonl:78 | active |


## 如何晋升（5 步）

**硬门槛（三条缺一不写）**：同一 domain 下同一决策出现 ≥2 条独立证据（`explicit_preference` 或 `correction`）；证据来自不同任务或日期，不是同一次会话里的重复记录；用户在会话中明确确认过（复述、点头，或写进项目的 DESIGN.md）。

1. **记**：任务收尾时执行
   `python scripts/memory.py add --task "..." --signal explicit_preference --quote "用户原话" --decision "用户要什么"`
   没有真实反馈就记 `--signal none`；宁可空，不编。
2. **筛**：`python scripts/memory.py promote` 扫描 journal，输出「同域、决策等价、≥2 条证据」的候选。候选只是候选，不改任何文件。
3. **核**：回到 evidence_ref 指向的原文读上下文，排除巧合、单次场景和反讽；证据不足就停在候选。
4. **确认**：把规则复述给用户，得到明确确认。未确认不写。
5. **入册**：`python scripts/memory.py apply --rule "..." --domain 布局 --evidence 3,7`，交互输入 `y` 后写入本文件，status 记为 active。

## 季度重写

每季度最后一周做一次，把规则压到能一次读完的长度：

- 逐条复查 confirmations 与 status：新证据不足则降为 weakened；被用户明确否定的标 retired，保留一行原因；
- 合并同域近义规则，删掉「只描述偏好、没有设计动作」的条目；
- 重算 evidence_refs（journal 只追加不删，行号稳定），active 控制在 20 条以内；
- 文末记一行 `> 2026-Q4 重写：active N 条，retired M 条`；
- 改完跑 `python scripts/memory.py validate` 确认引用仍然可解析。

## 与采集协议的关系

journal 是原始记录（只追加），profile 是结论（可重写）。两者不一致时以 journal 为准。不要在 profile 里写「用户可能喜欢……」——没有证据的推测只配留在会话里，不配进文件。

账本口径（v80 方案③，用户选定）：第 1–69 行（v72 及更早）的字段 / evidence 历史债豁免校验，历史行一字不改；第 70 行起的新增行强校验。实现见 `scripts/memory.py` 的 `LEGACY_LAST_LINE`。
