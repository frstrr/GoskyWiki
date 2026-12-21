---
id: source-20261221-orca
title: Orca - 并行编程 Agent 桌面 IDE
type: source
status: active
created: 2026-12-21
updated: 2026-12-21
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/AI编程Agent
  - 主题/多智能体编排
  - 主题/桌面应用
  - 主题/开源资源
aliases:
  - Orca
  - stablyai/orca
  - Orca IDE
  - Agent IDE
  - Orca Bots
author: stablyai
source_type: repo
source_url: https://github.com/stablyai/orca
source_author: Stably AI
source_date: 2026-03-17
summary: Stably AI 开源的 Agent IDE（MIT）：在隔离 git worktree 中并行运行 Claude Code、Codex、Grok 等 CLI Agent，支持 Chat/终端双模、Slack/GitHub/Linear Bot、远程与 SSH、移动端跟进和 Orca CLI。桌面覆盖 macOS、Windows、Linux。
related:
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/Runner - 本地 AI Agent 编排器|Runner - 本地 AI Agent 编排器]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/Antumi - 多 Agent 协作桌面工作台|Antumi - 多 Agent 协作桌面工作台]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi - 开源 Multi-AI Agent Cowork 桌面应用]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/herdr - AI 编程 Agent 终端运行时与多路复用器|herdr - AI 编程 Agent 终端运行时与多路复用器]]"
  - "[[40 知识导航/AI 编程 Agent|AI 编程 Agent]]"
  - "[[40 知识导航/AI 工具使用|AI 工具使用]]"
---

# Orca - 并行编程 Agent 桌面 IDE

## Source summary

**Orca** 是 Stably AI（Lovecast Inc.）开源的 **Agent IDE / ADE**：把 Claude Code、Codex、Grok 等已有 CLI Agent 收进同一个桌面环境。每个任务对应独立 git worktree、Agent 终端和浏览器页，便于并行试方案、认真审 diff，再把需要人拍板的步骤收回来。

口号是 *Bots inside your agent IDE.* / *Bot，就在你的智能体 IDE 里。* 原则是 **Bring your own everything**：用你自己的订阅、机器和工具，Orca 本身不是模型。

