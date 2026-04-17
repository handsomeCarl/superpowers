## 魔改说明：brainstorming

在你 fork 的 Superpowers 仓库中，编辑 `skills/brainstorming/SKILL.md`。

### 改动 1：在 `Explore project context` 之后加入知识召回

```markdown
## 知识召回（Knowledge Recall）

在开始讨论需求之前，必须先召回已有经验：

1. 搜索 `docs/superpowers/specs/` 下已有设计文档，提取相关设计决策
2. 搜索 `docs/superpowers/plans/` 下已有实施计划，提取类似功能的经验
3. 搜索 AGENTS.md / CONVENTIONS.md，提取：
   - 入参/出参 DTO 的语义约定
   - 应遵循的 envelope 结构
   - openAPI decorator 规范
   - 命名约定、分层架构规则
4. 将召回的内容作为讨论的背景参考

如果没有找到相关经验，正常继续。
```

### 改动 2：删除 Visual Companion

删除 `Visual questions ahead?` 判断分支和 `visual-companion.md` 引用。

原因（来自博主）：粒度不合适（要演示布局生成线框图更高效），不自举（把人替换成 Agent 后交互页面是冗余的）。
