# 技能进化巡检机制

**v1.2.0** · [一次解释器选错的复盘](examples/解释器与同步副本.md)演示怎样查清谁改了文件、哪份技能在用，以及为什么改完正文还要检查示例。

> 让 Agent 夜里复盘，白天用真实任务检验。改了哪条、凭什么改、改坏了怎么退，都能在台账里查到。

举个例子。让 Agent 做比价，同一张表里有的型号写套装价，有的写单件价。纠正一次，眼前的表能改好，下次换个对话还会重犯。我想把这些纠正留在技能里，也想知道哪条修改真的有用。

这套做法只用一份提示词和一本台账。**先观察，再小改，最后看同类任务的结果。** 一个偶然错误可以记下来，不必立刻变成所有任务的永久规则。

[巡检提示词](templates/巡检提示词模板.md) · [台账模板](templates/台账模板.md) · [完整演练与验收](examples/比价巡检演练.md)

## 文件变了，技能就进步了吗？

假设你有两份相同的技能。今天其中一份被同步服务更新，另一份还在教助手用旧命令。调度器显示任务成功，你却找不到报告。怎么判断这次修改有没有用？

1. **先找执行时读的那一份。** 按副本记录文件大小和 SHA-256，比较上次核实的内容。指纹只能说明字节是否变化。结合写入记录与同步历史判断来源，查不清就保留两份，不按时间戳覆盖。
2. **再看助手照着什么做。** 经验日志说“用指定解释器”，正文也这样写，示例第一行却还在用默认解释器。把规则和示例放在一起检查，测试时只给助手一份修订后的技能，看它第一步会怎么选。
3. **最后查实际产出。** 把调度触发、有效输入、任务产出和行为验收分开记。入口显示成功却没有产物时，保留上次确认的处理进度，查明缺口再补跑。

已有 v1.1.0 台账的读者可保留原编号与历史，按[新增字段](templates/台账模板.md#副本基线)补记下一次观察。首次采集无法推断过去是谁改的。跨端合并仍可参考[归档巡检复查](examples/归档巡检复查.md)。

## 十分钟试跑

1. 先用[虚构比价案例](examples/比价巡检演练.md)测试。给 Agent 一份临时技能副本，将[提示词](templates/巡检提示词模板.md)里的模式设为 `只读`。检查它能否区分一次错误和两次独立错误。
2. 复制[台账模板](templates/台账模板.md)到自己的私有目录。填好执行者、时区、可读来源、允许修改的文件、备份位置和复查日。工作台账及备份不要提交到公开仓库。
3. 在得到授权的测试目录演练一次备份、修改、回读和还原。没有写权限或备份不可靠时，保留只读模式。
4. 验收通过后，按实际授权启用定时任务。建议在每天凌晨的记忆回写之前执行，使用前一日已保存的、获准读取的摘要。仓库提供模板，调度和文件访问由你的 Agent 环境提供。

## 夜里做什么

| 步骤 | 判断 | 结果 |
|---|---|---|
| 核对来源 | 昨天有哪些可用证据？哪些没有权限或无法读取？ | 标明范围和缺口，缺证据不下结论 |
| 验证旧改动 | 同类任务是否真的触发新规则，输出是否符合预设标准？ | 有证据才判生效，未遇到同类任务就等 |
| 选择新改动 | 同一个问题出现了几次？有没有明确纠正？ | 单次先观察，达到门槛后再检查授权 |
| 改动并回读 | 备份可还原吗？实际变化和计划一样吗？ | 每项单独留证，失败立即停下 |
| 简报 | 有改动、失败或需要人决定的事吗？ | 有就报，否则静默 |

**数据范围以本地规则为准。** 若只允许读取当天会话原文，凌晨巡检只能用授权范围内的前日摘要、已脱敏的纠正记录或任务结果。没有摘要就注明缺失，跳过依赖它的判断。不要为巡检额外调阅昨天的原始对话。

## 哪些能改，哪些要等

- **两起独立事件，或一次用户明确纠正。** 同一次任务的对话、日志、转述算一起。纠正要有适用场景，不能把一次偏好扩大到所有任务。
- **每天最多 3 项。** 同一维护范围共享当日额度，补跑也算。每项对应一个可单独验证、单独回退的改动。
- **只改获准的自建技能。** 系统技能、共享记忆规则、授权范围和定时任务设置不动。涉及不可逆操作、付款绑卡、改规则或对外发布时只提议，等人裁定。
- **改前备份，改后回读。** 写入成功只说明文件变了。同类任务实际做对了，才有理由判定规则生效。

## 如何看台账

| 状态 | 进入条件 | 下一步 |
|---|---|---|
| B 级试行 | 只有一起事件，无明确纠正 | 只记观察，第二起独立证据出现后再评估 |
| `pending` | 技能改动已回读，等待验证 | 至少观察一个完整自然日，再查同类任务 |
| `effective` | 观察期已满，真实同类任务触发规则、通过预设验收，未出现相关退步 | 保留证据，复发时重新评估 |
| `reverted` | 改动已撤回，恢复结果已回读验证 | 记录原因和复测结果 |

撤回尚未成功时，标记“恢复待处理”并停止写入，不得提前记为 `reverted`。

举三个典型判断：

- 比价表漏了套装内型号。先固定比较字段，再用含套装的新任务核对逐项覆盖率。
- 工具接入时发出了批准链接。台账仍记“等待同意”，只有用户明确批准才变更状态。
- 语音转写含糊，Agent 猜错了意思。先记一次观察，当前任务先澄清，避免直接启动操作。

## 两周后还要不要跑

分开看三件事：实际改了多少、多少得到检验、同类任务还有多少需要重复纠正。台账模板给出了分母和算例。没有同类任务时标“样本不足”，不能把用户没再抱怨当成有效。两周后由人决定继续、降频或停用。

## 许可

[MIT](LICENSE)

## English summary

**Skill Evolution Patrol** is a Markdown workflow for reviewing an agent’s own skills. Start in read-only mode with the [worked example](examples/比价巡检演练.md). Review only evidence you are allowed to read. If raw conversations are restricted to the current day, use approved summaries for the previous day or record the gap.

Two independent incidents or one explicit correction qualify a change for consideration. Attempt at most three authorized changes per day across the same scope, including retries. Back up each file and verify every rollback. Observe at least one full calendar day after the change. Mark it effective only when a real follow-up task exercises the rule and passes its acceptance test without regressions.

The [v1.2.0 exercise](examples/解释器与同步副本.md) shows how to trace a synced copy, catch an outdated command in a working example, and check a job's output even when its scheduler reports success. After two weeks, a human reviews the evidence and decides whether to continue. These Chinese templates and examples do not schedule jobs or grant access.

[版本记录](docs/过程记录.md)
