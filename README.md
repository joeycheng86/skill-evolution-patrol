# 技能进化巡检机制

> 让 Agent 每天夜里自己复盘、自己改技能，但改什么、改没改对，人能看懂、能审计、能叫停。

Agent 用久了会犯同样的错：查一半下结论、凭记忆给步骤、把探索路线记成已批准。每次靠人纠正，纠正完下次还犯，因为纠正只活在那次对话里。

这个机制把纠正变成制度：**每晚定时巡检前一天的对话，把重复错误写进 Agent 自己的技能和工作约定，次日验证改动有没有生效，两周后用台账决定这个机制本身去留。**

不是算法优化，不跑训练。就是一份提示词 + 一本台账 + 几条护栏。已真实运行，台账里有生效、待验证、试行三种状态的真实条目。

## 怎么跑

每晚固定时间（回写记忆之前），Agent 执行一次巡检：

1. **审昨天**：读前一天对话记录、用户纠正、错误与返工、定时任务异常。数据源读不到就如实标注跳过，不假装审过。
2. **验旧改**：台账里 pending 的改动，逐条看昨天有没有同类任务检验过：生效标 effective，没检验继续 pending，改坏了标 reverted 并回滚。
3. **定新改**：新信号按门槛分级（见护栏），最多改 3 项。
4. **留痕**：改前备份、改后回读、台账登记证据和改动内容。
5. **简报**：有改动或需人裁定才报，无事静默。

## 护栏（这套机制的灵魂）

- **两信号才改**：≥2 起独立事件，或用户明确纠正一次，才允许直接改技能。单起事件只记 **B 级试行**：写下试行口径，再遇一次才升级。防的是拿一次偶然当规律，越改越偏。
- **每天最多 3 项**：改多了验证不过来，也分不清哪项生效。
- **改前备份，改后回读**：备份按日期存，改完读回来确认落盘，不报「应该改好了」。
- **只改自己的**：只改自建技能和流程约定；系统技能只读；记忆库规则本身、定时任务频率不动。
- **红线只提议**：碰四条红线（不可逆/花钱/改规则/对外）的优化，只写提议等人裁定，不自决。
- **台账两周复查**：机制跑满两周，人看台账裁定继续、降频还是砍掉。看三件事：改动生效多少、回滚多少、重复纠正有没有变少。机制自己也要被审计，防巡检变成凑数表演。

## 台账长什么样

每条改动一行状态：`pending`（待次日验证）/ `effective`（已验证生效）/ `reverted`（改坏回滚）/ `B级试行`（单起观察）。每条带证据：哪天、用户原话或事件、改了哪个文件的哪一节。

真实样例（脱敏）：

- 购物对比技能新增「统一字段、全量清点」：证据是一天内多次被纠正字段不统一、漏品牌、漏组合链接里的隐藏型号。次日同类任务全程统一口径、无纠正复发，标 effective。
- 工具选型技能新增「入网同意」：证据是把「发了批准链接」误记成「用户已批准」。改动写明：发链接不等于同意，用户说不了解即暂不同意，先讲清暴露什么、如何退出，再等明确点头。
- B 级试行：语音转写含糊时猜测意图并启动动作，单起无明确纠正，只记试行口径「转写不清只复述确认」，再遇升级。

## 为什么不用算法自进化

市面上有 DSPy/GEPA 类技能优化工具，适合有评测集的编码场景。个人 Agent 的错误大多是流程性的：查一半下结论、口径不统一、同意状态记错。这类错误没有自动评分函数，证据就是用户的纠正原话。台账机制把证据、改动、验证串成链，人随时能查「这条规则为什么存在、生效没有」。

## 快速开始

1. 给你的 Agent 建一个每晚定时任务，提示词用 `templates/巡检提示词模板.md`。
2. 台账文件用 `templates/台账模板.md`，备份目录按日期分。
3. 定两周后的复查日期，写进日历或定时任务。
4. 头几天看简报，确认它改的是真问题不是凑数；凑数就收紧门槛或停掉。

## 许可

MIT。

## English Summary

**Skill Evolution Patrol** — a nightly self-review loop that turns user corrections into durable agent behavior. Each night the agent audits yesterday's conversations, verifies whether previous skill edits actually took effect, and applies at most three new edits. Guardrails: two independent signals (or one explicit user correction) before any direct edit, single incidents stay as B-level trials, backup before editing and read-back after, red-line items only proposed never self-decided. A ledger tracks every change as effective / pending / reverted, and after two weeks the human audits the ledger to keep, slow down, or kill the mechanism itself. No training, no optimization algorithms — one prompt, one ledger, a few guardrails.
