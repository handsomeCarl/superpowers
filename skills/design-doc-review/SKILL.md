---
name: design-doc-review
description: Use after brainstorming produces a design doc and before writing-plans. Reviews the spec for completeness, contradictions, requirement gaps, and compatibility with existing conventions.
---

# Design doc review

## 触发条件
brainstorming 完成设计文档后，在调用 writing-plans 之前，必须先调用此 Skill。

## Review 检查清单

对设计文档逐项检查，每项给出 PASS 或 FAIL：

1. **需求完整性**：用户故事每个场景是否都有对应设计？
2. **边界条件**：空值、异常输入、大数据量、并发是否已考虑？
3. **接口兼容性**：与现有模块的交互是否兼容（DTO、envelope）？
4. **约定遵守**：是否违反项目架构约定（分层规则、单向依赖）？
5. **脱敏要求**：涉及外部 API 时，数据脱敏方案是否已设计？
6. **可测试性**：设计是否支持独立测试？
7. **无矛盾性**：文档内部是否存在前后矛盾？
8. **YAGNI 检查**：是否引入了当前不需要的复杂度？

## 输出格式

| # | 检查项 | 结果 | 说明 |
|---|--------|------|------|
| 1 | 需求完整性 | ✅/❌ | 具体说明 |

## 决策
- 全部 PASS → 继续进入 writing-plans
- 存在 FAIL → 返回 brainstorming 修正，修正后重新 Review
