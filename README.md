# Math Step Retrieval Harness

> 人在环中的数学错步骤规范化与精准推题系统

## Problem / 问题

传统题库搜题依赖题面文字相似度，无法识别学生真正的错误原因。同一道题，不同学生犯错的步骤不同，推荐的练习题也应该不同。

Traditional exercise search relies on surface-level text similarity, missing the real reason behind a student's mistake. Two students can fail the same question for completely different reasons — they need different practice.

## Solution / 解决方案

学生输入错题题面和错误步骤，系统将步骤归一化到标准教学环节，再基于步骤、错因、章节、难度做混合检索与重排，推荐真正对症的练习题。新内容经老师审核后入库，系统持续成长。

Students describe their wrong step in natural language. The system normalizes it to a canonical teaching step, then retrieves and reranks exercises by step, misconception, chapter, and difficulty — not just text similarity. New content grows through teacher review, not direct AI writes.

## Architecture / 架构

This project is built as an **AI Agent Harness** — the model is wrapped inside a controlled pipeline with tools, guardrails, human review gates, and eval regression.

本项目采用 **Agent Harness 架构** — 模型被包裹在一个可控 pipeline 中，包含工具调用、输出校验、人工审核门禁和评测回归。

```
学生输入题面 + 错误步骤（自由文本）
  → 错步骤规范化（标准步骤匹配 + LLM 结构化判别）
  → 混合检索 + 重排（步骤、错因、章节、难度）
  → 推荐对症练习题
  ↕
老师审核 review gate
  → 新内容入库（step aliases / question targets）
  → eval 回归验证系统未退化
```

**V1**：规则流水线 + LLM 结构化判别，Harness 外壳已完整。

**V1.5**：引入 LangGraph，离线增长流程升级为真正的 Agent Loop（自主拆解步骤、提议标签、遇到歧义挂起等待人工）。

## Key Engineering Highlights / 工程亮点

- **Canonicalization**：自由文本错步骤 → 标准教学环节，LLM 在候选集内做结构化判别
- **Hybrid Retrieval + Rerank**：步骤匹配 + 语义相似 + 错因 + 章节 + 难度，不只是题面搜索
- **Review-gated Memory Growth**：AI 只能提议，所有内容写入必须经老师审核，防止标签漂移
- **Eval Harness**：goldset 评测 + baseline vs step-aware 对比，每次改动可量化效果

## Tech Stack / 技术栈

- **AI Service**: Python · FastAPI · PostgreSQL · pgvector
- **BFF**: Java · Spring Boot（Week 6+）
- **Review UI**: Streamlit
- **DevOps**: Docker Compose

## Quick Start / 快速启动

```bash
cp .env.example .env
make up
make smoke
```

## Project Structure / 目录结构

```
services/ai-api/     AI 服务（规范化、检索、重排、评测）
services/java-bff/   企业后端入口（Week 6+）
taxonomy/            标准步骤和错因标签（YAML）
data/goldsets/       评测数据集
evals/               评测 runner 和报告
admin/review-ui/     老师审核界面（Streamlit）
docs/                架构文档、ADR、任务记录、面试资产
```
