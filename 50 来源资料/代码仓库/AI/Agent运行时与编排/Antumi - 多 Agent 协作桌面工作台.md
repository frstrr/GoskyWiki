---
id: source-20261201-antumi
title: Antumi - 多 Agent 协作桌面工作台
type: source
status: active
created: 2026-12-01
updated: 2026-12-01
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/AI编程Agent
  - 主题/桌面应用
  - 主题/开源资源
aliases:
  - 安图米
  - antumi
  - flyhero/antumi
summary: 多 Agent 桌面工作台（安图米）：统一编排 Claude Code、Codex、Cursor 等 13 种 Agent CLI；任务/Bug 自动接手、IM 群只读答疑、委派/团队/群聊协作、额度用完自动换号或预约续跑；本地优先，支持手机端与 WSL/远程后端。
author: flyhero
source_type: repo
source_url: https://github.com/flyhero/antumi
source_author: flyhero
source_date: 2026-12-01
related:
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi - 开源 Multi-AI Agent Cowork 桌面应用]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]"
  - "[[50 来源资料/代码仓库/AI/Agent运行时与编排/Codex - OpenAI 终端 Coding Agent|Codex - OpenAI 终端 Coding Agent]]"
  - "[[40 知识导航/AI 编程 Agent|AI 编程 Agent]]"
  - "[[40 知识导航/AI 工具使用|AI 工具使用]]"
---

# Antumi - 多 Agent 协作桌面工作台

## Source summary

**Antumi（安图米）** 是面向已有 Agent CLI 的**多 Agent 桌面工作台**：站在 Claude Code、Codex、Cursor 等工具前面，把任务接进来、分给合适 Agent、把需要你点头的事收到一处；额度用完可换号或预约续跑，多个 Agent 可委派、组队或群聊协作。

