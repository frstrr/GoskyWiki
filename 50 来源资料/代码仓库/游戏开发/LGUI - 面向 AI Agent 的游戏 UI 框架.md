---
id: source-20261202-lgui
title: LGUI - 面向 AI Agent 的游戏 UI 框架
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/游戏开发
  - 主题/UI
  - 主题/AI
  - 主题/Agent
  - 主题/Unity
author: LumioGames
source_type: repo
source_url: https://github.com/LumioGames/LGUI
source_author: LumioGames
source_date: 2026-10-30
summary: LumioGames 开源的 AI Agent 游戏 UI 框架：在浏览器和 Node 中完成 FairyGUI 界面、TypeScript 逻辑、测试与截图验收，再将同一份资源导出到 Unity，开发过程不依赖游戏引擎。
---

# LGUI - 面向 AI Agent 的游戏 UI 框架

## Source summary

**LGUI** 是 LumioGames 开源的游戏 UI 框架，目标是让 Claude Code、Codex 等 AI Agent 在不启动游戏引擎的情况下完成界面研发。界面使用 FairyGUI 格式保存在 `ui/`，业务逻辑使用 TypeScript 按 MVC 编写；预览在浏览器中运行，测试在 Node/headless 后端执行，最后通过 `lgui unity export` 导出到 Unity。

核心思路是把「开发态」与「引擎执行态」分开：游戏代码只调用 LGUI 接口，由不同后端适配具体引擎。这样 Agent 可以在浏览器中完成切图、写 UI、跑测试和截图验证，开发者再确认结果并导出到目标引擎。

- 版本：README 当前标注 `0.6.0`
- 运行环境：Node.js 24+、Chrome 或 Edge
- UI 格式：FairyGUI
- 主要语言：TypeScript
- Unity 后端：Unity 6（6000.6.x）+ PuerTS Core/V8 3.0.3
- 许可证：PolyForm Shield 1.0.0 + LumioGames 附加许可；集成前必须阅读仓库 LICENSE

## 核心能力

| 能力 | 说明 |
|------|------|
| **单一界面源** | `ui/` 中的 FairyGUI 资源同时用于网页预览和 Unity 导出，避免维护两份界面 |
| **引擎无关开发** | 浏览器负责日常开发与预览，Node/headless 负责测试，Unity 作为上线执行后端 |
| **Agent 友好验收** | `lgui check` 做类型、UI、MVC、多语言规范检查；`lgui test` 跑流程测试；`lgui verify` 做多设备、多方向截图验证 |
| **响应式布局** | 横版与 `@portrait` 竖版布局自动切换，支持刘海屏和安全区，View 实例保持不变 |
| **可视化编辑** | `lgui editor` 打开 Web 编辑器；Agent 可以通过属性命令修改控件，实时看到结果 |
| **AI 美术辅助** | `lgui art split` / `lgui art cut` 将整张网格图拆成资源，支持透明区域识别、统一缩放、去白边和九宫格重拼 |
| **完整 UI 控件** | 按钮、文字、图片、列表、树、标签、输入框、滑动条、下拉框、序列帧动画、美术字等 |
| **游戏交互与界面管理** | MVC、hud/page/popup/modal/toast 分层、拖放、请求状态、声音、定时器、红点、存储和日志 |
| **多语言** | 文本提取、复数和格式化、运行时切换、带字图片按语言替换、伪翻译检查 |

## 典型工作流

1. 安装 Claude Code 或 Codex 插件，或直接克隆仓库使用 `plugin/`。
2. 执行 `lgui doctor` 检查 Node、浏览器等环境。
3. 执行 `lgui init` 初始化工程。
4. 用 `lgui dev` 启动浏览器预览，按 UI/MVC 规范开发。
5. 依次运行 `lgui check`、`lgui test`、`lgui verify`。
6. 使用 `lgui unity export` 导出界面包、图集、翻译、脚本和启动场景。
7. Unity 侧运行并验证 Windows IL2CPP Player；游戏业务代码无需修改。

常用命令：

```bash
lgui doctor
lgui init
lgui dev
lgui check
lgui test
lgui verify
lgui build
lgui unity export
lgui upgrade
```

## 后端与适用范围

