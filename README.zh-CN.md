<div align="center">

# Livestream Style Video Skill

面向 Claude Code、Cursor、GitHub Copilot 与 Codex 的 **Agent Skill**（`SKILL.md` + 领域词库 + 零依赖命令行脚本）：把任意画风与剧情拆成 `9:16` 竖屏直播视角四镜分镜，编译无乱码的纯净底片提示词，叠加上主流直播间边框特效，并在本地直出 `720p` 高清预演。

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0f172a?style=flat-square)](skills/livestream-style-video/SKILL.md)
[![命令行需要 Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-268354?style=flat-square)](#skill-工作流与安装使用)
[![MIT 许可证](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)](LICENSE)

**[高清短片示例](#短片示例)** · [跨画风角色与直播界面](#跨画风机位与多平台直播界面) · [Skill 工作流与安装](#skill-工作流与安装使用) · [Skill 指南](skills/livestream-style-video/SKILL.md)

[English](README.md) · **简体中文** · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

</div>

<a name="示例与本地-3d-预览"></a>

## 短片示例

装进 AI 编程助手后，本 Skill 会把任意画风和剧情整理成 15 秒、4 镜头（`9:16` 竖屏）的直播视角短片包。仓库自带 8 套角色样本（**多邻国风几何萌宠与扁平 3D 角色**、**Linux Tux / CC0 Rust Ferris / Godot 齿轮机器人等开源吉祥物**、**Minecraft `8×8` 体素剑修**以及 **Roblox R6 方块人**）。点开任意动图即可播放带合成直播间音效的 `720×1280` MP4：

| Duolingo 绿鸟 · 抖音查岗 | 扁平 3D 酷妹 · 夜市自拍 | Linux Tux + Ferris · X 桌播 | Godot 机器人 · 快手 `[AF-C]` |
| :---: | :---: | :---: | :---: |
| <a href="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.mp4"><img src="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.gif" width="196" alt="多邻国风绿鸟午夜查岗 9:16 预览" /></a> | <a href="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.mp4"><img src="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.gif" width="196" alt="扁平3D酷妹夜市试吃 9:16 预览" /></a> | <a href="examples/tux-ferris-code-webcam/assets/tux_ferris_code_webcam.mp4"><img src="examples/tux-ferris-code-webcam/assets/tux_ferris_code_webcam.gif" width="196" alt="Linux企鹅Tux与Rust螃蟹Ferris直播 9:16 预览" /></a> | <a href="examples/godot-bot-unboxing-af/assets/godot_bot_unboxing_af.mp4"><img src="examples/godot-bot-unboxing-af/assets/godot_bot_unboxing_af.gif" width="196" alt="Godot齿轮机器人微距开箱 9:16 预览" /></a> |
| **`8×8` 体素剑修 · 御剑自拍** | **Roblox 跑酷 · 双轨画中画** | **Roblox 走廊 · Ins 自拍杆** | **Roblox 连麦 · 50/50 PK** |
| <a href="examples/voxel-wuxia-sword-live/assets/voxel_wuxia_sword_live.mp4"><img src="examples/voxel-wuxia-sword-live/assets/voxel_wuxia_sword_live.gif" width="196" alt="8x8体素剑修御剑自拍 9:16 预览" /></a> | <a href="examples/roblox-obby-rage-pip/assets/roblox_obby_rage_pip.mp4"><img src="examples/roblox-obby-rage-pip/assets/roblox_obby_rage_pip.gif" width="196" alt="Roblox天空跑酷画中画 9:16 预览" /></a> | <a href="examples/roblox-doors-irl-selfie/assets/roblox_doors_irl_selfie.mp4"><img src="examples/roblox-doors-irl-selfie/assets/roblox_doors_irl_selfie.gif" width="196" alt="Roblox惊悚走廊自拍杆 9:16 预览" /></a> | <a href="examples/roblox-pet-hatch-pk/assets/roblox_pet_hatch_pk.mp4"><img src="examples/roblox-pet-hatch-pk/assets/roblox_pet_hatch_pk.gif" width="196" alt="Roblox双人连麦PK抽神龙 9:16 预览" /></a> |

<a name="分镜拆解与多平台直播表"></a>

## 跨画风机位与多平台直播界面

视频扩散模型在单个 4-5 秒镜头里一旦塞入多步动作或中途切机位，很容易滑回疏离的第三人称空镜。每支 15 秒短片固定拆成四个单动作节拍（`0-3.5s` 开播钩子、`3.5-7.5s` 15° 偏轴读弹幕或对焦自证、`7.5-11.5s` 突发意外、`11.5-15s` 反转收尾）：

| 镜头 01 · 开播查岗 (`0-3.5s`) | 镜头 02 · 扫视弹幕 (`3.5-7.5s`) | 镜头 03 · 红温警告 (`7.5-11.5s`) | 镜头 04 · 星星眼收尾 (`11.5-15s`) |
| :---: | :---: | :---: | :---: |
| <img src="examples/duolingo-owl-streak-cam/assets/shot_01.png" width="200" alt="镜头 01：多邻国风绿鸟微笑挥翅查岗" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_02.png" width="200" alt="镜头 02：15度偏轴扫视借口弹幕眯眼" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_03.png" width="200" alt="镜头 03：红光骤亮亮出365连胜火苗" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_04.png" width="200" alt="镜头 04：秒变弯弯笑眼双翅欢呼" /> |

物理直播机位和角色画风彼此独立（`8 大机位 × 8 类画风`）。下面这张 `3×2` 矩阵展示了同一套直播镜头语言套在不同画风上的效果（多邻国几何萌宠、扁平 3D、Linux Tux + Ferris、Godot 齿轮机器人、`8×8` 体素仙侠和 Roblox R6 画中画）：

<p align="center">
  <img src="assets/showcase/camera_rigs_atlas.zh.png" width="840" alt="六大直播机位与跨画风角色样本 3x2 高清大图" />
</p>

全宽四镜头分镜联系表（弹幕、连击计数和表情变化在页面宽度下直接可读，点击即可查看对应的提示词包）：

<p align="center">
  <a href="examples/tux-ferris-code-webcam/"><img src="examples/tux-ferris-code-webcam/assets/storyboard_sheet.zh.png" width="840" alt="Linux Tux 与 CC0 Rust Ferris 深夜敲代码直播四镜分镜表" /></a>
</p>

<p align="center">
  <a href="examples/voxel-wuxia-sword-live/"><img src="examples/voxel-wuxia-sword-live/assets/storyboard_sheet.zh.png" width="840" alt="8x8 体素仙侠御剑早高峰自拍四镜分镜表" /></a>
</p>

<p align="center">
  <a href="examples/roblox-pet-hatch-pk/"><img src="examples/roblox-pet-hatch-pk/assets/storyboard_sheet.zh.png" width="840" alt="Roblox 双人连麦 PK 抽蛋反杀四镜分镜表" /></a>
</p>

<details>
<summary>展开查看其余 5 套样本的全宽高清四镜分镜表（Duolingo 绿鸟 / 夜市酷妹 / Godot 机器人 / Roblox 跑酷 PiP / DOORS 走廊）</summary>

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

内置五大直播平台的洁净室复刻边框、弹窗与飘心特效（`douyin` 抖音小黄车讲解卡、`kuaishou` 快手连击弹幕与穿云箭、`instagram` 提问置顶卡、`x` 暗夜毛玻璃与 Periscope 六色飘心、`tiktok` 银河玫瑰连击，以及 `clean` 纯净生视频底片，详见[逆向台账](references/platform-ui-rea-ledger.md)）：

<p align="center">
  <img src="assets/showcase/platform_hud_atlas.zh.png" width="840" alt="五大主流直播间边框与纯净底片 3x2 高清可读矩阵" />
</p>

要把互动边框叠到外部 MP4 成片或 OBS 推流里，直接在浏览器打开 [`studio/index.html`](studio/index.html)，即可切换四套实时角色机位、载入本地视频或输出 `#00FF00` 绿幕：

<p align="center">
  <img src="assets/showcase/interactive_hud_studio.png" width="840" alt="浏览器与 OBS 多平台交互式直播 HUD 工作台界面预览" />
</p>

## Skill 工作流与安装使用

<p align="center">
  <img src="docs/pipeline.zh.svg" width="840" alt="Livestream Style Video Skill 五步工作流：锁定机位与画风、剧情转直播分镜、纯净底片与UI分层、8门防跑偏审查、本地成片与HUD预演" />
</p>

### 作为 Agent Skill 安装调用

安装或克隆到宿主的 Skills 目录后，AI 助手会按需读取 [`SKILL.md`](skills/livestream-style-video/SKILL.md) 与 [`references/`](references/)，并自动调用本地脚本。下方手动路径适用于 Codex；GitHub Copilot 放入 `~/.copilot/skills/livestream-style-video`，Claude Code 与 Cursor 放入各自配置的 Skills 目录。

```bash
# 使用 GitHub CLI 或 Skills CLI 一键安装（支持 Claude Code、GitHub Copilot、Codex、Cursor、Gemini CLI）
gh skill install yuzhang-zhong/livestream-style-video livestream-style-video@v2.0.1
npx skills add https://github.com/yuzhang-zhong/livestream-style-video --skill livestream-style-video

# 或手动克隆到宿主 Skills 目录
git clone https://github.com/yuzhang-zhong/livestream-style-video.git ~/.codex/skills/livestream-style-video
```

在 Agent 对话里这样触发：

```text
使用 $livestream-style-video 把「多邻国风圆滚滚绿鸟深夜开播查岗背单词，看到观众找借口瞬间亮红灯掏出 365 连胜火苗」
规划成一支 15 秒 9:16 竖屏直播短片，套用抖音直播间小黄车讲解卡与礼物连击边框。
请给出直播机位与画风锁、4 镜头分镜表和可灵 / 即梦纯净底片图生视频提示词。
```

### 直接运行 Skill 内置命令行脚本

全部脚本都可以在仓库根目录独立运行，基于 Node.js 18+ 标准库，不需要 `npm install` 或 API Key（装有 `python3` Pillow 和 `ffmpeg` 时，可自动合成高清中文 HUD、`256` 色 GIF 与 `720p` H.264 MP4）。

```bash
node scripts/render_preview.mjs --spec templates/custom_livestream_spec.json --out-dir out/ferris-ramen --platform douyin --force
node scripts/shot_compiler.mjs --plot "开源小螃蟹主厨深夜拉面摊自拍看弹幕，身后豚骨汤突然扑锅溢出来" --style opensource-mascot --platform douyin --engine kling --lang zh
node scripts/drift_check.mjs --pack templates/custom_livestream_spec.json --engine kling --lang zh
```

## Skill 脚本、防跑偏检查与参考文档

直接把「直播间画面、滚动弹幕文字」丢给视频模型，常会崩成第三人称电影摇臂、糊在画面里的乱码 UI、硅胶假人脸，或者让 Roblox 主播长出真人五指。本 Skill 把**无字纯净底片**与**后置高清 HUD** 彻底拆开，`drift_check.mjs` 会在生成前逐门拦截这 8 类跑偏问题：

<p align="center">
  <img src="assets/showcase/clean_vs_hud_drift_comparison.zh.png" width="840" alt="第三人称电影跑偏、AI乱码弹幕融化与纯净底片加后置高清HUD全宽对比图" />
</p>

| Skill 组件 | 输出 |
| --- | --- |
| [`SKILL.md`](skills/livestream-style-video/SKILL.md) | Agent Skill 主入口，定义 6 种工作模式（机位设定、剧情转直播、提示词编译、平台 HUD、翻车修复、本地渲染）与 8 项直播视角约束。 |
| [`shot_compiler.mjs`](scripts/shot_compiler.mjs) | 支持 `--plot "<任意剧情>"`、`--spec <episode.json>` 或 8 套模板，生成 15s / 30s / 45s 竖屏纯净底片提示词和 HUD 时间轴（`local3d`、可灵、即梦、海螺、万相、Sora、Veo、Runway）。 |
| [`rig_spec.mjs`](scripts/rig_spec.mjs) | 锁定 8 种物理直播机位 × 8 类画风（`duolingo-mascot`、`opensource-mascot`、`roblox-blocky`、`voxel-sandbox`、`anime-vtuber`、`stylized-3d`、`cinematic-genre-adapt`、`realistic-irl`）与[直播间三态参考卡](assets/showcase/rig_setup_sheet.zh.png)。 |
| [`hud_presets.mjs`](scripts/hud_presets.mjs) | 抖音、快手、Instagram Live、X、TikTok 与纯净模式的 `1080×1920` 安全区、弹幕样式、双槽礼物连击、小黄车/问答弹窗与飘心色板。 |
| [`drift_check.mjs`](scripts/drift_check.mjs) | 8 门中英防跑偏检查器（`--prompt` 或 `--pack`），拦截电影摇臂、弹幕乱码、恐怖谷假人脸、单轨画中画融化与 Roblox 五指/乐高圆粒。 |
| [`render_preview.mjs`](scripts/render_preview.mjs) | 本地软阴影 + 环境光遮蔽 3D + 后置高清 HUD 渲染器，输出 `720×1280` H.264 MP4、`256` 色 GIF 与全宽双语分镜表。 |
| [`studio/index.html`](studio/index.html) | 独立浏览器 / OBS 交互式直播边框工作台，自带 4 套实时 `<canvas>` 角色机位、本地 MP4 导入、弹窗触发器与 `#00FF00` 绿幕导出。 |

[八大机位与光学](references/camera-rigs-and-optics.md) · [跨画风适配矩阵](references/style-adapters-matrix.md) · [任意剧情转直播节奏](references/plot-to-livestream-beats.md) · [五大平台界面逆向台账](references/platform-ui-rea-ledger.md) · [各模型提示词](references/model-prompt-playbook.md) · [跑偏修复](references/rescue-and-anti-drift.md) · [8 套分镜模板](references/viral-livestream-archetypes.md)

## 常见问题 · FAQ

<details>
<summary>为什么直接让 Sora、可灵（Kling）、即梦（Seedance）、海螺或通义万相生成直播间视频会出现弹幕乱码、小窗融化或电影空镜跑偏？</summary>

视频扩散模型直接画文字会把弹幕和礼物框烤成外星乱码，也容易退化成不看镜头的第三人称摇臂镜头。本工具采用**纯净底片（Clean-Plate）+ 后置 HUD 分层合成**：先锁定 8 大物理直播机位（桌面摄像头、自拍杆夜市/御剑、右上角画中画双轨 `two separate clean plates`、手掌挡背后 `[AF-C]` 微距开箱、双人 50/50 连麦 PK）与 `15°` 偏轴读弹幕眼神生成零文字底片，再通过 `render_preview.mjs` 或浏览器/OBS 工作台 [`studio/index.html`](studio/index.html) 叠上**抖音小黄车讲解卡、快手穿云箭连击、TikTok / Instagram / X 飘心边框或 `#00FF00` 绿幕素材**，作为剪映付费直播模板的免费开源平替（MIT 许可）。

</details>

## 语言

Agent Skill 回复与命令行 `--lang` 支持 `en`、`zh`、`zh-tw`、`ja`、`ko`、`es`、`fr`、`de`、`pt`、`ru`。

[English](README.md) · **简体中文** · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

[MIT 许可证](LICENSE)。独立开源 Agent Skill 项目，采用洁净室几何重构直播界面与原创/CC0/开源灵感吉祥物模型，不使用官方台标，与 Duolingo、字节跳动、快手、Meta、X Corp. 或 Roblox Corporation 无隶属或背书关系。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 AI 短视频与 Agent Skill 项目：

- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video)：锁定 R6/R15 比例的 9:16 Roblox 方块人短视频 Agent Skill，可直接配合本项目的直播机位使用。
- [minecraft-style-video](https://github.com/yuzhang-zhong/minecraft-style-video)：锁定 8×8×8/16×16×16 像素网格的 9:16 Minecraft 体素短视频 Agent Skill。
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding)：新装 Agent Skill 安全只读探测与一页式速查卡生成元技能。
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard)：用系统钥匙串替代明文 `.env` 的 API Key 隔离 CLI 与 Agent Skill。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
