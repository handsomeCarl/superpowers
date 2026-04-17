---
name: gate-check
description: Use after implementing an API endpoint or before starting frontend development. Validates interfaces meet project conventions (operationId, envelope, DTO, desensitization).
---

# Gate check（门槛校验）

## 后端出门槛

接口开发完成后，以下必须全部通过：

1. 每个接口有 operationId
2. 2xx 响应落到具体业务 DTO（不能是 object / any）
3. 响应遵守统一 envelope 结构
4. 入参/出参字段命名语义明确
5. 接口有完整 openAPI 注解

## 前端入门槛

开始前端开发前：

1. openAPI 文档比对，确保是最新版本
2. 基于新文档自动生成前端请求方法（TanStack Query 等）

## 原则
前后端门槛都源于 openAPI 规范这一 Single Source of Truth。
