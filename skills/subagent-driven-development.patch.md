## 魔改说明：subagent-driven-development

在你 fork 的 Superpowers 仓库中，编辑 `skills/subagent-driven-development/SKILL.md`。

在 subagent 调度部分加入容错层：

```markdown
## Subagent 容错编排

启动 subagent 时注入指令：
"遇到以下情况立即返回对应状态，不要自行猜测：
- 需要了解项目背景 → NEEDS_CONTEXT
- 遇到阻塞性问题 → BLOCKED
- 完成但有疑虑 → DONE_WITH_CONCERNS
- 正常完成 → DONE"

编排层处理逻辑：
- NEEDS_CONTEXT → 自动补充上下文后重新调度同一 subagent
- BLOCKED → 记录问题，跳过当前任务，标记待人工处理
- DONE_WITH_CONCERNS → 记录疑虑，继续下一任务，最终汇总给人
- DONE → 进入 Review 流程

每个 subagent 只接收完成任务所需的最小上下文（任务描述 + 相关文件路径 + 项目约定），
避免 subagent 的问题污染 main agent 上下文。
```
