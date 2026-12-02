---
id: source-20261202-impeccable
title: pbakaus/impeccable - AI 编程 Agent 设计词汇与反 AI 味检测
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/前端设计
  - 主题/Agent Skills
  - 主题/开源资源
  - 主题/设计系统
author: pbakaus
source_type: repo
source_url: https://github.com/pbakaus/impeccable
source_author: Paul Bakaus
source_date: 2025-11-16
summary: 面向 AI 编程 Agent 的前端设计词汇与质检工具：通过 24 个设计操作命令、PRODUCT.md/DESIGN.md 上下文文件，以及不调用大模型的 62 条确定性规则，减少 AI 生成界面的同质化和可用性问题。
related:
  - [[50 来源资料/代码仓库/AI/UI设计与美学/UI设计风格 Skills 资源清单]]
  - [[50 来源资料/代码仓库/AI/UI设计与美学/taste-skill - 反AI土味前端设计 Skill]]
  - [[40 知识导航/AI 编程 Agent]]
discovery_source: https://www.toutiao.com/article/7703802561723253291/
---

# pbakaus/impeccable - AI 编程 Agent 设计词汇与反 AI 味检测

## Source summary

**Impeccable** 是 Paul Bakaus（jQuery UI 作者、曾参与 Google Chrome DevTools 与 AMP）的 AI 编程 Agent 设计 Skill 与 CLI 工具。它把“好看一点”拆成 Agent 能执行的设计词汇、审查流程和确定性检测规则，目标是减少 AI 生成前端常见的模板化审美与实现质量问题。

头条文章称项目在 2025-11-16 创建后快速增长，介绍时约有 9.6 万 stars；文章使用的版本为 v4.8.0。GitHub 与 npm 页面在本次整理时显示仓库约 11.9 万 stars、npm 版本 v4.13.0；stars、版本和支持的工具会持续变化。

> 原文正文没有直接给出 GitHub 超链接；本文根据文章中给出的项目名、作者和官方资料核对出官方仓库为 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)。

## 核心功能

### 1. 设计词汇与命令

安装后，Agent 可以使用 `/impeccable`（Codex 中使用 `$impeccable`）及一组面向具体设计动作的命令：

- 创建与评估：`design`、`shape`、`critique`、`audit`
- 视觉调整：`animate`、`bolder`、`colorize`、`delight`、`layout`、`overdrive`、`quieter`、`typeset`
- 简化与适配：`adapt`、`clarify`、`distill`
- 上线质量：`harden`、`onboard`、`optimize`、`polish`
- 系统化：`document`、`extract`、`generate`、`init`、`live`

例如：

```text
/impeccable critique the pricing cards
/impeccable quieter the landing page
/impeccable polish settings
```

`init` 会读取项目并将受众、目标和约束整理为 `PRODUCT.md`；`document` 用于把现有视觉系统沉淀为 `DESIGN.md`，让后续页面保持一致。

### 2. 62 条确定性检测规则

检测器针对 HTML、CSS、JSX、TSX、Vue 和 Svelte 等前端文件，覆盖：

- AI 常见视觉模式：紫蓝渐变、渐变标题、暗色发光、侧边强调线、卡片套卡片等
- 字体与层级：Inter/Roboto 滥用、层级扁平、长行文本
- 色彩与可访问性：WCAG AA 对比度、彩色背景上的灰字、纯黑/纯白
- 布局与质量：单调间距、全屏居中、拥挤内边距、过小正文、过小触控目标
- 动效问题：弹跳/弹性缓动、对布局属性做过渡

规则不调用 LLM，也不需要 API Key，适合在 Agent 编辑钩子、CI 和 GitHub Actions 中重复执行。检测结果按严重性处理，CLI 退出码 `2` 表示发现问题，`0` 表示没有主要问题，`1` 表示目标无法扫描。

常用命令：

```bash
npx impeccable install
npx impeccable detect src/
npx impeccable detect https://example.com
npx impeccable detect --github src/
npx impeccable detect --sarif src/ > impeccable.sarif
```

### 3. 浏览器现场迭代

`/impeccable live` 可连接开发服务器，在页面上选中元素并比较多个设计变体，再将选定结果写回源码。官方文档还提供生成变体、视觉覆盖审查、设计系统记录等工作流。

## 适用场景

- 用 Cursor、Claude Code、Codex CLI、Gemini CLI、GitHub Copilot 等 Agent 开发或重构前端
- 希望把视觉偏好写成可复用的设计词汇，而不是反复描述“更好看”
- 在提交前对 AI 生成的页面做可访问性、响应式、排版和常见 AI 味模式检查
- 将前端设计规则接入 CI、GitHub Actions 或 SARIF 代码扫描

## 边界与注意事项

- 62 条规则擅长发现可确定化的实现问题，不等于完整的 UX 评审，也不能替代人工判断。
- `critique`、`audit` 等命令仍依赖宿主 Agent 对设计上下文的理解；检测器本身不调用大模型。
- URL 扫描需要本机存在 Chrome、Chromium 或 Edge；仓库扫描更适合先在项目级配置忽略规则。
- 项目许可证为 Apache-2.0。接入商业项目时仍应检查宿主 Agent、依赖和生成内容的各自许可。
- 与同类 [taste-skill](https://github.com/Leonxlnx/taste-skill) 相比，Impeccable 更强调正式的设计动作、项目上下文文件和确定性质量检测；taste-skill 更强调可调视觉旋钮与风格变体。

## 快速开始

```bash
npx impeccable install
/impeccable init
/impeccable document
npx impeccable detect src/
```

也可以使用共享 Skill 安装方式：

```bash
npx skills add pbakaus/impeccable
```

## 链接

- GitHub 仓库：https://github.com/pbakaus/impeccable
- README：https://github.com/pbakaus/impeccable/blob/main/README.md
- npm CLI：https://www.npmjs.com/package/impeccable
- 官方文档：https://impeccable.style/docs
- 反 AI 味规则目录：https://impeccable.style/slop
- Skills 定义：https://github.com/pbakaus/impeccable/blob/main/.github/skills/impeccable/SKILL.md
- 版本发布：https://github.com/pbakaus/impeccable/releases
- Issues：https://github.com/pbakaus/impeccable/issues
- 发现文章（头条）：https://www.toutiao.com/article/7703802561723253291/
- 许可证：https://github.com/pbakaus/impeccable/blob/main/LICENSE

## My takeaways

1. 核心抽象：把模糊的审美反馈拆成命令，把稳定的设计决策沉淀到 `PRODUCT.md` 和 `DESIGN.md`，再把可机械判断的问题交给规则检测器。
2. 工程价值：检测器支持 CLI、实时页面和 CI/SARIF，能把“AI 味”从主观吐槽转为可重复的交付前检查，但不应把规则结果当成完整设计结论。
3. 使用建议：先在一个页面上运行 `init`、`critique` 和 `detect`，确认团队接受规则后，再把 `--github` 或 SARIF 扫描接入 CI。
4. 与 taste-skill 的关系：两者都针对 AI 前端同质化；Impeccable 偏设计动作和确定性质检，taste-skill 偏可调视觉旋钮和风格变体。
5. 检索关键词：Impeccable、pbakaus、AI slop、design vocabulary、anti-pattern detection、PRODUCT.md、DESIGN.md、62 deterministic rules。

## Related

- [[50 来源资料/代码仓库/AI/UI设计与美学/UI设计风格 Skills 资源清单]]
- [[50 来源资料/代码仓库/AI/UI设计与美学/taste-skill - 反AI土味前端设计 Skill]]
- [[40 知识导航/AI 编程 Agent]]