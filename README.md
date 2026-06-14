# 🚀 企业级智能 Agent 平台（Agent Platform）

## 📌 项目简介

本项目是一个企业级智能 Agent 平台，基于 LangGraph 构建多智能体状态机执行框架，融合 Text-to-SQL、RAG 检索增强与 MCP 工具调用能力，实现自然语言驱动的数据查询、知识问答与跨系统自动化执行。

系统支持复杂任务拆解、多工具链协同执行、自反馈修复（Self-Refinement）以及全链路可观测性追踪，具备面向企业系统的扩展能力。

---

## 🧠 核心能力

### 1️⃣ Text-to-SQL 智能查询
- 自然语言生成 SQL
- 多表 Join 推理
- Schema-aware 语义增强
- SQL 执行校验与自动修复

---

### 2️⃣ RAG 检索增强系统
- Schema RAG（数据库结构理解）
- Business RAG（指标与业务口径）
- 混合检索（BM25 + 向量检索）
- Rerank 语义排序优化

---

### 3️⃣ MCP 工具调用体系
- 统一工具调用协议（MCP）
- 支持 CRM / IM / Ticket / API 等系统
- 多工具链协同执行（Tool Chaining）
- 权限控制与风险等级管理

---

### 4️⃣ 多 Agent 状态机编排（LangGraph）
- Intent → Planner → Executor → Reflection 执行链路
- 状态驱动任务流转（State Machine）
- 多步骤任务拆解与依赖执行
- 失败重试与自动修复机制

---

### 5️⃣ 可观测性系统
- 全链路 Trace（OpenTelemetry）
- Agent 执行过程记录
- SQL / Tool / RAG 调用日志
- 支持问题回溯与调优分析

---

## 🏗️ 系统架构
