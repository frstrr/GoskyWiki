---
id: source-20261229-renderdocbread
title: renderdocBread - BreadUltra 内嵌 AI 的 RenderDoc 图形调试器
type: source
status: active
created: 2026-12-29
updated: 2026-12-29
tags:
  - 来源/代码仓库
  - 主题/游戏开发
  - 主题/AI
  - 主题/图形调试
  - 主题/RenderDoc
  - 主题/着色器
  - 主题/Unity
  - 主题/开源资源
aliases:
  - renderdocBread
  - RenderDocBread
  - BreadUltra
  - Straw1997/renderdocBread
  - Bread AI
author: Straw1997
source_type: repo
source_url: https://github.com/Straw1997/renderdocBread
source_author: Straw1997
source_date: 2026-12-18
summary: Straw1997 维护的 RenderDoc 增强分支（仓库 renderdocBread，当前产品名 BreadUltra）。在捕获帧内用 Bread AI 分析渲染流程、调试 Shader 与 CBuffer，并把选定效果移植到 Unity。Windows x64 便携版从 Releases 下载，首方代码 MIT。
related:
  - "[[40 知识导航/游戏开发]]"
  - "[[50 来源资料/代码仓库/游戏开发/shader-skills - 面向 AI Agent 的程序化 GLSL 着色器 Skill]]"
  - "[[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件]]"
---

# renderdocBread - BreadUltra 内嵌 AI 的 RenderDoc 图形调试器

## Source summary

