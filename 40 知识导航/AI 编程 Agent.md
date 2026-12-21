---
id: moc-ai-coding-agent
title: AI 编程 Agent
type: moc
status: active
created: 2026-06-18
updated: 2026-12-21
tags:
  - 导航/人工智能
  - 主题/AI编程Agent
aliases:
  - Coding Agent
  - AI Agent 编程工具
summary: AI 编程 Agent 主题导航，用于组织 Agent 框架对比、OpenCode 原理、编排机制、上下文管理和工具扩展相关笔记。
---

# AI 编程 Agent

## 主题说明

这个主题用于沉淀 AI 编程 Agent 的框架、编排机制、上下文管理、工具系统、权限控制和长期使用经验。

## 入门路径

- [[30 知识资源/AI/主流 AI 编程 Agent 框架对比|主流 AI 编程 Agent 框架对比]]：先建立 OpenCode、Codex、Claude Code 的整体对比视角。
- [[30 知识资源/AI/OpenCode Agent 编排核心原理|OpenCode Agent 编排核心原理]]：再深入理解 OpenCode 的 Agent 循环、工具调用、Prompt 分层和上下文管理。

## 核心笔记

- [[30 知识资源/AI/主流 AI 编程 Agent 框架对比|主流 AI 编程 Agent 框架对比]]
- [[30 知识资源/AI/OpenCode Agent 编排核心原理|OpenCode Agent 编排核心原理]]
- [[30 知识资源/AI/AI编程Agent Skills方法论|AI编程Agent Skills方法论]]
- [[30 知识资源/AI/复杂任务下 AI 连贯开发工作流|复杂任务下 AI 连贯开发工作流]]
- [[30 知识资源/AI/Poteto倒金字塔 - Agent信任环境工程|Poteto倒金字塔 - Agent信任环境工程]]：五层信任环境；审证据不审代码；纠正即落确定性检查

## 来源资料

- [[50 来源资料/代码仓库/游戏开发/Claude-Code-Game-Studios - Claude Code 游戏工作室模板|Claude-Code-Game-Studios - Claude Code 游戏工作室模板]]：Claude Code 游戏工作室模板（正文在游戏开发分类；49 智能体、75 技能，Web / Godot 4 / Unity / Unreal 5）


- [[50 来源资料/文章/All Code Is Slop深度解析 - 如何让Agent写不出垃圾代码|All Code Is Slop深度解析]]：Lauren Tan（poteto）AI Engineer CODE 2026 演讲全文整理（含幻灯片图）
- [[50 来源资料/代码仓库/AI/Skills与方法论/mattpocock skills - AI编程Agent Skills|mattpocock skills - AI编程Agent Skills]]

- [[50 来源资料/代码仓库/AI/Skills与方法论/Superpowers - Agent Skills 框架|Superpowers - Agent Skills 框架]]：obra 开源的 Agentic Skills 框架与完整 SDLC 方法论，279k+ Stars，支持 Cursor/Claude Code/Codex 等 15+ 平台

- [[50 来源资料/代码仓库/AI/Skills与方法论/Archify - 交互式架构图 Agent Skill|Archify - 交互式架构图 Agent Skill]]：把想法/仓库变成可交互 HTML 架构图与 explainer 的 Agent Skill（Cursor/Claude Code/Codex/OpenCode）

- [[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件|unity-agent-plugin - Unity官方Agent技能插件]]：Unity 官方 Agent Skills 插件（正文在游戏开发分类；Skill + CLI + 编辑器控制）
- [[50 来源资料/代码仓库/游戏开发/awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集|awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集]]：多引擎游戏开发 77 Skills + 路由器（正文在游戏开发分类）

- [[50 来源资料/代码仓库/AI/UI设计与美学/Impeccable - AI编程Agent设计词汇与反AI味检测|Impeccable - AI编程Agent设计词汇与反AI味检测]]：AI 编程 Agent 的设计词汇、PRODUCT.md/DESIGN.md 上下文与 62 条确定性反 AI 味检测规则
## 后续可扩展方向

- Agent 记忆系统
- Subagent 编排模式
- Prompt Caching 与上下文压缩
- 工具权限与安全策略
- OpenCode、Claude Code、Codex 的实际使用复盘


- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Agent Substrate - AI Agent 大规模运行时|Agent Substrate - AI Agent 大规模运行时]]：Google 开源 Agent 大规模运行时，K8s 之上 30 倍超售、亚秒级挂起恢复

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/JIT-Agent - 即时生成 Agent Harness|JIT-Agent - 即时生成 Agent Harness]]：按任务即时生成 agent harness（Model-as-a-Harness），四模块结构化 + 测试时进化


- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]：跨平台 Rust 终端多路复用器，AI 编码 Agent 任务控制中心，持久 session + worktree 编排 + UHP 1.0


- [[50 来源资料/代码仓库/AI/RAG知识与记忆/PAXM - Coding Agent 中立记忆适配器|PAXM - Coding Agent 中立记忆适配器]]：本地优先、provider 中立的跨 Agent 记忆适配器（SQLite 默认；Codex/Claude/OpenCode/Cursor/MCP）
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/OpenAgentCore - OpenAI Agents API 自托管运行时|OpenAgentCore - OpenAI Agents API 自托管运行时]]：MiniMax 开源自托管 OpenAI Agents API，多原生 Harness（Codex/Claude Code/MiniMax Code）+ 可插拔沙箱
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/codex-with-chatgpt - ChatGPT 规划大脑与 Codex 执行桥|codex-with-chatgpt - ChatGPT 规划大脑与 Codex 执行桥]]：把 ChatGPT 网页版当 Codex 的规划/审查大脑，只读 MCP + OAuth，执行权仍在 Codex
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/ego-lite - AI Agent 人机并行浏览器|ego-lite - AI Agent 人机并行浏览器]]：Agent 专用浏览器（Space 并行 + ego-browser Skill），与 BrowserSkill 互补
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Reasonix - DeepSeek 缓存优先编码 Agent|Reasonix - DeepSeek 缓存优先编码 Agent]]：DeepSeek 缓存优先开源编码 Agent，三层上下文隔离，实测命中率可达 99.82%；CLI/桌面/VS Code，MIT

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Codex - OpenAI 终端 Coding Agent|Codex - OpenAI 终端 Coding Agent]]：OpenAI 官方本地终端 Coding Agent（Rust / Apache-2.0），交互 TUI + exec/CI + review + Skills/MCP/云端交接
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/Windows-MCP - Windows 桌面 Computer Use MCP|Windows-MCP - Windows 桌面 Computer Use MCP]]：Windows Computer Use MCP（UIA，非 OCR），给 Agent 系统级动手能力

- [[50 来源资料/代码仓库/AI/Agent工具与中间件/冷咖啡 gpt6-Astra - 多 Agent 破甲工作台|冷咖啡 gpt6-Astra - 多 Agent 破甲工作台]]：十五席位开源技能一键备份写入/卸载桌面工作台，附中转可视化与工具箱
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Antumi - 多 Agent 协作桌面工作台|Antumi - 多 Agent 协作桌面工作台]]：多 Agent 桌面值班台，统一 Claude Code/Codex/Cursor 等；额度换号、IM 答疑、worktree 并行
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Orca - 并行编程 Agent 桌面 IDE|Orca - 并行编程 Agent 桌面 IDE]]：开源 Agent IDE，隔离 worktree 并行跑 Claude Code/Codex 等 CLI，含 Bot、远程运行与移动端