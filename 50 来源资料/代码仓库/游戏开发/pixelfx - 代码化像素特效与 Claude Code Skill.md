---
id: source-20261202-pixelfx
title: pixelfx - 代码化像素特效与 Claude Code Skill
type: source
status: active
created: 2026-12-02
updated: 2026-12-02
tags:
  - 来源/代码仓库
  - 主题/游戏开发
  - 主题/AI
  - 主题/Agent
  - 主题/像素画
  - 主题/特效
  - 主题/精灵图
  - 主题/开源资源
author: Patch
source_type: repo
source_url: https://github.com/patch-gg/pixelfx
source_author: Patch
source_date: 2026-10-30
summary: 面向浏览器游戏和多种游戏引擎的代码化像素特效库，包含 244 个可实时预览、换色、镜像的特效与动画，支持直接接入 Canvas、Phaser、PixiJS、Kaplay、three.js，也可导出精灵图集；同时提供 Claude Code Skill，用于查找、使用、生成和检查像素特效。
related:
  - [[40 知识导航/游戏开发]]
  - [[40 知识导航/AI 编程 Agent]]
  - [[50 来源资料/代码仓库/游戏开发/sprite-gen - 2D游戏精灵图与动画图集生成Skill]]
discovery_source: https://www.toutiao.com/article/7710472472743428617/
---

# pixelfx - 代码化像素特效与 Claude Code Skill

## Source summary

**pixelfx**（[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)）是一套开源的**代码化像素特效与动画库**：244 个特效中的每一个都是一小段代码，而不是固定图片。项目覆盖火焰、爆炸、魔法、天气、UI、拾取物、小生物等 21 个分类，可在线预览、换色、镜像，并直接放进浏览器游戏，或导出到其他游戏引擎。

核心一句话：**用可编程、可复现的像素特效替代静态素材，并让 Claude Code 协助挑选、生成和迭代特效。**

