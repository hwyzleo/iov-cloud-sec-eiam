# SPEC-Driven Development 约束文档
- 参考 Notion Page ID: 37d0ec7a4b9280bd8c84c922f57f6d3e

# 全局研发环境与行为准则
- 参考 Notion Page ID: 37d0ec7a4b928005aee8d863af5b2518

# 开源车联网研发与行为准则
- 参考 Notion Page ID: 37d0ec7a4b92802d8915c7c310e24486

# 当前项目需求文档
- 参考 Notion Page ID: 41a0ec7a4b9280aa96f6cdb208b0adef
- 变更记录 Notion Page ID: 41a0ec7a4b9280968b85db11bf7557e2

# 当前项目设计文档
- 参考 Notion Page ID: 41a0ec7a4b928034a7a7e703daf1458c
- 变更记录 Notion Page ID: 41a0ec7a4b928070bad0f09a15b94360

# 当前项目系统架构文档
- 参考 Notion Page ID: 41a0ec7a4b9280709372eb3b01ea8d3e

# 当前项目功能架构文档
- 参考 Notion Page ID: 41a0ec7a4b928003a5ace5a87808ffd8

# 当前项目数据库文档
- 参考 Notion Page ID: 41a0ec7a4b92807388f5df92f08a2196

# 当前项目错误码文档
- 参考 Notion Page ID: 41a0ec7a4b928016aaa8fc267d3d0967

# graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- Before answering architecture or codebase questions, read graphify-out/GRAPH_REPORT.md for god nodes and community structure
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- For cross-module "how does X relate to Y" questions, prefer `graphify query "<question>"`, `graphify path "<A>" "<B>"`, or `graphify explain "<concept>"` over grep — these traverse the graph's EXTRACTED + INFERRED edges instead of scanning files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)