- 开源项目，GitHub：[stablyai/orca](https://github.com/stablyai/orca)
- 官网 / 文档：[orca.dev](https://orca.dev) · [docs](https://orca.dev/docs)
- 语言：**TypeScript**（Electron）
- 约 **200,396 stars / 12,989 forks**（2026-12-21 GitHub API）
- 许可证：**MIT**
- 最新稳定版：**v1.4.316**（2026-12-20）；项目几乎每日发版，RC 通道会更早放出新功能
- 桌面平台：**macOS 13.4+ · Windows x64 / ARM64 · Linux x64 / arm64**
- 移动端：**iOS · Android**（Companion，执行仍在电脑或远程主机）
- Topics：`ade`、`agent-ide`、`worktrees`、`orchestration`、`claude-code`、`codex`、`bot`、`mobile-app` 等
- 中文 README：[docs/readme/README.zh-CN.md](https://github.com/stablyai/orca/blob/main/docs/readme/README.zh-CN.md)

官方文档把它定位成给职业开发者用的 IDE：要读 diff、在意提交、保持 worktree 干净。它不是无代码工具。

## 解决什么问题

| 痛点 | Orca 方案 |
|------|-----------|
| 多个 Agent 改同一仓库互相踩文件 | **并行 worktree**：每个任务独立 git worktree、终端和浏览器页 |
| Agent 结果难审、反馈路径长 | 在 diff 行上批注，把失败检查或 PR 评论发回 Agent |
| 会话散落在 Chat UI 和原生 CLI 之间 | Chat 与终端可互切，对话上下文保留 |
| 人离开电脑后任务停住 | 远程 Orca Server、SSH 主机、按 worktree 开云 VM；笔记本休眠后 Agent 可继续 |
| 同事只能在 Slack / GitHub / Linear 里找人 | **Orca Bots**：在原渠道派活，Bot 用你自己的 Claude Code / Codex 干活并回 PR |
| 编排只能靠人手点界面 | **Orca CLI**：Agent 自己也能建 worktree、起 worker、驱动浏览器和桌面应用 |

它明确不是：模型本身、git 替代品、托管 VPS。默认跑在桌面；远程算力用你自己的 SSH、自托管 Orca Server 或云账号。

## 核心能力

| 能力 | 说明 |
|------|------|
| **Orca Bots** | 有名字、用途、Markdown 记忆（`SOUL.md` / `MEMORY.md`）和自动化；可从聊天、Slack、Linear、GitHub 或定时/事件触发接活 |
| **Chat 或终端** | 同一 Agent 可在 Chat UI 与原生 CLI 间切换，不丢上下文 |
| **编排 Agent** | 把大任务交给一个协调 Agent，它拆活、在独立工作区拉起 worker，再汇总结果 |
| **随处运行** | 配对远程服务器、任意 SSH 主机，或给 worktree 单独开云 VM |
| **移动 Companion** | Agent 需要人时推送到手机，可回复聊天并继续跟进各台机器上的工作 |
| **审阅 AI 产出** | 看 diff、在具体改动行留言，把聚焦反馈送回 Agent |
| **Git 集成** | 从 diff 起草提交说明和 PR；把失败检查或评审意见交回 Agent 修 |
| **并行 worktree** | 快速拆出隔离环境，多个 Agent 并排工作 |
| **Design Mode** | 在内置浏览器点选元素，复制 HTML、样式和选择器，贴进 Agent 对话 |
| **GitHub 与 Linear** | 任务集中查看，准备开工时为每项开工作区 |
| **Orca CLI** | 界面能做的，Agent 也能做：建 worktree、起 worker、操作浏览器/桌面、排程自动化 |
| **插件** | 社区主题、编辑器、语言和面板，一键安装 |
| **任意分屏** | Agent、终端、浏览器、diff 可按任务并排放 |

开箱还有：Bot 定时与触发器、把文件/图片拖进提示、一键跳到任意工作区、Markdown/图片/PDF 预览、手机模拟器、语音听写、用量与多账号切换、仓库级自动化、Computer Use。功能迭代很快，完整清单以 [Releases](https://github.com/stablyai/orca/releases) 为准。

## 支持的 Agent

只要能在终端里跑的 CLI Agent，原则上都能进 Orca。官方列出的包括：

Claude Code · Codex · Grok · Cursor · GitHub Copilot · Muse · DeepSeek Harness · ZCode · OpenCode · MiMo Code · Amp · OpenClaude · Antigravity · Pi · oh-my-pi · Hermes Agent · Devin · Goose · Auggie · Autohand Code · Charm · Cline · CodeBuddy · Codebuff · Freebuff · Command Code · Continue · Droid · Kilocode · Kimi · Kiro · Mistral Vibe · Qwen Code · Rovo Dev，以及任意其他 CLI Agent。

Bot 实际执行仍走你本机已登录的 Agent 套餐，用量算在对应订阅上。

## Orca Bots 要点

- Bot 住在某一台电脑的一个文件夹里；那台机器需要醒着、在线。可开 Keep computer awake，但合上 Mac 盖子仍会睡眠。
- 改代码时，Bot 会把活交给 worker：在新的 git worktree 里跑 Claude Code 或 Codex，改动不进你当前检出。
- 需要决策、登录或审批时，事项会出现在 Bot Home 的 **Needs you**。
- 从 Slack / GitHub / Linear 找 Bot 需要登录 Orca；纯聊天、定时和 Google 连接可不登录。
- 默认只有你能叫自己的 Bot。把队友加进 Who can ask 后，请求会用**你的权限、你的电脑**执行，只应加你愿意让他坐到键盘前的人。
- 另有两件默认会自己跑的小事：工作日白天的只读 Look around，以及夜间 Memory upkeep；都会消耗 Agent 套餐，可在 Bot 设置里关掉。

## 安装与获取

桌面端优先从 [orca.dev/download](https://orca.dev/download) 或 [GitHub Releases](https://github.com/stablyai/orca/releases/latest) 下载。

```bash
# macOS Homebrew：必须用完整 cask 名；裸 `orca` 是无关的 Plotly cask
brew install --cask stablyai/orca/orca
brew upgrade --cask stablyai/orca/orca
# RC 与稳定 cask 冲突，需先卸载稳定版
brew install --cask stablyai/orca/orca@rc

# Arch Linux
yay -S stably-orca-bin
```

平台注意：

- **macOS**：要求 13.4+；应用已签名并公证。
- **Windows**：默认终端可在设置里选 PowerShell 或 CMD；ARM 机器用 ARM64 安装包。Windows 代码签名由 SignPath Foundation 提供。
- **Linux**：AppImage 可自更新；`.deb` / `.rpm` 会提示你手动安装。系统 CLI 名是 **`orca-ide`**，因为 GNOME 读屏软件已占用 `/usr/bin/orca`。Orca 自己的终端里仍可用短名 `orca`。
- **移动端**：[iOS App Store](https://apps.apple.com/us/app/orca-ide/id6766130217) · [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app) · [Android APK](https://orca.dev/download/android)

首次启动会申请家目录访问以便加仓库，并可导入已有的 `~/.claude`、`~/.codex` 和 Ghostty 终端设置。

## 适用场景

- 已经在用 Claude Code / Codex / Cursor CLI 等，想在**一个桌面 IDE**里并行多个 Agent，且每个任务独立 worktree
- 需要认真审 AI diff，并把行级意见送回 Agent
- 希望从 Slack / GitHub / Linear 或手机派活，Agent 仍跑在自己的机器和订阅上
- 要把 Agent 放到 SSH 主机、自托管服务器或云 VM，笔记本休眠后任务继续
- 评估 Agent Orchestrator / ADE 赛道，对照 [[50 来源资料/代码仓库/AI/Agent运行时与编排/Runner - 本地 AI Agent 编排器|Runner]]、[[50 来源资料/代码仓库/AI/Agent运行时与编排/Antumi - 多 Agent 协作桌面工作台|Antumi]]、[[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi]]、[[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus]]、[[50 来源资料/代码仓库/AI/Agent运行时与编排/herdr - AI 编程 Agent 终端运行时与多路复用器|herdr]]

**不太适合**：只要单 Agent 聊天窗口；不想读 diff、不想管 git worktree 的无代码场景；电脑无法保持唤醒、又没有可配对远程主机时，Bot 无法稳定接外部请求。

## 链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/stablyai/orca |
| **官网** | https://orca.dev |
| **文档** | https://orca.dev/docs |
| **下载** | https://orca.dev/download |
| **Bots 概览** | https://orca.dev/bots |
| **Bots 快速开始** | https://orca.dev/docs/bots |
| **Bots 安全** | https://orca.dev/docs/bots/security |
| **安装文档** | https://orca.dev/docs/install |
| **并行 worktree** | https://orca.dev/docs/model/worktrees |
| **运行方式（本地/远程）** | https://orca.dev/docs/ways-to-run |
| **CLI 总览** | https://orca.dev/docs/cli/overview |
| **移动端** | https://orca.dev/docs/mobile |
| **插件** | https://orca.dev/plugins |
| **中文 README** | https://github.com/stablyai/orca/blob/main/docs/readme/README.zh-CN.md |
| **Releases / 更新日志** | https://github.com/stablyai/orca/releases |
| **Issues** | https://github.com/stablyai/orca/issues |
| **贡献指南** | https://github.com/stablyai/orca/blob/main/.github/CONTRIBUTING.md |
| **隐私与遥测** | https://orca.dev/docs/telemetry |
| **Discord** | https://discord.gg/fzjDKHxv8Q |
| **X / Twitter** | https://x.com/orca_build |
| **iOS** | https://apps.apple.com/us/app/orca-ide/id6766130217 |
| **Android** | https://play.google.com/store/apps/details?id=dev.orca.app |

## My takeaways

1. **定位是 Agent IDE，不是又一个聊天壳**：worktree、终端、内置浏览器、diff 审阅和 Git 操作是同一套工作台。
2. **差异化在并行隔离 + 人机交接**：多 Agent 并排试方案；Bot 把 Slack/GitHub/Linear 的请求落到你自己的订阅和机器上，需要你时再叫回来。
3. **CLI 让编排可被 Agent 驱动**：`orca worktree create` 一类命令适合协调 Agent 拉 worker，而不是全靠人手点界面。
4. **选型对照**：AionUi 偏零配置内置 Cowork；Luvus / herdr 偏终端多路复用；Antumi 偏额度接力与 IM 答疑；Runner 偏 crew/mission 与 MCP 自驱。Orca 更偏跨平台桌面 ADE + worktree 并行 + Bot 入口。
5. **检索时注意重名**：Homebrew 裸名 `orca` 是 Plotly；Linux 系统命令是 `orca-ide`。搜资源时用 `stablyai/orca` 或 `orca.dev`。

## Related

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Runner - 本地 AI Agent 编排器|Runner - 本地 AI Agent 编排器]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Antumi - 多 Agent 协作桌面工作台|Antumi - 多 Agent 协作桌面工作台]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi - 开源 Multi-AI Agent Cowork 桌面应用]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/herdr - AI 编程 Agent 终端运行时与多路复用器|herdr - AI 编程 Agent 终端运行时与多路复用器]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/_分类说明|Agent运行时与编排]]
- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
- [[40 知识导航/AI 工具使用|AI 工具使用]]
- [[30 知识资源/AI/主流 AI 编程 Agent 框架对比|主流 AI 编程 Agent 框架对比]]