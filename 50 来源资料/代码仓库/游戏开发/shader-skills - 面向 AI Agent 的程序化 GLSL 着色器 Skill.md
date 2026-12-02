---
id: source-20261202-shader-skills
title: shader-skills - 面向 AI Agent 的程序化 GLSL 着色器 Skill
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/游戏开发
  - 主题/AI
  - 主题/Agent
  - 主题/程序化图形
  - 主题/着色器
  - 主题/GLSL
  - 主题/WebGL
  - 主题/WebGPU
  - 主题/开源资源
author: gokayfem
source_type: repo
source_url: https://github.com/gokayfem/shader-skills
source_author: gokayfem
source_date: 2026-06-20
summary: 面向 AI Coding Agent 的程序化 GLSL 着色器 Skill，覆盖 Shadertoy/WebGL2 的 SDF、光线步进、噪声、地形、水体、体积、PBR 与色调映射，提供 197 个函数、依赖打包器、检查器、27 个交互式研究场景和两个 WebGPU 世界。
related:
  - [[40 知识导航/游戏开发]]
  - [[40 知识导航/AI 编程 Agent]]
  - [[50 来源资料/代码仓库/游戏开发/threejs-game-skills - Three.js浏览器游戏Agent Skills合集]]
  - [[50 来源资料/代码仓库/游戏开发/awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集]]
---

# shader-skills - 面向 AI Agent 的程序化 GLSL 着色器 Skill

## Source summary

