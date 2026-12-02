---
id: source-20261202-omniroute
title: OmniRoute - 本地 AI 网关
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/AI
  - 主题/Agent
  - 主题/AI编程Agent
  - 主题/网关
  - 主题/本地部署
  - 主题/MCP
author: cheaper-inference
source_type: repo
source_url: https://github.com/cheaper-inference/OmniRoute
source_author: cheaper-inference
source_date: 2026-12-02
summary: 本地优先的 AI 网关：用一个 OpenAI 兼容端点统一接入多家模型服务商，提供智能路由、额度感知故障切换、Token 压缩、MCP/A2A、桌面端与 PWA，并兼容 Cursor、Claude Code、Codex、Cline 等工具。
related:
  - "[[50 来源资料/代码仓库/AI/Agent工具与中间件/Agent-Reach - AI Agent 互联网接入能力层|Agent-Reach - AI Agent 互联网接入能力层]]"
  - "[[40 知识导航/AI 编程 Agent|AI 编程 Agent]]"
  - "[[40 知识导航/AI 工具使用|AI 工具使用]]"
---

# OmniRoute - 本地 AI 网关

## Source summary

**OmniRoute**（[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)）是一个 MIT 许可的本地优先 AI 网关，把多个模型服务商统一到本机的一个 OpenAI 兼容端点。客户端只配置一次 Base URL 和网关密钥，模型选择、协议转换、额度管理与故障切换交给网关完成。

- 技术栈：TypeScript；记录时默认分支：`release/v3.8.55`
- 官方站点：[omniroute.online](https://omniroute.online)
- 记录时 GitHub API：约 **91.7K stars**、**14.3K forks**；头条文章发布时宣传为 **88.7K stars**。数据持续变化，以仓库为准。
- 来源文章：[GitHub 88.7K Star！本地 AI 网关，一键聚合 375 家模型服务商](https://www.toutiao.com/article/7709791420449604138/)（今日头条，2026-11-19；AI开源求索）。

## 解决什么问题

Cursor、Claude Code、Codex、Cline 等工具通常分别维护 API Key；不同供应商的协议和模型名不一致；免费额度用尽或接口 429 后需要手动切换；长上下文又会快速消耗 Token。

OmniRoute 让客户端统一请求 `http://localhost:20128/v1`，由网关接入付费、免费或本地模型，适配 OpenAI、Anthropic、Gemini 等协议，按策略、额度、成本、延迟或成功率选模型，并在异常、429、额度耗尽时切换备用通道。

## 核心能力

| 能力 | 说明 |
|------|------|
| **统一 API 入口** | 客户端统一指向本地 `http://localhost:20128/v1` |
| **多供应商与多模型** | 官方 README 记录为 375+ 供应商、1,400+ 模型；具体数量会变化 |
| **智能路由** | 支持优先级、轮询、额度耗尽、最少调用、成本/延迟/成功率优先，以及 `auto` |
| **故障切换** | 处理供应商失败、429、冷却和模型隔离 |
| **Token 压缩** | 集成 RTK、Caveman、LLMLingua-2；官方宣传节省约 15%–95%，实际依输入和模式而定 |
| **MCP / A2A** | 提供 MCP Server，支持 stdio、HTTP、SSE，并支持 A2A 扩展 |
| **多平台部署** | Windows、macOS、Linux 桌面端、PWA、Android Termux、Arch AUR、Nix Flake |
| **本地密钥与 Dashboard** | SQLite + AES-256-GCM 保存密钥；查看日志、Token、成本、健康度和额度 |

```text
Cursor / Claude Code / Codex / Cline
                │ OpenAI 兼容请求
                ▼
      http://localhost:20128/v1
                │ 路由、转换、压缩、熔断
       ┌────────┼────────┐
       ▼        ▼        ▼
    付费      免费    本地/自定义模型
```

## 安装与接入

文章给出的快速方式：

```bash
npm install -g omniroute
docker run -p 20128:20128 diegosouzapw/omniroute
```

启动后访问 `http://localhost:20128`。客户端通常配置：

- Base URL：`http://localhost:20128/v1`
- API Key：OmniRoute 后台生成的密钥
- 模型名：`auto` 或具体模型名

Claude Code 示例：

```bash
export ANTHROPIC_BASE_URL="http://localhost:20128"
export ANTHROPIC_API_KEY="你的网关 API Key"
claude
```

Cursor、Cherry Studio、Cline 等客户端在 OpenAI 兼容模型配置中填写上述 Base URL 与密钥即可。具体命令、镜像标签和桌面端下载地址以官方 README 与 Releases 为准。

## 典型场景

- AI 编程重度用户：多个客户端统一入口，减少重复配置。
- 多模型混合调度：按任务在 Claude、GPT、Gemini、DeepSeek、GLM、Kimi 等模型间切换。
- 预算有限的个人开发者：把免费供应商串成备用链，但接受额度、稳定性和 ToS 变化。
- Agent 工作流：通过 MCP / A2A 查询额度、查看状态或调整路由。
- 隐私敏感场景：密钥和入口优先留在本机；请求仍会发送到实际选中的第三方供应商。

## 与相近方案的定位

| 方案 | 定位差异 |
|------|----------|
| **OmniRoute** | 本地优先多供应商网关，强调路由、免费通道、Token 压缩、故障切换和统一入口 |
| **LiteLLM** | 更偏 Python 生态和企业服务端模型代理，适合自行构建生产服务与观测体系 |
| **OpenRouter** | 云端托管路由，不需本地部署，但密钥和请求依赖第三方平台 |

## 限制与风险

- 免费通道的额度、限流、策略和可用性都可能变化。
- 部分供应商禁止第三方代理转发；文章提醒使用 Kiro 通道前先确认服务条款，存在账号受限风险。
- 激进压缩可能损坏工具调用 Schema、代码细节或自然语言上下文，应先用 Standard 再逐步测试。
- 本地加密不等于端到端隐私：请求内容仍会传给所选供应商。
- 网关增加了排障链路，生产环境需分别监控客户端、OmniRoute、路由策略、供应商 API 和额度。
- 免费通道适合实验和个人开发，不应默认作为关键业务的唯一模型入口。

## 链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/cheaper-inference/OmniRoute |
| **官方站点** | https://omniroute.online |
| **README** | https://github.com/cheaper-inference/OmniRoute/blob/release/v3.8.55/README.md |
| **Issues** | https://github.com/cheaper-inference/OmniRoute/issues |
| **Releases** | https://github.com/cheaper-inference/OmniRoute/releases |
| **Docker Hub** | https://hub.docker.com/r/diegosouzapw/omniroute |
| **来源文章** | https://www.toutiao.com/article/7709791420449604138/ |

## My takeaways

1. 核心价值是统一控制面，减少多个 AI 客户端之间的重复配置。
2. 路由策略比供应商数量更决定体验，额度感知、熔断、隔离和可观测性都很重要。
3. Token 压缩要以正确性为先，应使用自己的代码、工具调用和长对话样本验证。
4. 本地部署改善密钥管理，但没有消除供应商隐私政策、服务条款和稳定性风险。
5. 它适合个人 AI 开发工作台；团队级生产网关应与 LiteLLM、云端路由或直连供应商一并评估。

## Related

- [[50 来源资料/代码仓库/AI/Agent工具与中间件/Agent-Reach - AI Agent 互联网接入能力层|Agent-Reach - AI Agent 互联网接入能力层]]
- [[40 知识导航/AI 编程 Agent|AI 编程 Agent]]
- [[40 知识导航/AI 工具使用|AI 工具使用]]