- 开源项目，GitHub：[flyhero/antumi](https://github.com/flyhero/antumi)
- 语言：**TypeScript**（桌面应用；安装包自带运行时，一般不需自备 Node）
- 约 **308 stars** / **40 forks**（2026-12-01 GitHub API）
- 平台：**macOS · Windows · Linux**；另有 **Android / 鸿蒙** 手机端
- 许可证：**Apache-2.0**
- 最新版本：**v0.22.2**（2026-11-29）
- Topics：`multi-agent`、`agent-orchestration`、`claude-code`、`codex`、`cursor`、`desktop-app`、`electron`、`git-worktree`、`mcp`、`acp` 等
- 口号定位：你的 Agent，替你值班。

## 解决什么问题

| 痛点 | Antumi 方案 |
|------|-------------|
| 终端里多套 CLI 各自为政，任务/Bug 要人肉分发 | 接入来源后自动接手调查，可建任务、可回写原事项 |
| 同事在飞书/钉钉/Slack 问代码，开发者被打断 | 群里 @ 智能体只读答疑，范围限定所选项目 |
| 单会话改大活、并行冲突 | `@` 委派、团队（队长/开发/评审）、群聊先对齐方案；独立 git worktree |
| 订阅额度用完就停工 | 多账号自动换号；可预约额度恢复后再发；用量统计可见 |
| 关窗口怕中断、人离开后无人值守 | Agent 后台进程继续跑；定时/预约/事项自动化（需电脑醒着，可防休眠） |

## 核心能力

| 能力 | 说明 |
|------|------|
| **任务 / Bug 自动接手** | 来源新事项先交选定 Agent 看；结论或建修任务、是否回写均可配置 |
| **IM 群只读答疑** | 飞书 / Lark / 钉钉 / Slack（及企业微信等）@ 机器人读代码回答；有提问记录与信任边界 |
| **委派 / 团队 / 群聊** | `@` 委派一块活；团队拆分并行开发；群聊 2–5 人先讨论再开任务 |
| **额度接力** | 多账号换号、预约恢复后继续、用量分析；也可移交给另一 Agent |
| **多 Agent 统一界面** | 装了哪个 CLI 用哪个，相互移交与委派；权限模式/计划审批按 Agent 能力矩阵 |
| **手机协同** | Android / 鸿蒙上看会话、确认、发消息与任务；Agent 仍在电脑跑；可 Wi‑Fi / Tailscale / 自建中转 |
| **工作台面板** | 文件、终端、内置浏览器；可拖成独立窗口；小助手与翻译用轻量模型 |
| **远程后端** | 项目与 Agent 可放在 WSL 或 Linux 服务器，界面留在本机 |
| **本地优先与安全** | 数据在 `~/.antumi/`；后端默认只听 `127.0.0.1`；密钥分文件权限 600；手机链路可端到端加密 |

### 委派、团队、群聊怎么选

| | 委派 | 团队 | 群聊 |
|---|---|---|---|
| **适合** | 独立子任务：审查、补测试、查根因 | 一件要拆开做的事 | 动手前先把方案聊清 |
| **开始** | 输入框 `@` 选就绪 Agent | 把任务交给团队 | 新建群聊选 2–5 成员 |
| **改代码** | 只读，或独立 worktree 可并行 | 开发改、队长拆、评审把关 | 不改，只讨论 |
| **结果** | 自动回主会话 | 同 worktree，等人验收 | 主持人总结，可从结论建任务 |

## 支持的 Agent（13 种）

Claude Code · Codex · Cursor · OpenCode · Pi · DeepSeek Harness · Antigravity · ZCode · Kimi Code · Gemini CLI · CodeBuddy · CodeArts · TRAE CLI

能力因 Agent 而异（计划审批、只读委派、定时/预约、多账号换号等不完全相同）。也可在设置里接入火山方舟、智谱、Kimi 等编程套餐或自定义接口，并可导入已有 CC Switch 配置；**Cursor 不走服务商接入**。通过代理使用订阅账号可能违反服务条款。

## 安装与快速开始

安装包见 [Releases](https://github.com/flyhero/antumi/releases/latest)：`macos-arm64.dmg` / `macos-x64.dmg` / `windows-x64.exe` / `linux-amd64.deb` / AppImage；手机端另有 Android APK 与鸿蒙 HAP。

macOS 首次建议去掉隔离属性：

```bash
xattr -dr com.apple.quarantine /Applications/Antumi.app
```

三分钟上手（需已登录至少一个 Agent CLI）：

1. 侧栏「任务」新建：选项目与 Agent，写清要改什么，开始执行（独立 worktree；先计划后改代码）。
2. 去做别的事；完成或等你确认时有系统通知，「总览」汇总待办。
3. 在检查器看分支 diff、跑检查、必要时让 Agent 开内置浏览器验收，再合并。

从源码开发需 Node ≥ 22.13 与 pnpm 12：`pnpm install` 后用独立 `ANTUMI_HOME` 跑 `pnpm dev`，避免碰真实数据。

## 适用场景

- **已经在用 Claude Code / Codex / Cursor 等 CLI**，想要 GUI 收件箱、并行任务与审批汇聚
- **需要额度可见、换号不断档**的订阅密集开发
- **同事在 IM 问代码**，希望只读机器人挡一挡
- **想手机跟进确认**，但执行仍放在台式机/笔记本

**不太适合**：只想零配置内置 Agent、粘贴 API Key 即用的 Cowork（可看 [[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi]]）；或偏纯终端 Mission Control（可看 [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus]]）。

## 链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/flyhero/antumi |
| **最新发布 / 下载** | https://github.com/flyhero/antumi/releases/latest |
| **中文 README** | https://github.com/flyhero/antumi/blob/main/README.md |
| **英文 README** | https://github.com/flyhero/antumi/blob/main/README.en.md |
| **使用指南** | https://github.com/flyhero/antumi/blob/main/docs/GETTING-STARTED.md |
| **技术架构** | https://github.com/flyhero/antumi/blob/main/docs/ARCHITECTURE.md |
| **聊天平台接入** | https://github.com/flyhero/antumi/blob/main/docs/CHANNELS.md |
| **手机端说明** | https://github.com/flyhero/antumi/blob/main/docs/MOBILE.md |
| **远程服务器** | https://github.com/flyhero/antumi/blob/main/docs/REMOTE.md |
| **用量统计** | https://github.com/flyhero/antumi/blob/main/docs/USAGE-ANALYTICS.md |
| **Issues** | https://github.com/flyhero/antumi/issues |

## My takeaways

1. **编排层，不是又一个 CLI**：复用你已登录的 Agent，价值在收件箱、委派/团队、审批总览与额度接力。
2. **与 AionUi / Luvus 互补**：AionUi 偏零配置内置 Cowork；Luvus 偏终端多路复用 Mission Control；Antumi 偏「已有多 CLI + 额度/IM/手机」的桌面值班台。
3. **worktree 与权限是一等公民**：任务默认独立 worktree；计划审批后再改；群智能体只读所选项目。
4. **无人值守有前提**：关窗口不停 Agent，但睡眠会停定时/预约/自动化；状态栏可保活。
5. **检索关键词**：多 Agent 工作台、额度换号、飞书/钉钉答疑、git worktree 并行、安图米。

## Related

- [[50 来源资料/代码仓库/AI/Agent运行时与编排/AionUi - 开源 Multi-AI Agent Cowork 桌面应用|AionUi - 开源 Multi-AI Agent Cowork 桌面应用]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Luvus - AI Agent 任务控制中心|Luvus - AI Agent 任务控制中心]]
- [[50 来源资料/代码仓库/AI/Agent运行时与编排/Codex - OpenAI 终端 Coding Agent|Codex - OpenAI 终端 Coding Agent]]
- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
- [[40 知识导航/AI 工具使用|AI 工具使用]]
- [[30 知识资源/AI/主流 AI 编程 Agent 框架对比|主流 AI 编程 Agent 框架对比]]
