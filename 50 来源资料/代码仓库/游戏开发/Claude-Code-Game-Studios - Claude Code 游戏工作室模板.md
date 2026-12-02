---
id: source-20261202-claude-code-game-studios
title: Claude-Code-Game-Studios - Claude Code 游戏工作室模板
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/游戏开发
  - 主题/AI
  - 主题/Agent
  - 主题/Claude Code
  - 主题/Skills
  - 主题/Godot
  - 主题/Unity
  - 主题/Unreal
  - 主题/开源资源
author: Donchitos
source_type: repo
source_url: https://github.com/Donchitos/Claude-Code-Game-Studios
source_author: Donchitos
source_date: 2026-12-02
summary: MIT 开源的 Claude Code 游戏开发模板。默认走轻量路径：提问、一页简报、可玩浏览器原型，再逐项生长。工作室模式另有 49 个专职智能体、75 套工作流技能，并支持 Web、Godot 4、Unity、Unreal Engine 5。
related:
  - "[[40 知识导航/游戏开发|游戏开发]]"
  - "[[40 知识导航/AI 编程 Agent|AI 编程 Agent]]"
  - "[[50 来源资料/代码仓库/游戏开发/awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集|awesome-gamedev-agent-skills]]"
  - "[[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件|unity-agent-plugin]]"
  - "[[50 来源资料/代码仓库/游戏开发/Genex - AI游戏开发桌面Harness|Genex]]"
  - "[[50 来源资料/代码仓库/游戏开发/GameFactory-3A - 开源 3A 游戏生成 Skill 与资产框架|GameFactory-3A]]"
---

# Claude-Code-Game-Studios - Claude Code 游戏工作室模板

## Source summary

**Claude Code Game Studios**（[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)）是一个 GitHub Template 仓库，把 Claude Code 变成一套游戏开发工作流：先做出能玩的游戏，需要时再切到完整工作室编制。

仓库自述：描述一个游戏，Claude Code 问几轮关键问题，写成一页简报，再做出可双击打开的浏览器游戏；之后可以改、长、收尾。工作室模式则按真实工作室层级配备专职智能体与工作流技能。