| 后端 | 用途 | 状态 |
|------|------|------|
| Web/H5 | 日常开发、预览、截图验收 | 可用 |
| Headless | Node 测试和 CI | 可用 |
| Unity | 出包上线 | 已接入，版本范围有限 |
| 其他引擎 | 通过实现 LGUI 后端适配层接入 | 可扩展，仓库说明尚未完成 |

适合希望让 Agent 自主完成 UI 研发、需要横竖屏适配和视觉验收、或想降低 Unity 编辑器依赖的游戏项目。若项目需要直接使用 Unity 编辑器工作流、依赖其他 Unity 版本，或需要 WebSocket 等 Unity 后端能力，应先验证兼容性。

## 已知限制与许可提醒

- Unity 当前主要支持 Unity 6（6000.6.x）和指定版本的 PuerTS，其他版本需要自行适配。
- Unity 后端暂未支持 WebSocket，仓库说明会报 `LGUI-RT-001`。
- PolyForm Shield 允许使用 LGUI 制作商业产品，但限制将 LGUI 或修改版作为 UI 框架、UI 工具、UI 编辑器或游戏开发工具竞品发布；商业集成、品牌使用和引擎/工具集成应以 LICENSE 原文及单独授权为准。
- 仓库内 FairyGUI 编辑器、OpenFairyGUI、TypeScript、esbuild、sharp 等第三方组件遵循各自许可证。

## 相关链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/LumioGames/LGUI |
| **在线试玩** | https://lumiogames.github.io/LGUI/ |
| **README** | https://github.com/LumioGames/LGUI/blob/main/README.md |
| **更新记录** | https://github.com/LumioGames/LGUI/blob/main/CHANGELOG.md |
| **大厅示例** | https://github.com/LumioGames/LGUI/tree/main/examples/lobby |
| **UI 开发规范** | https://github.com/LumioGames/LGUI/blob/main/plugin/references/ui-spec.md |
| **MVC 开发规范** | https://github.com/LumioGames/LGUI/blob/main/plugin/references/mvc-spec.md |
| **Unity 接入说明** | https://github.com/LumioGames/LGUI/blob/main/plugin/references/unity.md |
| **错误码** | https://github.com/LumioGames/LGUI/blob/main/plugin/references/error-codes.md |
| **LumioTemplate** | https://github.com/LumioGames/LumioTemplate |
| **Lumio SDK** | https://github.com/LumioGames/LumioSDK |
| **官网** | https://lumio.games/ |
| **Issues** | https://github.com/LumioGames/LGUI/issues |
| **许可证** | https://github.com/LumioGames/LGUI/blob/main/LICENSE |

## 原始来源

- 头条文章：[LGUI：为 Agent 而生的游戏 UI 开发新范式](https://www.toutiao.com/article/7702741239137616434/)
- Lumio 技术博客：[LGUI：为 Agent 而生的游戏 UI 开发新范式](https://blog.lumio.games/posts/lgui-launch.html)
- 本笔记以 GitHub README 和上述文章为准，记录时间：2026-12-02。

## My takeaways

1. **核心价值不是 UI 控件数量，而是把 UI 研发变成 Agent 可执行、可检查、可截图验收的文本/命令工作流。**
2. **单一界面源 + 后端适配层** 可以减少 Web 预览与 Unity 实际效果之间的偏差，也为后续接入其他引擎保留空间。
3. **与传统 Unity UI 的取舍**：LGUI 更适合 AI Native 和跨后端流程；传统 Unity 编辑器工作流更成熟，且 LGUI 当前 Unity 版本和实时通信能力存在限制。
4. **与 NowUI 的区别**：NowUI 是 Unity 内的即时模式代码绘制库；LGUI 是引擎外优先的 FairyGUI + TypeScript + Agent 工作流，并提供 Unity 导出。
5. **使用前优先核对许可证和版本**，尤其是 PolyForm Shield 对竞品类工具的限制，以及 Unity/PuerTS 的固定版本要求。

## Related

- [[50 来源资料/代码仓库/游戏开发/NowUI - Unity 即时模式 UI 库|NowUI - Unity 即时模式 UI 库]]
- [[50 来源资料/代码仓库/AI/Skills与方法论/unity-agent-plugin - Unity官方Agent技能插件|Unity官方 Agent 技能插件]]