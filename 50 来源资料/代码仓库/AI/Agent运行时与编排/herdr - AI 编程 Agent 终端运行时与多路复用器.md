---
id: source-20261202-herdr
title: herdr - AI 编程 Agent 终端运行时与多路复用器
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/多智能体编排
  - 主题/AI编程Agent
  - 主题/终端工具
  - 主题/Rust
source_type: repo
source_url: https://github.com/herdrdev/herdr
source_author: herdrdev
source_date: 2026-03-27
source_article_url: https://www.toutiao.com/article/7687939579559445034/
summary: Rust 编写的 AI 编程 Agent 终端运行时与多路复用器：持久化终端会话、识别 Agent 状态、支持远程机器与 CLI/Socket API 编排；Apache-2.0。
related:
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/Runner - 本地 AI Agent 编排器|Runner - 本地 AI Agent 编排器]]
  - [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]
  - [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
---

# herdr - AI 编程 Agent 终端运行时与多路复用器

## 一句话定位

**herdr** 是面向 coding agent 的终端运行时与工作区管理器。它保留 tmux 式分屏、标签页、断开与重连体验，但进一步理解 Agent 的工作状态，并通过 CLI 与本地 Socket API 支持 Agent 之间协作。

- GitHub：[herdrdev/herdr](https://github.com/herdrdev/herdr)
- 官网：[herdr.dev](https://herdr.dev/)
- 技术栈：**Rust**，单二进制，无 Electron
- 支持平台：macOS、Linux；Windows 支持处于 beta/预览阶段
- 支持 Agent：Claude Code、Codex、Cursor、OpenCode、Grok 等
- 当前仓库许可：**Apache-2.0**（以 2026-12-02 GitHub 仓库 README 和元数据为准）

## 解决的问题

传统 tmux 能管理终端进程，但不了解 AI Agent 是否正在工作、被阻塞等待审批，还是已经完成。IDE 内置 Agent 窗口又通常依赖 IDE 进程，关闭窗口或断开连接后难以保持远程任务。

herdr 将 Agent 运行在后台服务中：关闭客户端或 SSH 断连时，终端仍可继续运行；重启后可以恢复保存的布局，并对部分 Agent 恢复会话状态。它不替换 Claude Code、Codex 等 Agent，而是管理它们所在的终端。

## 核心能力

| 能力 | 说明 |
|------|------|
| **会话持久化** | 客户端关闭、SSH 断连后保持后台终端；重新连接即可继续查看 |
| **Agent 状态识别** | 为窗格标记 `working`、`blocked`、`idle` 等状态，减少逐个窗口排查 |
| **多机器工作区** | 将本地工作区与保存的 SSH 机器放在同一个客户端中，分别连接和管理 |
| **tmux 式交互** | 支持前缀键、分屏、标签页，也支持鼠标点击、拖拽和调整布局 |
| **Agent 原生编排** | Agent 可通过 CLI / Socket API 创建窗格、互相提示、等待其他 Agent 完成或解除阻塞 |
| **插件机制** | 可扩展窗格与工作流，官方提供插件市场 |

与 tmux 的关系：tmux 主要管理终端会话，herdr 主要管理终端中运行的 AI Agent；二者也可以嵌套使用，但多层嵌套可能影响交互体验。

## 常用操作

```bash
# 安装（macOS / Linux）
curl -fsSL https://herdr.dev/install.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c irm https://herdr.dev/install.ps1 ^| iex

# 启动并重新连接工作区
herdr

# tmux 风格：断开客户端但让 Agent 继续运行
ctrl+b q
```

也可使用 Homebrew、mise 或 GitHub Releases 安装。仓库开发构建方式：

```bash
git clone https://github.com/herdrdev/herdr
cd herdr
cargo build --release
```

## Agent 协作与 Skills

文章提到可以安装官方 Agent skill：

```bash
npx skills add herdrdev/herdr --skill herdr -g
```

Socket API 可用于创建工作区、拆分窗格、读取 Agent 输出、订阅状态变化和等待任务完成。适合把主 Agent 写代码、子 Agent 测试/审查/文档的并行工作流落到统一终端工作区中。

## 适用场景

- 同时运行 3 个以上 coding agent，需要集中查看工作/阻塞/完成状态
- 在远程服务器上长期运行 Agent，并希望断开 SSH 后任务不丢
- 希望让 Agent 自己创建窗格、分派任务并等待其他 Agent
- 想保留终端工具的键盘工作流，同时获得鼠标操作和 Agent 状态可视化

## 风险与限制

- Windows 支持仍是 beta/预览状态，具体终端环境需要实际验证。
- Agent 状态识别精度取决于集成程度；小众或新增 Agent 可能只能进行基础进程/输出识别。
- 重启后恢复的是布局和受支持的会话状态，原始进程本身不会跨重启存活。
- 仓库当前 README 与文章中的许可证信息不一致：文章称 AGPL-3.0-or-later 并提到商业许可，但 GitHub 仓库当前 LICENSE/README 显示 Apache-2.0；使用或分发前应以仓库当前 LICENSE 为准。
- 文章中的源码示例存在排版/拼接问题（如仓库地址和 cargo 命令连在一起），应优先复制官方仓库和官网命令。

## 链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/herdrdev/herdr |
| **GitHub Releases** | https://github.com/herdrdev/herdr/releases |
| **官网** | https://herdr.dev/ |
| **快速开始** | https://herdr.dev/docs/quick-start/ |
| **文档** | https://herdr.dev/docs/ |
| **支持的 Agent** | https://herdr.dev/docs/agents/ |
| **会话状态** | https://herdr.dev/docs/session-state/ |
| **远程机器** | https://herdr.dev/docs/connecting-machines/ |
| **Socket API** | https://herdr.dev/docs/socket-api/ |
| **插件市场** | https://herdr.dev/plugins/ |
| **来源文章** | https://www.toutiao.com/article/7687939579559445034/ |

## My takeaways

1. **差异化**：herdr 不是简单的 tmux GUI，而是把 Agent 状态、会话恢复和 Agent 间调度纳入终端运行时。
2. **架构启发**：后台 server 保存终端工作区，客户端负责连接与展示，适合处理 SSH 断连和多机器场景。
3. **工作流价值**：CLI + Socket API 让编排从人工切窗升级为 Agent 自主创建窗格、派发任务和等待结果。
4. **选型对照**：Runner 更偏原生桌面 UI、crew/mission 和 MCP 自驱；herdr 更偏终端运行时、持久化工作区与 Agent-aware multiplexer。
5. **许可证核验**：文章发布时的描述可能滞后，许可证、Windows 支持和恢复语义应以仓库当前文档为准。

## Related

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Runner - 本地 AI Agent 编排器|Runner - 本地 AI Agent 编排器]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]
- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]