- 约 **41706 stars / 5478 forks**（截至 2026-12-02 GitHub API；开放 issue 96）
- 主语言：**Shell**（另有 TypeScript、JavaScript、GDScript、HTML 等）
- 许可证：**MIT**；默认分支 `main`；`is_template: true`
- 作者：[Donchitos](https://github.com/Donchitos)
- 创建于 2026-02-12；最近推送 2026-11-09
- 官方描述：49 个 AI 智能体、75 套工作流技能，以及一套对齐真实工作室层级的协作系统

## 两条路径

| 路径 | 什么时候用 | 产出 |
|------|------------|------|
| **轻量路径（默认）** | 从想法到可玩原型、再逐项加功能 | 一页简报 `design/game-brief.md`，浏览器原型在 `prototypes/`，长大后变成 Web 项目 |
| **工作室模式** | 团队、长线项目，或需要设计文档、史诗、冲刺和阶段门 | 49 个智能体、按系统的设计文档、ADR、史诗与冲刺、`team-*` 多角色流水线 |

`/next-step` 会在游戏长大到大约九个故事或功能时，建议一次是否进入工作室模式。默认严谨度是 `minimal`，因为作者实测：更重的文档流程买到的是可追溯性，不是更好玩的游戏。

## 核心特性

| 特性 | 说明 |
|------|------|
| **可玩优先** | `/prototype` 先问类型关键选择题，写一页简报，再做浏览器首版；无表情包美术、不照搬别的游戏 |
| **交稿前自检** | 无头浏览器脚本按键检查能否打开、有无报错；过小、重叠、出屏和卡死会修一轮；简报逐条标成已做、缺失或损坏 |
| **可改可长可收** | 改动对照「要保留 / 要避免」；接受后可回退。`/cut` 提出删减、打磨清单和发售日期 |
| **严谨度旋钮** | `project.yaml` 的 `modes.rigor`：`minimal` / `standard` / `full`，一次覆盖工作流、文档密度、QA、故事粒度、评审和团队规模 |
| **工作室编制** | 三层：导演、部门主管、专家；垂直委派、同级咨询、分歧上交、跨部门由制作人协调 |
| **人仍做决定** | 默认协议是先问、给 2–4 个选项、你拍板、先出草稿再写入；不是自动驾驶 |
| **多引擎** | 未指定引擎时先做浏览器；`/setup-engine` 可钉死 Web、Godot 4、Unity 或 Unreal Engine 5 |
| **框架自测** | `studio-tests/` 用 `/skill-test`、`/skill-improve` 检查技能和智能体本身，不测你的游戏 |

作者公开的验证边界：三款想法的盲测里，问答生成的简报三次都胜过手写简报，但六款成品都被测试者认为值得继续做，成品本身打平；另有一款从首版长到六个故事。Godot / Unity / Unreal 路线，以及用设计文档加深单个系统，框架自检能过，但还没有同等的外部试玩验证。仓库故意不附带别人的成品游戏。

## 规模（当前 README）

| 类别 | 数量 | 说明 |
|------|------|------|
| Agents | 49 | 设计、程序、美术、音频、叙事、QA、制作等专职子智能体 |
| Skills | 75 | 斜杠命令；另有 3 个旧名指向新技能 |
| Hooks | 15 | 提交、推送、资产、设计文档读写、注册表、会话、子智能体审计 |
| Rules | 14 | 按路径生效的编码规范（玩法、核心、AI、网络、UI、数据、着色器、测试、原型等） |
| Templates | 62 | GDD、UX、ADR、冲刺、HUD、无障碍等文档模板 |

v0.1.0（2026-02-14）时是 48 个智能体、35 套技能。当前主分支已扩到上表。外部转述里常见「74 套技能」，与当前 README 的 75 差一套，以仓库 README 为准。

## 工作室层级

```text
Tier 1 — Directors
  creative-director    technical-director    producer

Tier 2 — Department Leads
  game-designer        lead-programmer       art-director
  audio-director       narrative-director    qa-lead
  release-manager      localization-lead

Tier 3 — Specialists
  gameplay-programmer  engine-programmer     ai-programmer
  network-programmer   tools-programmer      ui-programmer
  systems-designer     level-designer        economy-designer
  technical-artist     sound-designer        writer
  world-builder        ux-designer           prototyper
  performance-analyst  devops-engineer       analytics-engineer
  security-engineer    qa-tester             accessibility-specialist
  live-ops-designer    community-manager
```

三位导演指定 Opus；`lead-programmer` 和十五名专家指定 Sonnet；其余约三十个继承当前会话模型。层级表示职责，不表示计费方案。

### 引擎专家

| 引擎 | 主智能体 | 子方向 |
|------|----------|--------|
| Godot 4 | `godot-specialist` | GDScript、着色器、GDExtension |
| Unity | `unity-specialist` | DOTS/ECS、着色器/VFX、Addressables、UI Toolkit |
| Unreal Engine 5 | `unreal-specialist` | GAS、蓝图、复制、UMG/CommonUI |

Web 项目用通用程序员，不强制套用某一引擎专家组。

## 引擎与目录

| 引擎 | `engine.name` | 代码根 | 说明 |
|------|---------------|--------|------|
| Web | `Web` | `src/` | 新项目默认。`/setup-engine web` 可选空起步、three.js、Phaser 或 PixiJS |
| Godot 4 | `Godot` | `src/` | GDScript、C# 或 GDExtension |
| Unity | `Unity` | `Assets/` | 只编译 `Assets/` 与 `Packages/` |
| Unreal Engine 5 | `Unreal` | `Source/<Module>/` | C++ 与蓝图 |

引擎目录和默认命令集中在 `.claude/engines/engines.tsv`。代码或测试不在默认位置时，在 `project.yaml` 里改 `engine.code_root` / `engine.test_root`。

## 常用入口

| 场景 | 命令 |
|------|------|
| 从一句话做可玩原型 | `/prototype` |
| 按当前状态选工作流 | `/start` |
| 只指出下一步 | `/next-step` |
| 从零发散想法 | `/brainstorm` |
| 钉死引擎和版本 | `/setup-engine godot 4.7`（也可只写引擎名） |
| 分析已有工程 | `/project-stage-detect` |
| 查看或改配置 | `/project-settings` |
| 多角色协同一条功能 | `/team-combat`、`/team-ui`、`/team-qa` 等 |

必须在含 `CLAUDE.md` 和 `project.yaml` 的仓库根目录启动 Claude Code。从 `src/` 等子目录进入会跳过钩子、拒绝规则和「先询问」权限模式。

依赖：Git、Claude Code、Python 3（读 `project.yaml`）、Bash（跑钩子；Windows 用 Git for Windows 自带的 Bash）。`/prototype` 的截图检查需要 Chrome、Edge 或 Chromium。把原型长成 Web 工程、three.js 或 Web 引擎的构建测试时建议有 Node.js；钩子校验建议有 jq。

## 适用边界

### 更适合

- 想用 Claude Code 从一句话做到可玩原型，再按功能往上长的独立开发
- 需要一套可开关的游戏制作流程：简报、GDD、ADR、史诗、冲刺、阶段门
- 要在 Godot 4、Unity、Unreal 5 或 Web（three.js / Phaser / PixiJS）里选引擎的项目
- 想参考「真实工作室编制如何拆成 Agent + Skill + Hook」的模板，并按自己的流程删改

### 需要注意

- 绑定 Claude Code，不是通用的 Cursor / Codex 插件；会话模型决定大部分智能体实际用哪个模型
- 默认不是全自动量产。`guided` / `autonomous` 和 Claude Code 自己的 auto 模式会少问一些问题，见仓库 `setup-requirements.md`
- 引擎路线和「一份设计文档打磨一个系统」还没有和轻量路径同等级的外部试玩证据
- Windows 上没有 Bash 时钩子会跳过，会话开始会说明检查已关闭
- 这是给自己的游戏克隆的模板，升级旧副本要看 `UPGRADING.md`，不要整仓无脑覆盖

## 和已有笔记的关系

- **awesome-gamedev-agent-skills**：多引擎技能合集加路由器，偏「按引擎和任务加载技能」。本仓库是完整工作室模板，自带智能体层级、钩子、规则和文档模板。
- **unity-agent-plugin**：Unity 官方的 Skill + CLI + 编辑器控制。本仓库的 Unity 侧是工作室角色（DOTS、Addressables、UI Toolkit 等），不替代编辑器闭环。
- **Genex**：桌面 Harness，可接 Claude / Codex / 本地模型并做引擎自测。本仓库的运行时就是 Claude Code 本身。
- **GameFactory-3A**：从需求生成资产和引擎代码的管线。本仓库不负责生图、生 3D，负责的是设计、实现、评审和制作流程。

## 链接

| 资源 | 链接 |
|------|------|
| GitHub 仓库 | https://github.com/Donchitos/Claude-Code-Game-Studios |
| 用作模板 | https://github.com/Donchitos/Claude-Code-Game-Studios/generate |
| README | https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/README.md |
| 升级说明 | https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/UPGRADING.md |
| 引擎表 | https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/.claude/engines/engines.tsv |
| 配置效果图 | https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/.claude/docs/effects-map.md |
| 讨论区 | https://github.com/Donchitos/Claude-Code-Game-Studios/discussions |
| Issues | https://github.com/Donchitos/Claude-Code-Game-Studios/issues |
| Releases | https://github.com/Donchitos/Claude-Code-Game-Studios/releases |
| 作者主页 | https://github.com/Donchitos |
| GitHub Sponsors | https://github.com/sponsors/Donchitos |
| Buy Me a Coffee | https://www.buymeacoffee.com/donchitos3 |
| 许可证 | MIT |

## My takeaways

1. **定位**：Claude Code 的游戏工作室模板。默认交付的是能玩的浏览器游戏和一页简报，49 个智能体是长线项目才建议打开的编制，不是每次 `/prototype` 的必经之路。
2. **热度**：2026-12-02 约 4.2 万 Star，MIT，可直接 Use this template。检索时用仓库名，不要只记「74 技能」——当前 README 写的是 75。
3. **和 Unity 工程的关系**：选 Unity 后代码根是 `Assets/`。它管的是 Claude Code 会话里的角色分工和流程，不替换现有游戏框架运行时。
4. **落地顺序**：根目录启动 Claude Code，先 `/prototype` 或 `/start`；已经确定引擎再用 `/setup-engine`。要改技能，用 `/skill-test` 测框架，游戏测试仍放 `tests/`。
5. **检索关键词**：Claude Code、游戏工作室、49 agents、Godot 4、Unity、Unreal、prototype、modes.rigor、Donchitos。

## Related

- [[40 知识导航/游戏开发|游戏开发]]
- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
- [[50 来源资料/代码仓库/游戏开发/awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集|awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集]]
- [[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件|unity-agent-plugin - Unity官方Agent技能插件]]
- [[50 来源资料/代码仓库/游戏开发/Genex - AI游戏开发桌面Harness|Genex - AI游戏开发桌面Harness]]
- [[50 来源资料/代码仓库/游戏开发/GameFactory-3A - 开源 3A 游戏生成 Skill 与资产框架|GameFactory-3A - 开源 3A 游戏生成 Skill 与资产框架]]
