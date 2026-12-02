---
id: source-20261202-gas-town
title: Gas Town - 多智能体软件工厂与工作区编排器
type: source
status: active
project_status: retired
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/多智能体
  - 主题/AI编程
  - 主题/开发工具
  - 主题/开源资源
author: Steve Yegge
source_type: repo
source_url: https://github.com/gastownhall/gastown
source_author: Steve Yegge
source_date: 2026-01-01
discovery_source: https://www.toutiao.com/article/7714263765491761698/
summary: Gas Town 是 Steve Yegge 开源的多智能体工作区管理与编排系统：把多个 AI 编程 Agent 组织成有持久身份、任务交接、监控和合并队列的软件工厂。项目官方页面已标注 Gas Town 退役，后继方向是 Gas City。
related:
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/Beads - 面向 AI Agent 的持久化图任务账本]]
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/_分类说明]]
---

# Gas Town - 多智能体软件工厂与工作区编排器

## Source summary

**Gas Town**（[gastownhall/gastown](https://github.com/gastownhall/gastown)）是 Steve Yegge 开源的多智能体工作区管理器，用来协调 Claude Code、GitHub Copilot、Codex、Gemini 等 AI 编程 Agent，在多个 Git 项目上并行工作。它把 Agent 的任务状态放进 Git-backed hooks，并以 [Beads](https://github.com/gastownhall/beads) 记录结构化工作项，解决 Agent 重启后的上下文恢复、交接和多人并发合并问题。

官方 README 的定位是让约 20 到 30 个 Agent 在同一套工作区内协作。官方介绍页目前已将 Gas Town 标记为 retired，后继方向为 Gas City。因此这篇笔记适合用来理解其架构和工程经验，不应直接把它当作仍在持续演进的首选生产方案。

## 核心架构

- **Town**：总工作区，保存多个项目、Agent 和配置，通常以 `~/gt/` 为总部。
- **Rig**：一个 Git 项目的容器，负责管理该项目关联的 Agent。
- **Mayor**：全局协调 Agent，了解工作区、项目和其他 Agent 的状态。
- **Crew**：人类在某个 Rig 中的个人工作空间。
- **Polecat**：有持久身份但会话短暂的工作 Agent；会话结束后身份和工作历史仍保留。
- **Hooks**：依托 Git worktree 的持久化 Agent 工作状态，支持崩溃恢复和交接。
- **Beads**：Git-backed 结构化工作账本，记录任务、依赖、状态和交接信息。
- **Witness、Deacon、Dogs**：分别负责单 Rig 监控、跨 Rig 巡检和基础设施维护。
- **Refinery**：每个 Rig 的合并队列处理器，负责验证、批量合并和失败隔离。
- **Convoy**：把多个 Bead 打包分派给 Agent 的工作单元。
- **Molecules**：由 Formula 实例化的多步骤工作流，支持检查点和恢复。

## 主要能力

- **持久化上下文与交接**：任务状态写入 Git hooks 和 Beads，Agent 崩溃、退出或换实例后可以继续工作。
- **多项目、多 Agent 并行**：用 Town 管理多个 Rig，用 Polecat 分派具体工作，Agent 之间通过身份、邮箱和交接机制协作。
- **自动监控与恢复**：Witness 监控单项目的 Agent，Deacon 执行后台巡检，必要时由 Dogs 处理基础维护。
- **合并队列与验证门**：Refinery 串行化合并，批量处理完成的工作，并在验证失败时隔离问题或重新分派。
- **结构化长任务**：Beads 提供依赖图，Formula 和 Molecule 将复杂任务拆成可追踪步骤，Convoy 负责批量调度。
- **多运行时方向**：README 以 Claude Code 为默认运行时，同时提供 Codex、Copilot、Gemini、Cursor 等替代运行时配置说明。

## 基本工作流

```text
建立 Town → 添加 Rig（Git 项目）→ 启动 Mayor、Witness、Refinery
       → 创建或分派 Beads → Polecats 并行执行
       → Witness 监控 → Refinery 验证并合并 → 人类审查结果
```

常见命令包括：

```bash
gt install ~/gt --shell --git
gt up
gt doctor --fix
gt rig add <name> <git-repository>
gt sling <bead-id> <rig>
gt status
gt done
```

## 安装与适用边界

- 原生安装需要 Git、Go、Beads（`bd`）和 Dolt；完整的 tmux 角色还需要 tmux 和对应的 Agent CLI。
- Windows 原生安装可以编译和使用 CLI，但 README 建议把完整 tmux 工作流放在 WSL 或其他 Linux 环境；纯 PowerShell 更适合最小 CLI 模式。
- 这是高复杂度的 Agent 编排系统，不适合只有一个 Agent、短任务或不愿维护后台进程的项目。引入前应先评估 API 消耗、权限边界、合并验证和人类审查能力。

## 文章摘要与核实

用户提供的头条文章《预言“一半程序员失业”的人，年底亲手拆了自己的AI工厂》（2026-12-01，通俗易懂的ai）以 Steve Yegge 的 Gas Town 实践为主线，重点讲了：

- Beads 作为基于 Git 的 Agent 记忆图谱和工单账本，Gas Town 作为重型并发软件工厂；
- 非确定性幂等、原子任务链、GUPP 和 tmux 终端总线等工程思路；
- 文章声称的成本、规则数量、日合并量和人类精力消耗，用来说明多 Agent 的瓶颈会转向燃料成本、审查、测试和发布；
- 后续退回更简单的 Wheelhouse，并建议企业先尝试只调查、提问、写文档而不直接执行的 TPM Agent。

需要区分的事实：

1. 文章中的“约 150 万美元算力”“每天 230 到 300 项”等数字属于文章对播客或访谈的转述，不等同于仓库 README 的可复现实验数据。
2. Gas Town 官方页面当前明确写着项目已退役，后继方向是 **Gas City**；Wheelhouse 在文章中是演化阶段名称，不应据此臆造一个 `steveyegge/wheelhouse` GitHub 仓库。
3. Beads 是可以脱离 Gas Town 独立使用的项目，当前官方仓库已迁移到 `gastownhall/beads`；旧的 `steveyegge/beads` 链接会由 GitHub 重定向。

## 链接

- GitHub 仓库：https://github.com/gastownhall/gastown
- README：https://github.com/gastownhall/gastown/blob/main/README.md
- Issues：https://github.com/gastownhall/gastown/issues
- Releases：https://github.com/gastownhall/gastown/releases
- Steve Yegge 官方介绍：https://www.yegge.ai/gastown
- Gas City（后继方向）：https://github.com/gastownhall/gascity
- Beads 配套项目：https://github.com/gastownhall/beads
- 文章来源：https://www.toutiao.com/article/7714263765491761698/
- 文章参考的 InfoQ 线索：https://www.infoq.cn/

## My takeaways

1. **核心价值**：Gas Town 的价值不只是同时启动很多 Agent，而是把身份、任务、交接、监控和合并做成可持久化的工程系统。
2. **主要代价**：编排层越重，后台 Agent、模型调用、Dolt、Git、tmux 和故障恢复本身越需要维护；没有稳定任务流时，复杂度可能超过收益。
3. **可复用思想**：Beads 的持久化任务图、Refinery 的串行合并、Witness 的巡检和 Molecule 的检查点，比 Gas Town 的具体角色命名更适合迁移到其他 Agent Harness。
4. **当前检索入口**：优先看 `gastownhall/gastown`、`gastownhall/beads` 和 Gas City，不要只按文章中的 Wheelhouse 名称搜索。

## Related

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Beads - 面向 AI Agent 的持久化图任务账本]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/_分类说明]]