---
id: source-20261202-beads
title: Beads - 面向 AI Agent 的持久化图任务账本
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/多智能体
  - 主题/AI编程
  - 主题/RAG与记忆
  - 主题/开发工具
  - 主题/开源资源
author: Steve Yegge / gastownhall
source_type: repo
source_url: https://github.com/gastownhall/beads
source_author: Steve Yegge
source_date: 2025-10-12
discovery_source: https://www.toutiao.com/article/7714263765491761698/
summary: Beads 是面向 AI 编程 Agent 的分布式图任务账本，用 Dolt 保存可版本控制、可查询、可同步的任务和依赖关系；它既是 Gas Town 的基础，也可以独立用于普通项目。
related:
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/Gas Town - 多智能体软件工厂与工作区编排器]]
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/_分类说明]]
---

# Beads - 面向 AI Agent 的持久化图任务账本

## Source summary

**Beads**（命令行工具 `bd`，官方仓库为 [gastownhall/beads](https://github.com/gastownhall/beads)）是一个基于 Dolt 的分布式图任务跟踪器，为 AI 编程 Agent 提供持久化、结构化的工作记忆。它用带依赖关系的任务图替代容易失控的 Markdown TODO 列表，让 Agent 在上下文压缩、会话重启或任务交接后继续工作。

Beads 最初由 Steve Yegge 发起，是 Gas Town 的底层工作账本，但不依赖 Gas Town：可以单独装进一个项目，为 Claude Code、Codex、Cursor 等 Agent 提供统一的任务状态和记忆入口。项目支持 macOS、Linux、Windows 和 FreeBSD，许可证为 MIT。

## 核心能力

- **依赖图任务**：任务可以建立阻塞、关联、重复、替代、回复和父子关系，`bd ready` 自动找出没有未解决阻塞的工作。
- **持久化与可审计**：任务、状态、指派人和变更历史写入 Dolt，适合 Git 式版本控制和审计。
- **多 Agent 协作**：哈希型任务 ID（如 `bd-a1b2`）减少并发创建冲突；任务可原子认领并记录交接。
- **上下文恢复**：`bd prime` 输出当前工作流上下文，`bd remember` 保存项目事实，帮助新会话快速恢复状态。
- **同步与分布式工作**：通过 Dolt remote 推送和拉取数据库，适合多机器、多分支或多个 Agent 协同。
- **消息和图谱链接**：支持带线程的消息任务，以及 `relates-to`、`duplicates`、`supersedes`、`replies-to` 等图关系。
- **上下文节省**：对已关闭任务做语义压缩，降低长期项目的上下文成本。
- **Agent / IDE 集成**：README 提供 Claude Code、Codex、Cursor、Factory 等集成方式，可用 `bd setup` 安装相应指导和钩子。

## 基本用法

```bash
# 安装后，在自己的项目中初始化；不需要把本仓库克隆进项目
bd init

# 查看可执行任务、创建任务、认领和关闭任务
bd ready
bd create 实现登录流程 -p 1
bd update <id> --claim
bd close <id>

# 获取 Agent 工作上下文和保存项目事实
bd prime
bd remember 项目使用 PostgreSQL 作为主数据库
```

README 明确建议：不要再用 Markdown TODO 列表做任务跟踪；让 `bd` 成为项目的结构化工作入口。对于不希望把 Beads 文件写入主仓库的个人场景，可以考虑 `--stealth` 模式。

## 技术关系

```text
AI Agent / 人类
      ↓ 读写 bd 命令
Beads 图任务账本
      ↓ Dolt 版本控制、同步与审计
Gas Town / 其他 Agent 编排器 / 普通项目
```

Beads 不是传统的向量记忆库：它的核心是可查询、可依赖、可审计的工作项图。它更适合保存任务、决策、交接和项目事实；语义检索型知识库仍应由专门的 RAG 或 memory 系统承担。

## 与 Gas Town 的关系

- Gas Town 用 Beads 保存 Agent 的工作状态和任务账本，再通过 Mayor、Polecat、Witness、Refinery 等角色完成编排。
- Beads 可以独立使用，不需要运行 Gas Town；如果只需要持久化任务和 Agent 上下文，先使用 Beads 的成本更低。
- 官方资料显示 Gas Town 已退役，Beads 仍作为独立项目和 Gas City 的共同基础继续存在。
- Beads 仓库从 `steveyegge/beads` 迁移到了 `gastownhall/beads`，旧地址由 GitHub 重定向；新增配置和文档应优先使用新地址。

## 适用场景与注意事项

### 适合

- 多 Agent 并行开发，需要防止任务重复认领或上下文丢失；
- 长周期项目，需要任务依赖、审计和跨会话记忆；
- 想让 Agent 读取统一任务状态，而不是把工作进度散落在对话和 Markdown 中；
- 需要在多台机器或多个工作区同步项目任务。

### 注意

- Beads 引入 Dolt 和数据库维护成本；小项目、一次性任务不一定值得引入。
- 任务图能保存“做什么”和“为什么”，不能自动替代代码审查、测试或发布审批。
- 共享数据库和 Agent 自动认领涉及权限与数据一致性，生产环境应先明确 remote、备份和恢复策略。
- 使用安装脚本或预编译二进制时，应按 README 核对 release checksum，不要盲信下载结果。

## 文章摘要与核实

用户提供的头条文章把 Beads 描述为“给 AI 员工用的工单系统、知识图谱和数据库”，并将它与 Gas Town 的非确定性幂等、原子任务链和 Agent 交接联系起来。这个比喻能帮助理解，但技术上更准确的说法是：Beads 是一个带依赖图和持久化能力的分布式任务账本，Gas Town 是建立在其上的多 Agent 工作区编排器。

文章中关于 Gas Town 退回 Wheelhouse、算力花费和生产量的数字，应视为文章对 Steve Yegge 播客或访谈的转述；本笔记以官方仓库 README 和项目官网的当前状态为准。

## 链接

- GitHub 仓库：https://github.com/gastownhall/beads
- README：https://github.com/gastownhall/beads/blob/main/README.md
- 官方文档：https://beads.gascity.com/
- Releases：https://github.com/gastownhall/beads/releases
- Issues：https://github.com/gastownhall/beads/issues
- npm 包：https://www.npmjs.com/package/@beads/bd
- Gas Town 配套项目：https://github.com/gastownhall/gastown
- 文章来源：https://www.toutiao.com/article/7714263765491761698/

## My takeaways

1. **定位**：Beads 是 Agent 工程中的“工作记忆账本”，不是泛用聊天记忆或向量数据库。
2. **最值得借鉴的设计**：依赖图、原子认领、可审计历史和跨会话恢复，这些机制比单纯增加上下文窗口更稳定。
3. **落地顺序**：先在一个项目中使用 `bd init`、`bd ready`、`bd update --claim` 和 `bd close`，确认团队愿意维护任务图后，再考虑 Dolt remote 和 Gas Town。
4. **检索关键词**：Beads、`bd`、Dolt、AI agent memory、distributed graph issue tracker、Gas Town。

## Related

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Gas Town - 多智能体软件工厂与工作区编排器]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/_分类说明]]