<div align="center">

# Livestream Style Video Skill

面向 Claude Code、Cursor、GitHub Copilot 与 Codex 的 Agent Skill，把任意画风和剧情改成 `9:16` 竖屏直播视角短片。它会安排贴合现实的直播机位、生成无乱码的纯净底片提示词、在本地渲染带弹幕边框的 `720p` 预演，并自带浏览器与 OBS 直播界面工作台。

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0f172a?style=flat-square)](skills/livestream-style-video/SKILL.md)
[![命令行需要 Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-268354?style=flat-square)](#深入使用与脚本工具)
[![MIT 许可证](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)](LICENSE)

**[高清短片示例](#短片示例)** · [跨画风机位与直播界面](#跨画风机位与多平台直播界面) · [安装与调用](#作为-agent-skill-安装调用) · [Skill 指南](skills/livestream-style-video/SKILL.md)

[English](README.md) · **简体中文** · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

</div>

## 这个项目解决什么问题

直接让 AI 视频模型生成「抖音或 TikTok 直播间，画面里带滚动弹幕」，几乎一定会出两个问题。一是模型会把弹幕和礼物框直接烤成外星乱码，二是镜头很容易滑回疏离的第三人称摇臂画面，主播根本不看镜头。

这个 Skill 把两件事拆开来做。外部视频模型只负责拍干净、无文字的直播机位底片（固定桌播、手持自拍、微距开箱、游戏画中画或双人连麦 PK），确保主播对着镜头互动并偏眼看弹幕；清晰的平台边框、弹幕和礼物连击再由本地预演工具或浏览器/OBS 工作台后置叠上去，这样文字永远清楚，也能随时切换平台样式。

<a name="示例与本地-3d-预览"></a>

## 短片示例

建议先看下面两支：绿鸟桌播机位固定，靠侧眼读弹幕带出情绪反差；夜市自拍把焦点让给靠近镜头的烤串，同时保住主播表情。点击动图可播放 `720×1280` MP4。这些都是本地离线预演，用来在花钱调用视频模型前先看构图、节奏和弹幕位置，声音为合成音效。

| 绿鸟午夜查岗 · 固定桌播 | 辣串挑战 · 夜市自拍 |
| :---: | :---: |
| <a href="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.mp4"><img src="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.gif" width="168" alt="绿鸟坐在暖色台灯旁，桌钟显示 23:58" /></a> | <a href="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.mp4"><img src="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.gif" width="168" alt="夜市灯笼下，Lila 把辣串举近前置镜头" /></a> |
| [播放 MP4](examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.mp4) · [分镜和提示词](examples/duolingo-owl-streak-cam/) | [播放 MP4](examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.mp4) · [分镜和提示词](examples/duolingo-chill-night-market/) |

其他样例：[Tux 与 Ferris 桌播](examples/tux-ferris-code-webcam/) · [Godot 开箱](examples/godot-bot-unboxing-af/) · [体素御剑自拍](examples/voxel-wuxia-sword-live/) · [Roblox 跑酷画中画](examples/roblox-obby-rage-pip/) · [Roblox DOORS](examples/roblox-doors-irl-selfie/) · [Roblox 连麦 PK](examples/roblox-pet-hatch-pk/)。

<a name="skill-工作流与安装使用"></a>

## 作为 Agent Skill 安装调用

使用 GitHub CLI 或跨 Agent 的 Skills CLI 一键安装（支持 Claude Code、GitHub Copilot、Codex、Cursor、Gemini CLI 与 Pi）：

```bash
gh skill install yuzhang-zhong/livestream-style-video livestream-style-video@v2.0.1
npx skills add https://github.com/yuzhang-zhong/livestream-style-video --skill livestream-style-video
```

也可以直接克隆到宿主的 Skills 目录（下面以 Codex 为例，GitHub Copilot 放入 `~/.copilot/skills/livestream-style-video`）：

```bash
git clone https://github.com/yuzhang-zhong/livestream-style-video.git ~/.codex/skills/livestream-style-video
```

装好后，可以直接这样向 Agent 提需求：

```text
使用 $livestream-style-video 把「多邻国风圆滚滚绿鸟深夜开播查岗背单词，看到观众找借口瞬间亮红灯掏出 365 连胜火苗」
规划成一支 15 秒 9:16 竖屏直播短片，套用抖音直播间小黄车讲解卡与礼物连击边框。
请给出直播机位与画风锁、4 镜头分镜表和可灵 / 即梦纯净底片图生视频提示词。
```

<a name="分镜拆解与多平台直播表"></a>

## 跨画风机位与多平台直播界面

### 每镜一个直播节拍

4-5 秒的镜头里如果中途换机位或塞入太多动作，视频模型很容易打回第三人称空镜。每支 15 秒直播短片拆成四个清晰节拍：开播钩子（`0-3.5s`）、偏眼读弹幕或举物对焦（`3.5-7.5s`）、突发状况（`7.5-11.5s`）和弹幕刷屏收尾（`11.5-15s`）。

| 镜头 01 · 开播查岗 (`0-3.5s`) | 镜头 02 · 扫视弹幕 (`3.5-7.5s`) | 镜头 03 · 红温警告 (`7.5-11.5s`) | 镜头 04 · 星星眼收尾 (`11.5-15s`) |
| :---: | :---: | :---: | :---: |
| <img src="examples/duolingo-owl-streak-cam/assets/shot_01.png" width="200" alt="镜头 01：多邻国风绿鸟微笑挥翅查岗" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_02.png" width="200" alt="镜头 02：15度偏轴扫视借口弹幕眯眼" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_03.png" width="200" alt="镜头 03：红光骤亮亮出365连胜火苗" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_04.png" width="200" alt="镜头 04：秒变弯弯笑眼双翅欢呼" /> |

### 直播机位和角色画风彼此独立

8 种物理直播机位可以自由搭配 8 类画风，不管是萌宠吉祥物、开源社区角色、体素修仙、Roblox R6 画中画、二次元 VTuber 还是写实真人直播，都能复用同一套镜头语言。

<p align="center">
  <img src="assets/showcase/camera_rigs_atlas.zh.png" width="840" alt="六大直播机位与跨画风角色样本 3x2 高清大图" />
</p>

<details>
<summary>展开查看全部 8 套样例的全宽四镜分镜表</summary>

<p align="center">
  <a href="examples/tux-ferris-code-webcam/"><img src="examples/tux-ferris-code-webcam/assets/storyboard_sheet.zh.png" width="840" alt="Linux Tux 与 CC0 Rust Ferris 深夜敲代码直播四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/voxel-wuxia-sword-live/"><img src="examples/voxel-wuxia-sword-live/assets/storyboard_sheet.zh.png" width="840" alt="8x8 体素仙侠御剑早高峰自拍四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/roblox-pet-hatch-pk/"><img src="examples/roblox-pet-hatch-pk/assets/storyboard_sheet.zh.png" width="840" alt="Roblox 双人连麦 PK 抽蛋反杀四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/duolingo-owl-streak-cam/"><img src="examples/duolingo-owl-streak-cam/assets/storyboard_sheet.zh.png" width="840" alt="多邻国风绿鸟午夜查岗四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/duolingo-chill-night-market/"><img src="examples/duolingo-chill-night-market/assets/storyboard_sheet.zh.png" width="840" alt="扁平3D酷妹夜市烤串四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/godot-bot-unboxing-af/"><img src="examples/godot-bot-unboxing-af/assets/storyboard_sheet.zh.png" width="840" alt="Godot齿轮机器人微距开箱四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/roblox-obby-rage-pip/"><img src="examples/roblox-obby-rage-pip/assets/storyboard_sheet.zh.png" width="840" alt="Roblox天空跑酷画中画四镜分镜表" /></a>
</p>
<p align="center">
  <a href="examples/roblox-doors-irl-selfie/"><img src="examples/roblox-doors-irl-selfie/assets/storyboard_sheet.zh.png" width="840" alt="Roblox惊悚走廊自拍杆四镜分镜表" /></a>
</p>

</details>

### 先拍纯净底片，再叠高清直播界面

生成视频前，检查脚本会提前拦住电影摇臂跑偏、糊在画面里的乱码文字、单轨画中画融化以及角色造型串味。拿到干净底片后，可以按 `1080×1920` 安全区叠上抖音小黄车、快手连击、Instagram 提问卡、X 暗夜飘心或 TikTok 礼物特效，也可以直接保留无字 `clean` 底片。

<p align="center">
  <img src="assets/showcase/clean_vs_hud_drift_comparison.zh.png" width="840" alt="第三人称电影跑偏、AI乱码弹幕融化与纯净底片加后置高清HUD全宽对比图" />
</p>

<p align="center">
  <img src="assets/showcase/platform_hud_atlas.zh.png" width="840" alt="五大主流直播间边框与纯净底片 3x2 高清可读矩阵" />
</p>

直接在浏览器打开 [`studio/index.html`](studio/index.html)，可以试叠内置无字样片，也可以导入自己的 MP4，或开启绿幕模式作为 OBS 浏览器源使用：

<p align="center">
  <img src="assets/showcase/interactive_hud_studio.png" width="840" alt="浏览器与 OBS 多平台交互式直播 HUD 工作台界面预览" />
</p>

## 使用前须知

命令行脚本只依赖 Node.js 18+ 标准库，不需要 `npm install` 或视频模型 API Key；如果需要在本地合成高清中文直播界面、GIF 和 `720p` MP4，本机装好 `python3`（带 Pillow）和 `ffmpeg` 即可。

外部视频模型属于可选环节。本地预演确认构图和弹幕位置满意后，可以把编译出的纯净底片提示词直接放进可灵、即梦、海螺、通义万相、Sora、Veo 或 Runway 生成最终成片。

<a name="深入使用与脚本工具"></a>

<details>
<summary>深入使用：流程图、命令行脚本、参考手册与本地验证</summary>

<p align="center">
  <img src="docs/pipeline.zh.svg" width="820" alt="Livestream Style Video Skill 五步工作流：锁定机位与画风、剧情转直播分镜、纯净底片与UI分层、8门防跑偏审查、本地成片与HUD预演" />
</p>

在仓库根目录可直接运行 Node.js 18+ 脚本：

```bash
node scripts/render_preview.mjs --spec templates/custom_livestream_spec.json --out-dir out/ferris-ramen --platform douyin --force
node scripts/shot_compiler.mjs --plot "开源小螃蟹主厨深夜拉面摊自拍看弹幕，身后豚骨汤突然扑锅溢出来" --style opensource-mascot --platform douyin --engine kling --lang zh
node scripts/drift_check.mjs --pack templates/custom_livestream_spec.json --engine kling --lang zh
```

| 组件 | 作用 |
| --- | --- |
| [`skills/livestream-style-video/SKILL.md`](skills/livestream-style-video/SKILL.md) | Skill 主入口，定义 6 种工作模式与直播视角规则。 |
| [`scripts/shot_compiler.mjs`](scripts/shot_compiler.mjs) | 把 `--plot`、`--spec` 或 8 套模板编译成 15s / 30s / 45s 纯净底片提示词与界面时间轴。 |
| [`scripts/rig_spec.mjs`](scripts/rig_spec.mjs) | 组合 8 种物理直播机位与 8 类画风，并输出[直播间三态参考卡](assets/showcase/rig_setup_sheet.zh.png)提示词。 |
| [`scripts/hud_presets.mjs`](scripts/hud_presets.mjs) | 抖音、快手、Instagram Live、X、TikTok 与纯净模式的 `1080×1920` 安全区与弹窗配置。 |
| [`scripts/drift_check.mjs`](scripts/drift_check.mjs) | 8 门中英防跑偏检查，拦截电影摇臂、弹幕乱码、画中画融化与角色串味。 |
| [`scripts/render_preview.mjs`](scripts/render_preview.mjs) | 本地渲染 `720×1280` H.264 MP4、GIF 与全宽双语分镜表。 |
| [`studio/index.html`](studio/index.html) | 浏览器与 OBS 直播界面工作台，支持内置样片、本地视频导入与 `#00FF00` 绿幕抠像。 |

参考手册：[八大机位与光学](references/camera-rigs-and-optics.md) · [跨画风适配矩阵](references/style-adapters-matrix.md) · [任意剧情转直播节奏](references/plot-to-livestream-beats.md) · [五大平台界面逆向台账](references/platform-ui-rea-ledger.md) · [各模型提示词](references/model-prompt-playbook.md) · [跑偏修复](references/rescue-and-anti-drift.md) · [8 套分镜模板](references/viral-livestream-archetypes.md)

本地验证：

```bash
npm run validate && npm run test:discovery && npm test
```

</details>

## 语言

Agent Skill 回复与命令行 `--lang` 支持 `en`、`zh`、`zh-tw`、`ja`、`ko`、`es`、`fr`、`de`、`pt`、`ru`。

[English](README.md) · **简体中文** · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

[MIT 许可证](LICENSE)。独立开源 Agent Skill 项目，采用洁净室几何重构直播界面与原创或开源灵感吉祥物造型，不使用官方台标，与 Duolingo、字节跳动、快手、Meta、X Corp. 或 Roblox Corporation 无隶属或背书关系。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 AI 短视频与 Agent Skill 项目：

- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video)：9:16 Roblox R6/R15 方块人短视频 Agent Skill，可直接配合本项目的直播机位使用。
- [lego-style-video](https://github.com/yuzhang-zhong/lego-style-video)：9:16 乐高风格定格积木短视频 Agent Skill 与本地 3D 预演工具。
- [minecraft-style-video](https://github.com/yuzhang-zhong/minecraft-style-video)：9:16 Minecraft 体素短视频 Agent Skill 与本地 3D 预演引擎。
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：新装 Agent Skill 安全只读探测与一页式速查卡生成工具。
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard)：用系统钥匙串替代明文 `.env` 的 API Key 隔离 CLI 与 Agent Skill。