**renderdocBread**（仓库 [Straw1997/renderdocBread](https://github.com/Straw1997/renderdocBread)）是基于 [RenderDoc](https://github.com/baldurk/renderdoc) 的图形调试增强版。当前 README 把产品称作 **BreadUltra**，发布包与启动器仍常见 **RenderDocBread** / `RenderDocBread.exe`。GitHub 描述为 “RenderDoc soco's edit version base 1.36”；它是 [crossous/renderdoc](https://github.com/crossous/renderdoc) 的 fork，源头是官方 RenderDoc。

核心一句话：**在捕获帧里直接问 AI，分析渲染流程、调试 Shader / CBuffer，并把选定效果还原到 Unity。**

- GitHub 数据（2026-12-29 API）：约 **452 Stars / 109 Forks**
- 许可证：**MIT**（`LICENSE.md`；随附依赖按各自许可证分发）
- 主语言：**C++**；默认分支：`v1.x`
- 仓库创建：2026-02-02；最近一次推送：2026-12-18
- 最新发布：**RenderDocBread v1.46.150**（2026-12-18）
- 主页字段仍指向 https://renderdoc.org（上游 RenderDoc 官网，不是本分支独立站点）
- 维护者：[Straw1997](https://github.com/Straw1997)

## 解决什么问题

| 痛点 | BreadUltra / RenderDocBread 的做法 |
|------|------|
| 捕获帧后只能人工翻事件、对着编译后 Shader 猜逻辑 | 在应用内用 Bread AI 提问，整理 Shader、梳理 Pass / 资源关系 |
| 中间计算结果难直接对应到画面 | Shader 可视化调试、CBuffer 参数改完即时看画面 |
| 看不懂某个局部效果是怎么做出来的 | 在渲染目标上圈选提问，回复可带流程图、关键代码和滑动对比 |
| 想把捕获里的效果迁回引擎 | 从捕获导出模型、纹理、Shader 与参数，在 Unity 中还原并对照 |
| 日常 RenderDoc 操作偏繁琐 | 事件过滤、书签与 Shader 跳转、RT 历史、像素检查、中英界面与黑色主题 |

## 核心功能

| 功能 | 可以做什么 |
| --- | --- |
| **Bread AI** | 在 RenderDoc 内对话，使用 Skills、MCP 和内置工具分析捕获；支持模型 API 与 Agent 订阅连接。 |
| **项目与资源关联** | 保存项目中的 Shader、参数别名与分析成果；关联解包资源，辅助查找模型、纹理和材质信息。 |
| **着色器工作区** | 将 Shader 整理为可读函数、计算目录和流程图，编辑、编译、替换并观察渲染结果。 |
| **Shader 与 CBuffer 调试** | 可视化查看中间计算结果，动态调整参数，定位画面差异。 |
| **帧渲染流程图** | 由 AI 梳理 Pass、事件和资源关系，查看通道详情、跳转事件并导出流程图图片。 |
| **那里不懂圈那里** | 在渲染目标上标记后向 Bread AI 提问，用流程图、滑动对比和可跳转的关键代码查看效果如何形成。 |
| **网格查看器** | 3D 与 UV 同步选择点、边和面，查看顶点着色器输入与输出，以及捕获纹理的通道。 |
| **Unity 效果还原** | 导出并移植模型、纹理、Shader 和参数，搭建材质、预制体与场景；准备 Unity MCP 连接，断线后可恢复。 |
| **日常调试改进** | 事件过滤、书签与 Shader 跳转、RT 历史、像素检查，以及中英界面和黑色主题。 |
| **智能体监视器** | 查看 AI 任务、工具调用和执行状态。 |
| **AI 注入** | README 描述为：说明目标程序后，由 AI 协助启动并建立采集连接。仅应用于自有或已获授权的程序。 |
| **AI 破甲** | README 描述为：按对话单独开关的会话策略选项，默认关闭。使用时需自行判断合规边界。 |

## 下载与上手

普通使用不必从源码构建：

1. 打开 [最新 Releases](https://github.com/Straw1997/renderdocBread/releases/latest)
2. 下载 **Windows x64** 完整便携包和对应的 **SHA-256** 校验文件
3. 解压后运行 `RenderDocBread.exe`

整理当日最新包为 `RenderDocBread-1.46.150-win-x64.zip`（约 857 MB）。较新版本支持应用内检查更新；更新下载会读取 Windows 系统代理。旧版若无法连接 GitHub，需先手动下载便携包。

完整介绍与使用教程见 README 给出的知乎文：[BreadUltra 史诗升级](https://zhuanlan.zhihu.com/p/2098534987763131428)。

## 从源码构建

普通 `git clone` 会带上封存依赖分卷，构建入口会离线还原和校验，无需另下依赖或使用 Git LFS。开发机需要：

- Visual Studio C++
- Windows SDK
- 64 位 Python 3.12
- .NET SDK

构建入口：`PACKAGE_BREADULTRA.cmd`。细节见仓库 [构建说明](https://github.com/Straw1997/renderdocBread/blob/v1.x/replaylab/packaging/README.md)。发布配置为 `replaylab/packaging/BreadUltra.package.json`。

## 适用边界

### 更适合

- 调试自有或已获授权项目的 D3D / Vulkan / OpenGL 等帧捕获
- 需要把捕获结果和 Shader、CBuffer、渲染流程对上，而不仅是看最终画面
- Unity 项目里要把某段捕获效果迁回引擎对照调整
- 希望在调试器内直接用 AI 辅助阅读 Shader 与梳理 Pass

### 使用时要注意

- 官方 RenderDoc 的定位是调试自己的程序；本分支的采集能力同样应限制在自有或已获授权目标
- Unity 还原对复杂光照、后处理和历史帧效果仍需结合捕获内容分析、移植与校准，不能当成一键完美复刻
- Bread AI 依赖所配置的模型 API 或 Agent 订阅，额度和可用性取决于对应服务
- 产品名正在从 RenderDocBread 过渡到 BreadUltra，检索时两个名字都要试
- Stars、版本号和 README 会变化；以上数据是 2026-12-29 的快照
- 知乎教程页本次未能完整打开，细节以仓库 README 与 Releases 为准

## 链接

| 资源 | 链接 |
|------|------|
| **GitHub 仓库** | https://github.com/Straw1997/renderdocBread |
| **最新发布** | https://github.com/Straw1997/renderdocBread/releases/latest |
| **全部 Releases** | https://github.com/Straw1997/renderdocBread/releases |
| **知乎介绍与教程** | https://zhuanlan.zhihu.com/p/2098534987763131428 |
| **构建说明** | https://github.com/Straw1997/renderdocBread/blob/v1.x/replaylab/packaging/README.md |
| **许可证** | https://github.com/Straw1997/renderdocBread/blob/v1.x/LICENSE.md |
| **Issues** | https://github.com/Straw1997/renderdocBread/issues |
| **Discussions** | https://github.com/Straw1997/renderdocBread/discussions |
| **上游 RenderDoc** | https://github.com/baldurk/renderdoc |
| **上游官网** | https://renderdoc.org |
| **直接父仓库** | https://github.com/crossous/renderdoc |

## My takeaways

1. **定位**：这是带 Bread AI 的 RenderDoc 增强桌面调试器，主场景是看懂一帧怎么画出来，并把选定效果迁回 Unity。
2. **检索名**：仓库名 `renderdocBread`，产品名同时出现 `RenderDocBread` 和 `BreadUltra`，启动器仍是 `RenderDocBread.exe`。
3. **上手路径**：优先下 Windows x64 便携包；只有改源码或自行打包时才走 `PACKAGE_BREADULTRA.cmd`。
4. **和 wiki 内其他条目**：[[50 来源资料/代码仓库/游戏开发/shader-skills - 面向 AI Agent 的程序化 GLSL 着色器 Skill|shader-skills]] 偏程序化 GLSL 生成；本条目偏已有渲染结果的捕获与调试。Unity 侧可与 [[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件|unity-agent-plugin]] 对照：一个管编辑器 Agent 控制，一个管捕获后的效果还原。
5. **检索关键词**：renderdocBread、RenderDocBread、BreadUltra、Bread AI、RenderDoc、图形调试、帧捕获、Shader 调试、CBuffer、Unity 效果还原。

## Related

- [[40 知识导航/游戏开发]]
- [[50 来源资料/代码仓库/游戏开发/shader-skills - 面向 AI Agent 的程序化 GLSL 着色器 Skill]]
- [[50 来源资料/代码仓库/游戏开发/unity-agent-plugin - Unity官方Agent技能插件]]
