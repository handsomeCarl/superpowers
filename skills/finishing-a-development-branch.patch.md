## 魔改说明：finishing-a-development-branch

在你 fork 的 Superpowers 仓库中，编辑 `skills/finishing-a-development-branch/SKILL.md`。

找到原版中「Verify tests」之后、「Present options (merge/PR/keep/discard)」之前的位置，插入以下内容：

```markdown
## External Model Review（harness.py 自动化 review）

在所有测试通过后、向人类汇报之前，必须执行外部模型 review。

这一步的目的是用一个**不同于当前 Fixer 的模型**做独立 review，
发现当前模型的盲区（参考 Claude Code 的多 subagent 并行 review 设计）。

执行：

```bash
py ~/harness.py review --base main --test-cmd "<项目测试命令>" 
py ~/harness.py notify
```

如果 `harness.py` 不存在或 `REVIEWER_API_KEY` 未设置，跳过此步骤并在最终报告中注明。

review 完成后：
- 如果 converged（exit code 0）：继续向人类汇报，附上 review 报告摘要
- 如果未 converge（exit code 1）：仍然向人类汇报，但标注有未解决的 review 问题

无论哪种情况，`harness.py notify` 会通过钉钉/Webhook 通知人类"开发完成，请回来检查"。

**不要自动 commit 或 push。** 让人类决定。
```