- 244 个代码化像素特效，21 个分类
- MIT 许可证，代码和特效可用于商业项目
- JavaScript 与 Node.js 项目；浏览器侧无运行时依赖
- 默认分支：`main`
- 项目作者：[Patch](https://patch.gg)
- 文章发现来源：[头条文章](https://www.toutiao.com/article/7710472472743428617/)

## 核心功能

- **特效库**：火焰、爆炸、水、冰、闪电、科幻、近战、冲击、投射物、奥术、神圣、暗影、状态、自然、天气、UI、拾取物、过渡和小生物等 21 类，共 244 个效果。
- **浏览器接入**：使用 `createFrame`、`createFx`、`update`、`draw`、`composite` 等 API，适合 Canvas、Phaser、PixiJS、Kaplay、three.js 等网页游戏。
- **颜色与变换**：每个特效接受调色板，可不改特效代码就生成蓝色火焰、粉色治疗等变体；支持镜像、旋转、种子等选项。
- **动作演出**：61 个带角色的特效和 12 套连招，覆盖起手、攻击、命中定格、击退、震屏、收招等完整打击感流程；用 `createAct` 替代 `createFx` 即可播放角色与目标。
- **精灵图导出**：`render.mjs --sheet` 输出透明 PNG 和 Aseprite 风格 JSON，包含帧矩形、帧时长、锚点、fps、循环、列数和 pivot，便于 Godot、Unity、GameMaker 等引擎导入。
- **整库导出**：`tools/sheets.mjs` 可以把整个特效库导出为精灵图集。
- **Claude Code Skill**：安装后让 Claude Code 查找、使用、导出、生成和检查特效，并按“起草、渲染、观察、改进”的流程迭代。
- **质量检查**：`check.mjs` 可检查溢出、接缝、未设随机种子和慢帧等问题。

## 特效与动作模型

### 代码化特效

- 纯特效从时间 `t` 计算帧，适合循环动画且不易产生首尾接缝。
- 模拟特效使用带种子的粒子、碎屑和光照模拟，在不同帧率下保持可复现。
- 每个效果在局部坐标中绘制，调用方负责放置、镜像和旋转。
- `color` 缓冲保存像素颜色，`light` 缓冲保存叠加光效，合成时再将光照加到颜色上。

### Acting 系统

单个特效容易像“贴纸”，Acting 系统把角色身体动作、目标反馈和命中反馈一起编排。动作数据包括 poses、wind-up、recovery、hits、freeze、shake、push 等信息；也可以用 `skeleton(pose)` 和 `posedParts(pose)` 获取角色骨架与分层身体部件，用于接入自有角色或挂载额外效果。

注意：带角色的特效默认画的是项目自带的灰色示例角色；如果正式项目使用自有角色，需要根据动作时序重新驱动自己的角色动画。单独导出的特效 ID 保持不变。

## 快速开始

### 浏览器游戏中直接使用

```bash
npm i github:patch-gg/pixelfx
```

示例：

```js
import { createFrame, clearFrame, createFx, composite } from pixelfx;
import * as frostNova from pixelfx/fx/ice/frost-nova;

const frame = createFrame(320, 180);
const fx = createFx(frostNova, { x: 160, y: 140 });

function tick(dt) {
  fx.update(dt);
  clearFrame(frame);
  fx.draw(frame, back);
  // 绘制角色
  fx.draw(frame, front);
}
```

也可以复制 `src/core` 和需要的效果文件到自己的项目中。

### 导出精灵图

```bash
node tools/render.mjs ice/frost-nova --sheet
node tools/render.mjs fire/torch --gif --opts '{palette: [#102, #215, #43a, #8cf, #cff, #fff]}'
node tools/sheets.mjs
```

`--sheet` 会输出透明 PNG 和 Aseprite 风格 JSON；JSON 中包含帧位置、持续时间以及 `meta.pixelfx` 元数据。

## Claude Code Skill

安装方式：

```text
/plugin marketplace add patch-gg/pixelfx
/plugin install pixelfx@pixelfx
```

也可以把仓库中的 `skills/pixelfx` 复制到 `~/.claude/skills/`。安装后可直接提出类似需求：

- 给法师的大招加入 frost nova
- 生成多个金币拾取闪光版本并筛选最佳方案
- 把火焰和爆炸分类导出为 Godot 精灵图
- 让一个命中特效更有打击感
- 给法术增加起手动作并让敌人产生受击反馈

## 自定义特效

```bash
node tools/new.mjs arcane/my-spell
node tools/render.mjs arcane/my-spell
node tools/check.mjs arcane/my-spell
node tools/act.mjs arcane/my-spell
```

`docs/AUTHORING.md` 说明绘制 API、文件契约和质量标准；`tools/serve.mjs` 可在本地启动带自定义效果的画廊。

## 适用场景

- Canvas、Phaser、PixiJS、Kaplay、three.js 等浏览器游戏需要快速加入可调色的像素 VFX。
- Godot、Unity、GameMaker、Defold、LÖVE、Bevy 等引擎需要透明精灵图和动画元数据。
- 想用 Claude Code 以 Agent 方式完成特效检索、生成、预览、导出和质量检查。
- 需要可复现的粒子动画、调色板变体、命中停顿、震屏和角色受击反馈。

## 注意事项

- MIT 适用于代码和特效，但部分内容改编自 Hugo Duprez 的 MIT 特效与 Hollow Crown 的 MIT 源码，具体以 `NOTICE.md` 为准。
- `gallery/fonts` 中的 Patch 像素字体属于 Patch 自有资源，不在 MIT 范围内，商业使用前需单独确认。
- Claude Code Skill 只能辅助生成和检查，最终视觉效果仍需人工验收。
- 若通过 Patch 发布游戏，需要 Windows 电脑运行 Patch Desktop；README 说明它会先运行游戏测试后再发布。
- GIF 或 MP4 等预览可能需要额外的 ffmpeg；仓库 README 标注 Node.js 18 或更新版本。

## 链接

- **GitHub 仓库**：https://github.com/patch-gg/pixelfx
- **在线画廊**：https://patch-gg.github.io/pixelfx/
- **Patch 在线区块**：https://patch.gg/patch/pixel-effects
- **特效目录**：https://github.com/patch-gg/pixelfx/blob/main/docs/CATALOG.md
- **作者契约与绘制文档**：https://github.com/patch-gg/pixelfx/blob/main/docs/AUTHORING.md
- **Claude Code Skill**：https://github.com/patch-gg/pixelfx/blob/main/skills/pixelfx/SKILL.md
- **NOTICE**：https://github.com/patch-gg/pixelfx/blob/main/NOTICE.md
- **Issues**：https://github.com/patch-gg/pixelfx/issues
- **Hugo Duprez 的方法介绍**：https://www.spritefusion.com/blog/how-to-make-good-pixel-art-effects-with-claude
- **Hugo Duprez 的开源特效**：https://www.spritefusion.com/pixel-art-vfx
- **许可证**：https://github.com/patch-gg/pixelfx/blob/main/LICENSE
- **发现文章**：https://www.toutiao.com/article/7710472472743428617/

## My takeaways

1. **定位**：pixelfx 不是静态素材包，而是可调色、可复现、可导出并可在运行时绘制的像素特效代码库。
2. **优先价值**：对网页游戏最直接，能够无依赖接入 Canvas 生态；对其他引擎则通过精灵图和 Aseprite 风格 JSON 做跨引擎交付。
3. **差异化能力**：Acting 系统把特效和身体动作、受击目标、命中停顿、震屏结合，解决“特效好看但打击感不足”的问题。
4. **与 sprite-gen 的关系**：sprite-gen 主要从基准图生成 2D 角色精灵图集；pixelfx 主要提供可编程的像素 VFX 和动作反馈，二者可组合使用。
5. **检索关键词**：pixelfx、pixel art effects、代码化特效、Claude Code Skill、acting system、sprite sheet、Aseprite、游戏打击感。

## Related

- [[40 知识导航/游戏开发]]
- [[40 知识导航/AI 编程 Agent]]
- [[50 来源资料/代码仓库/游戏开发/sprite-gen - 2D游戏精灵图与动画图集生成Skill]]