**shader-skills**（[gokayfem/shader-skills](https://github.com/gokayfem/shader-skills)）是一套面向 AI Coding Agent 的程序化 GLSL 工作流与函数库，目标是帮助 Agent 编写、调试、优化和艺术指导 Shadertoy / WebGL2 着色器。它把经过测试的 GLSL 建筑块、可检索文档、依赖打包器和检查器组合成一个可安装的 `shader-art-coding` Skill。

核心一句话：**让 Agent 从可验证的 GLSL 函数库和可视化调试流程出发，产出可直接粘贴运行的 Shadertoy / WebGL2 着色器。**

- MIT 许可证；默认分支：`main`
- 作者 / 维护者：[gokayfem](https://github.com/gokayfem)
- GitHub 数据（2026-12-02）：约 **686 stars / 51 forks**
- 3.0.0 版本发布于 2026-11-19；仓库 API 标注主要语言为 Rust，但 Skill 的脚本工具使用 Python 标准库
- 支持 Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI 等 Agent
- 生成目标：Shadertoy 与 WebGL2 / GLSL ES 3.00；不覆盖 HLSL、Unity ShaderLab 或非图形 GPU Compute

## 核心功能

### Agent Skill 与工作流

- `shader-art-coding` 是主要 Skill：根据主题选择渲染模型和示例，调用库函数，先得到基础画面，再依次完善构图、材质、灯光、氛围、颜色与性能。
- 要求把着色器工作当作“可视化工程”：为复杂场景保留 `DEBUG_MODE`，通过距离场、法线、材质 ID、步数、遮罩和灯光项定位问题。
- 优先从配套的 [GLSL Studies](https://github.com/gokayfem/glsl-studies) 查找可复用的完整研究场景，再使用本仓库模板和函数库。
- 输出约定是带 `mainImage(out vec4 fragColor, in vec2 fragCoord)` 的可粘贴 Shadertoy 代码，并附带可调参数和检查结果。

### GLSL 函数库

当前包含 **197 个不同函数名、222 个签名，分布在 21 个模块**，重点包括：

- `common` / `camera`：旋转、重映射、曲线、Look-at、正交相机、薄透镜景深。
- `hash` / `noise`：跨 GPU 稳定的 PCG 哈希、值噪声、梯度噪声、Simplex、fBm、域扭曲、Curl、Voronoi、R2 抖动。
- `sdf2d` / `sdf3d`：2D / 3D 距离场原语、心形、星形、多边形、陀螺体、圆锥、棱柱、Bezier 管道等。
- `operators` / `domain`：平滑并/交/差、倒角、挤出、旋转、重复、极坐标分区、折叠、扭曲和弯曲。
- `raymarch` / `intersect`：球面追踪、四面体法线、软阴影、AO、厚度，以及球/盒/平面解析求交。
- `shading` / `water`：GGX PBR、Smith、Schlick、半透明、次表面/边缘光、波浪曲率、Fresnel、Beer-Lambert 吸收。
- `color` / `tonemap`：sRGB、Oklab / OkLCh、黑体色、AgX、ACES、Khronos PBR Neutral、Reinhard。
- `volume` / `atmosphere`：Henyey-Greenstein、Rayleigh、体积步进、Beer-Powder、高度雾、物理天空和太阳盘。
- `pattern` / `architecture` / `post` / `debug`：无混叠图案、程序化建筑、抗锯齿、颗粒、暗角、距离/法线/ID/热力调试视图。

### 示例、画廊与完整世界

- **27 个交互式研究场景**：包括 SDF 静物、地形、云、海洋、材质、结构色、反应扩散、黑洞引力透镜、流线雕刻、植被和水下生态等。
- 提供离线 shader viewer，可暂停、逐帧、调整材质与模拟参数、切换固定分辨率或自适应 30 / 60 FPS 目标，并导出 PNG。
- `worlds/` 包含两个完整 WebGPU 世界：可游泳的水下潜游场景，以及带场景烘焙、流式几何、天气、玩法和浏览器编辑器的 Rust / WebGPU 景观渲染器。
- 研究指南和性能指南记录了原始论文、近似方法、诊断实验、分辨率取舍、剔除、半分辨率光 shaft、缓存和流式预算。

## 安装与快速开始

### 通过 skills CLI 安装

```bash
npx skills add gokayfem/shader-skills
```

安装器中选择 `shader-art-coding` 和目标 Coding Agent。Node.js 要求为 22.20 或更高版本；可加 `-g` 做全局安装。

其他入口：

```bash
# Claude Code 插件
claude plugin marketplace add gokayfem/shader-skills
claude plugin install shader-skills@shader-skills

# 手动安装
git clone https://github.com/gokayfem/shader-skills.git
```

手动安装时，把 `skills/shader-art-coding` 复制到对应 Agent 的 Skill 目录；Cursor 还可使用 `adapters/cursor/` 中的规则。仓库也提供 Copilot、Gemini CLI、Hermes 和通用聊天工具的适配器。

### 使用命令行工具

命令需从 `skills/shader-art-coding/` 目录执行，依赖 Python 3 标准库：

```bash
# 按名称、摘要和 @use 标签检索函数
python3 scripts/glsl_tools.py search petal leaf

# 查找直接调用示例和调试模式
python3 scripts/glsl_tools.py examples fresnelDielectric

# 递归解析依赖，生成单文件着色器
python3 scripts/glsl_tools.py bundle templates/raymarch-sdf.glsl -o /tmp/shader.glsl

# 检查并在可用时用 glslangValidator 编译
python3 scripts/glsl_tools.py check /tmp/shader.glsl
```

## 使用边界与硬规则

- 生成代码应遵守 Shadertoy / WebGL2 接口：不写 `#version`、自定义 uniform、`gl_FragColor`、`texture2D` 或 `iGlobalTime`。
- 不使用结构体三元表达式；不要使用跨 GPU 表现不稳定的 `fract(sin(...) * 43758.5453)` 哈希，改用 PCG 哈希。
- 使用 `vec2(distance, materialId)` 作为 `map(vec3 p)` 场景契约；注意 `@exact`、`@bound`、`@approx` 距离标注及变形后的 Lipschitz 修正。
- 对 `atan(0, 0)`、负数 `pow` / `sqrt`、零向量 `normalize` 等 NaN 来源做保护。
- `dFdx` / `fwidth` 不应放入非一致分支或循环；颜色按线性空间计算，逐 AA 样本曝光和色调映射，最后只编码一次 sRGB。
- 复杂场景应区分已实现的视觉近似与引擎侧升级：例如高度场不是洞穴生成器，程序化泡沫/焦散遮罩不等于流体或光照模拟。

## 验证与质量保证

- `glsl_tools.py check`：代码检查、文档与标签漂移、模块顺序、WebGL1 遗留、正弦哈希、引用片段一致性。
- `glslangValidator`：编译 GLSL ES 3.00，本机安装后启用。
- WebGL2 harness：在 ANGLE 下编译库、引用和模板单元，约束 WebGL 可用语法。
- GPU 属性测试：Lipschitz、精确性、内外符号、曲线距离、导数、散度、色彩往返、立面过滤、水体 Fresnel 等。
- 渲染与画廊：检测 NaN / 黑帧，生成 beauty 与诊断图。
- Bundler 回归测试：检查条件质量宏不能隐藏依赖，校验变体和缺少宏的错误。

3.0.0 发布记录称：库包含 197 个函数名，WebGL2 harness 编译 216 个单元，运行 101 组属性测试，并渲染 56 个案例。完整仓库测试还包括 `tests/build_harness.py`、`tests/run_webgl.py` 和浏览器服务脚本；部分测试需要 Playwright、glslangValidator 或 WebGL 环境。

## 适用场景

- 让 Agent 生成或修复 Shadertoy、WebGL2、GLSL ES 3.00 片元着色器。
- SDF 光线步进、程序化建筑/地形/海洋/云、体积效果、PBR 材质、程序化纹理和生成式视觉。
- 从示例研究场景中提取一段效果，先用诊断模式验证，再合并为单文件可交付着色器。
- 把着色器原型接入浏览器游戏、WebGPU 世界或自定义 WebGL2 渲染器；复杂项目可参考其性能预算和流式渲染文档。

## 注意事项

- 这是给 Coding Agent 使用的 Skill、GLSL 库和研究/验证工具，不是可直接嵌入游戏的通用渲染引擎。
- Shadertoy / WebGL2 是明确目标；Unity ShaderLab、HLSL 和非图形 Compute 不在范围内。
- `shader-art-coding` 负责生成与检查，最终视觉质量仍需在目标浏览器、分辨率和硬件上人工验收。
- 运行完整画廊、WebGL harness 或 WebGPU worlds 需要额外的浏览器、Rust/WebGPU、Playwright 等环境，不能只凭 Python 检查替代运行时验证。
- 仓库 README 与 GitHub API 的统计值会随时间变化；以上 stars / forks 是本次整理时的快照，不应视为固定指标。

## 链接

- **GitHub 仓库**：https://github.com/gokayfem/shader-skills
- **Skill 首页**：https://skills.sh/gokayfem/shader-skills/shader-art-coding
- **Skill 文件**：https://github.com/gokayfem/shader-skills/blob/main/skills/shader-art-coding/SKILL.md
- **GLSL 函数目录**：https://github.com/gokayfem/shader-skills/blob/main/skills/shader-art-coding/references/library-index.md
- **GLSL Studies**：https://github.com/gokayfem/glsl-studies
- **离线 shader viewer**：https://github.com/gokayfem/shader-skills/blob/main/gallery/studies.html
- **WebGPU worlds 指南**：https://github.com/gokayfem/shader-skills/blob/main/worlds/README.md
- **性能指南**：https://github.com/gokayfem/shader-skills/blob/main/skills/shader-art-coding/references/frame-budgets.md
- **3.0.0 发布页**：https://github.com/gokayfem/shader-skills/releases/tag/v3.0.0
- **Issues**：https://github.com/gokayfem/shader-skills/issues
- **Pull Requests**：https://github.com/gokayfem/shader-skills/pulls
- **许可证**：https://github.com/gokayfem/shader-skills/blob/main/LICENSE

## My takeaways

1. **定位**：shader-skills 是“可验证的程序化 GLSL Skill + 库 + 研究画廊”，价值不止在提示词，还在于函数依赖打包、编译检查和 GPU / WebGL2 验证闭环。
2. **适合的切入点**：如果需求是 Shadertoy、SDF、程序化场景或 WebGL2 片元效果，可以先安装 `shader-art-coding`，再从 GLSL Studies 或 `references/example-selection.md` 选最近的场景。
3. **与 Three.js 游戏 Skills 的关系**：`threejs-game-skills` 偏浏览器游戏的玩法、UI、资产、调试与 QA；shader-skills 偏程序化视觉和 GLSL 渲染底层，两者可组合但不能互相替代。
4. **与多引擎游戏 Skills 合集的关系**：`awesome-gamedev-agent-skills` 提供跨引擎任务路由；shader-skills 可作为其中着色器 / 程序化图形方向的专用能力补充。
5. **检索关键词**：shader-skills、shader-art-coding、GLSL、Shadertoy、WebGL2、SDF、raymarching、procedural art、noise、terrain、water optics、WebGPU。

## Related

- [[40 知识导航/游戏开发]]
- [[40 知识导航/AI 编程 Agent]]
- [[50 来源资料/代码仓库/游戏开发/threejs-game-skills - Three.js浏览器游戏Agent Skills合集]]
- [[50 来源资料/代码仓库/游戏开发/awesome-gamedev-agent-skills - 多引擎游戏开发Agent Skills合集]]