---
id: moc-ai-tools
title: AI 工具使用
type: moc
status: active
created: 2026-04-10
updated: 2026-12-21
tags:
  - 导航/人工智能
  - 主题/AI工具
summary: 汇总 AI 编码助手、LLM API 使用技巧、成本优化、prompt 工程和 Agent Skills 相关笔记入口。
---

# AI 工具使用

## Core notes

- [[30 知识资源/AI/Claude API Prompt Caching 失效根因与优化策略|Claude API Prompt Caching 失效根因与优化策略]]
- [[30 知识资源/AI/复杂任务下 AI 连贯开发工作流|复杂任务下 AI 连贯开发工作流]]
- [[30 知识资源/AI/AI编程Agent Skills方法论|AI编程Agent Skills方法论]]
- [[30 知识资源/其他/多平台文章同步发布方案|多平台文章同步发布方案]]
- [[50 来源资料/代码仓库/AI/Skills与方法论/mattpocock skills - AI编程Agent Skills|mattpocock skills - AI编程Agent Skills]]
- [[50 来源资料/代码仓库/其他/Wechatsync - 文章同步助手|Wechatsync - 文章同步助手]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/OpenMAIC - 开源多智能体交互课堂|OpenMAIC - 开源多智能体交互课堂]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/OpenClaw - 多平台 AI 助手|OpenClaw - 多平台 AI 助手]]
- [[50 来源资料/代码仓库/AI/多模态与模型/VoxCPM - 语音克隆 TTS|VoxCPM - 语音克隆 TTS]]
- [[50 来源资料/代码仓库/AI/RAG知识与记忆/RAG-Anything - 多模态一体化RAG框架|RAG-Anything - 多模态一体化 RAG 框架]]

- [[50 来源资料/代码仓库/AI/UI设计与美学/UI设计风格 Skills 资源清单|UI设计风格 Skills 资源清单]]

## Related MOCs

- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
- [[40 知识导航/Obsidian 与 AI|Obsidian 与 AI]]
- [[40 知识导航/工作流|工作流]]

## To expand

- AI 编码助手最佳实践
- LLM API 成本控制策略
- Prompt 工程技巧

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/Bright Data CLI - 终端网页数据采集工具|Bright Data CLI - 终端网页数据采集工具]]

- [[50 来源资料/代码仓库/AI/RAG知识与记忆/PAXM - Coding Agent 中立记忆适配器|PAXM - Coding Agent 中立记忆适配器]]：跨 Coding Agent 的持久记忆适配器，默认本地 SQLite，可换 Mem0/Zep 等 provider
- [[50 来源资料/代码仓库/AI/UI设计与美学/Ming-Image-0.1-Design - 视觉设计生成与图层分解|Ming-Image-0.1-Design - 视觉设计生成与图层分解]]：蚂蚁百灵 6B 文生设计 + 图层分解 + UI/PPT Skills
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/dsh-blender - DSH Blender 3D 生产插件|dsh-blender - DSH Blender 3D 生产插件]]：DeepSeek Harness 的 Blender 3D 生产插件（后台进程 + Skill/Helper 验收闭环）
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/dsh-game-studio - DSH 游戏工坊插件|dsh-game-studio - DSH 游戏工坊插件]]：DSH 侧栏小游戏工坊（一句话生成、试玩验收、AI 换装、单文件导出）

- [[50 来源资料/代码仓库/AI/多模态与模型/Strata - 消费级硬件本地大模型推理引擎|Strata - 消费级硬件本地大模型推理引擎]]：消费级硬件本地推理引擎，专家缓存+SSD 流式，OpenAI/Anthropic 兼容 API
- [[50 来源资料/代码仓库/AI/多模态与模型/Modly - 本地AI图像转3D桌面应用|Modly - 本地 AI 图像转 3D 桌面应用]]：本地 GPU 图像/提示词转三维网格，扩展模型 + 工作流 + Agent CLI
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/ego-lite - AI Agent 人机并行浏览器|ego-lite - AI Agent 人机并行浏览器]]：面向 Agent 的 Chromium，人机 Space 并行、语义快照降 Token，复用 Chrome 登录态（macOS）
- [[30 知识资源/AI/用AI更有野心的四维方法|用AI更有野心的四维方法]]：速度/高度/深度/广度抬目标；专家工具+外部验证+名词改动词
- [[50 来源资料/文章/用AI更有野心 - Claude Code负责人方法教程|用AI更有野心：Claude Code负责人的方法教程]]
- [[30 知识资源/AI/Poteto倒金字塔 - Agent信任环境工程|Poteto倒金字塔 - Agent信任环境工程]]：Agent 信任环境五层模型；审证据不审代码
- [[50 来源资料/文章/All Code Is Slop深度解析 - 如何让Agent写不出垃圾代码|All Code Is Slop深度解析]]：poteto 演讲全文整理（含图片）
- [[50 来源资料/代码仓库/AI/Agent工具与中间件/Windows-MCP - Windows 桌面 Computer Use MCP|Windows-MCP - Windows 桌面 Computer Use MCP]]：Windows 原生 UIA 的 Computer Use MCP，任意 LLM 可操控桌面

- [[50 来源资料/代码仓库/AI/Agent工具与中间件/冷咖啡 gpt6-Astra - 多 Agent 破甲工作台|冷咖啡 gpt6-Astra - 多 Agent 破甲工作台]]：多 AI 客户端开源破甲技能安装器 + coldcoffeeai 中转（资源索引，注意合规）
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Antumi - 多 Agent 协作桌面工作台|Antumi - 多 Agent 协作桌面工作台]]：已有 Agent CLI 的多 Agent 桌面工作台（额度接力 / IM 答疑 / 手机协同）
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Orca - 并行编程 Agent 桌面 IDE|Orca - 并行编程 Agent 桌面 IDE]]：并行 worktree 的 Agent IDE，BYO 订阅，Slack/GitHub/Linear Bot 与手机跟进