<div align="center">

# Livestream Style Video Skill

An Agent Skill for Claude Code, Cursor, GitHub Copilot, and Codex that turns any story or visual style into a `9:16` livestream-POV short. It plans realistic streamer camera angles, compiles clean UI-free prompts for video models, renders offline `720p` previews with platform chat overlays, and includes a browser/OBS HUD studio.

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0f172a?style=flat-square)](skills/livestream-style-video/SKILL.md)
[![Node.js 18+ for the CLI](https://img.shields.io/badge/Node.js-18%2B-268354?style=flat-square)](#under-the-hood)
[![MIT license](https://img.shields.io/badge/License-MIT-2563eb?style=flat-square)](LICENSE)

**[Video examples](#video-examples)** · [Camera rigs & live HUDs](#scene-boards-and-shot-pacing) · [Install v2.0.1](#install-as-an-agent-skill) · [Skill guide](skills/livestream-style-video/SKILL.md)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

</div>

## Why this exists

Prompting an AI video model for "a TikTok or Douyin livestream with scrolling comments" almost always breaks in two ways. The model bakes garbled alien text straight into the video, and it drifts into detached third-person cinema shots where the host ignores the camera.

This skill separates the two jobs. Video models only shoot clean, UI-free livestream perspectives (desktop webcam, handheld selfie, unboxing close-up, gaming PiP, or split-screen PK) where the host actually talks to the lens and glances toward chat. Crisp platform overlays (Douyin, Kuaishou, Instagram Live, X, or TikTok) are layered on afterward by the local previewer or the browser/OBS studio, so every comment pill and gift banner stays sharp.

<a name="examples-and-local-3d-previews"></a>

## Video examples

Start with the owl webcam or the night-market selfie below. The webcam holds still while the owl reads chat; the handheld shot follows the chili skewer toward the lens without losing the host's expression. Click either GIF to play the `720×1280` MP4. These are offline animatics with synthesized sound for judging framing, pacing, and HUD placement before spending credits on a video model.

| Midnight streak check · Webcam | Chili skewer challenge · Phone selfie |
| :---: | :---: |
| <a href="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.mp4"><img src="examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.gif" width="168" alt="LingoOwl at a warm desk with a boom mic and a 23:58 clock" /></a> | <a href="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.mp4"><img src="examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.gif" width="168" alt="Lila holds a chili skewer toward the lens at a lantern-lit food stall" /></a> |
| [MP4](examples/duolingo-owl-streak-cam/assets/duolingo_owl_streak_cam.mp4) · [Shot pack](examples/duolingo-owl-streak-cam/) | [MP4](examples/duolingo-chill-night-market/assets/duolingo_chill_night_market.mp4) · [Shot pack](examples/duolingo-chill-night-market/) |

More examples: [Tux and Ferris dev cam](examples/tux-ferris-code-webcam/) · [Godot unboxing](examples/godot-bot-unboxing-af/) · [Voxel sword selfie](examples/voxel-wuxia-sword-live/) · [Roblox obby PiP](examples/roblox-obby-rage-pip/) · [Roblox DOORS](examples/roblox-doors-irl-selfie/) · [Roblox co-host PK](examples/roblox-pet-hatch-pk/).

<a name="skill-workflow-and-quick-start"></a>

## Install as an Agent Skill

Install via GitHub CLI or the cross-agent Skills CLI (Claude Code, GitHub Copilot, Codex, Cursor, Gemini CLI, and Pi):

```bash
gh skill install yuzhang-zhong/livestream-style-video livestream-style-video@v2.0.1
npx skills add https://github.com/yuzhang-zhong/livestream-style-video --skill livestream-style-video
```

You can also clone the repository directly into your agent host's skills folder (for example `~/.codex/skills/livestream-style-video` for Codex or `~/.copilot/skills/livestream-style-video` for GitHub Copilot):

```bash
git clone https://github.com/yuzhang-zhong/livestream-style-video.git ~/.codex/skills/livestream-style-video
```

Once installed, try prompting your agent:

```text
Use $livestream-style-video to adapt "a plump green language-tutor owl hosting an 11:58 PM streak check-in stream when chat makes excuses"
into a 15-second 9:16 desktop-webcam livestream with Douyin live shopping and gift combo overlays.
Give me the camera rig lock, a 4-shot clean-plate storyboard, and Kling / Seedance I2V prompts.
```

<a name="scene-boards-and-shot-pacing"></a>

## How a livestream short comes together

### One livestream beat per shot

Switching mounts mid-clip or chaining several actions inside 4-5 seconds causes video models to break camera placement. Each 15-second short follows four simple beats: a cold-open greeting (`0-3.5s`), reading chat or showing an item to the lens (`3.5-7.5s`), an unscripted twist (`7.5-11.5s`), and a payoff as chat floods in (`11.5-15s`).

| Shot 01 · Hook (`0-3.5s`) | Shot 02 · Chat read (`3.5-7.5s`) | Shot 03 · Alert twist (`7.5-11.5s`) | Shot 04 · Payoff (`11.5-15s`) |
| :---: | :---: | :---: | :---: |
| <img src="examples/duolingo-owl-streak-cam/assets/shot_01.png" width="200" alt="Shot 01: cheerful green owl waving into 24mm webcam" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_02.png" width="200" alt="Shot 02: 15-degree chat glance reading excuses with narrowed brows" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_03.png" width="200" alt="Shot 03: crimson rim alert holding 365 streak flame trophy" /> | <img src="examples/duolingo-owl-streak-cam/assets/shot_04.png" width="200" alt="Shot 04: instant happy arc eyes and celebratory wing flaps" /> |

### Camera rigs and visual styles stay independent

You can pair any of the 8 camera rigs with any of the 8 visual styles, from mascots and open-source characters to voxel wuxia, Roblox R6 PiP, anime VTubers, or live-action IRL.

<p align="center">
  <img src="assets/showcase/camera_rigs_atlas.en.png" width="840" alt="Six core livestream camera rigs across Duolingo, Tux/Ferris, Godot Bot, 8x8 Voxel, and Roblox R6 casts" />
</p>

<details>
<summary>Browse full-width 4-shot storyboard sheets across all 8 examples</summary>

<p align="center">
  <a href="examples/tux-ferris-code-webcam/"><img src="examples/tux-ferris-code-webcam/assets/storyboard_sheet.en.png" width="840" alt="Linux Tux and Rust Ferris 2AM deploy webcam 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/voxel-wuxia-sword-live/"><img src="examples/voxel-wuxia-sword-live/assets/storyboard_sheet.en.png" width="840" alt="Voxel 8x8x8 Wuxia Flying-Sword 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/roblox-pet-hatch-pk/"><img src="examples/roblox-pet-hatch-pk/assets/storyboard_sheet.en.png" width="840" alt="Roblox 50/50 Co-Host Egg PK 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/duolingo-owl-streak-cam/"><img src="examples/duolingo-owl-streak-cam/assets/storyboard_sheet.en.png" width="840" alt="Duolingo Owl Streak Cam 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/duolingo-chill-night-market/"><img src="examples/duolingo-chill-night-market/assets/storyboard_sheet.en.png" width="840" alt="Flat-3D Night-Market Selfie 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/godot-bot-unboxing-af/"><img src="examples/godot-bot-unboxing-af/assets/storyboard_sheet.en.png" width="840" alt="Godot Gear-Bot Autofocus Unboxing 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/roblox-obby-rage-pip/"><img src="examples/roblox-obby-rage-pip/assets/storyboard_sheet.en.png" width="840" alt="Roblox Sky-Obby PiP 4-shot storyboard sheet" /></a>
</p>
<p align="center">
  <a href="examples/roblox-doors-irl-selfie/"><img src="examples/roblox-doors-irl-selfie/assets/storyboard_sheet.en.png" width="840" alt="Roblox DOORS Corridor Selfie 4-shot storyboard sheet" /></a>
</p>

</details>

### Clean footage first, crisp HUD afterward

Before generating clips, the skill checks each prompt for cinema camera drift, burned-in UI text, single-pass PiP melt, and style leaks. Once you have clean footage (either from the local previewer or an external video model), you can overlay clean-room `1080×1920` platform chrome for Douyin, Kuaishou, Instagram Live, X, or TikTok, or keep the raw `clean` plate.

<p align="center">
  <img src="assets/showcase/clean_vs_hud_drift_comparison.en.png" width="840" alt="Four-panel anti-drift check comparing third-person cinema drift and burned-in gibberish UI against a clean raw camera plate and post-composited HUD" />
</p>

<p align="center">
  <img src="assets/showcase/platform_hud_atlas.en.png" width="840" alt="3x2 High-DPI livestream HUD matrix: Douyin, Kuaishou, Instagram Live, X/Periscope, TikTok Live, and Clean Raw Plate" />
</p>

To layer interactive chat, gift combos, or green-screen overlays onto your own `.mp4` or an OBS scene, open [`studio/index.html`](studio/index.html) directly in a browser:

<p align="center">
  <img src="assets/showcase/interactive_hud_studio.png" width="840" alt="Browser and OBS Multi-Platform Livestream HUD Studio preview" />
</p>

## Good to know

The CLI runs on Node.js 18+ using only built-in modules, with no `npm install` or video-model API keys required. If you want local high-DPI HUD compositing, 256-color GIFs, and `720p` MP4 packaging, install `python3` with Pillow and `ffmpeg`.

External video models are optional. When you are ready to generate finished clips from the clean-plate prompts, the compiler outputs formats tailored for Kling, Seedance/Jimeng, Hailuo, Wan, Sora, Veo, and Runway.

<a name="under-the-hood"></a>

<details>
<summary>Under the hood: workflow diagram, CLI commands, scripts, and references</summary>

<p align="center">
  <img src="docs/pipeline.en.svg" width="820" alt="Five-step Livestream Style Video Skill workflow: Lock Rig and Style, Plot to Live Beats, Clean Plate and HUD, 8-Gate Drift Lint, and Local 3D plus HUD Preview" />
</p>

Run the CLI tools directly from the repository root on Node.js 18+:

```bash
node scripts/render_preview.mjs --spec templates/custom_livestream_spec.json --out-dir out/ferris-ramen --platform douyin --force
node scripts/shot_compiler.mjs --plot "Open-source crab chef reading live chat at 2am when the ramen broth pot boils over" --style opensource-mascot --platform douyin --engine kling --lang en
node scripts/drift_check.mjs --pack templates/custom_livestream_spec.json --engine kling --lang en
```

| Component | Role |
| --- | --- |
| [`skills/livestream-style-video/SKILL.md`](skills/livestream-style-video/SKILL.md) | Skill entry point defining 6 production modes and livestream camera rules. |
| [`scripts/shot_compiler.mjs`](scripts/shot_compiler.mjs) | Compiles `--plot`, `--spec`, or 8 built-in templates into 15s / 30s / 45s clean-plate prompts and HUD timelines. |
| [`scripts/rig_spec.mjs`](scripts/rig_spec.mjs) | Combines 8 camera rigs with 8 visual styles plus a [3-state setup sheet](assets/showcase/rig_setup_sheet.en.png) prompt. |
| [`scripts/hud_presets.mjs`](scripts/hud_presets.mjs) | `1080×1920` safe zones, comment styles, gift combos, popups, PK bars, and heart palettes for 5 platforms plus `clean`. |
| [`scripts/drift_check.mjs`](scripts/drift_check.mjs) | 8-gate prompt linter catching cinema drift, burned-in UI text, PiP melt, and character style leaks. |
| [`scripts/render_preview.mjs`](scripts/render_preview.mjs) | Renders local `720×1280` H.264 MP4s, GIFs, and bilingual storyboard sheets with post-composited HUDs. |
| [`studio/index.html`](studio/index.html) | Browser and OBS Browser Source HUD studio supporting sample plates, custom videos, and `#00FF00` green-screen mode. |

Reference guides: [Camera rigs and optics](references/camera-rigs-and-optics.md) · [Style adapters matrix](references/style-adapters-matrix.md) · [Plot-to-livestream beats](references/plot-to-livestream-beats.md) · [Platform UI REA ledger](references/platform-ui-rea-ledger.md) · [Model prompt playbook](references/model-prompt-playbook.md) · [Drift fixes](references/rescue-and-anti-drift.md) · [8 story templates](references/viral-livestream-archetypes.md)

Local verification:

```bash
npm run validate && npm run test:discovery && npm test
```

</details>

## Languages

Agent replies and CLI `--lang` output support `en`, `zh`, `zh-tw`, `ja`, `ko`, `es`, `fr`, `de`, `pt`, and `ru`.

**English** · [简体中文](README.zh-CN.md) · [繁體中文](docs/i18n/README.zh-TW.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Português](docs/i18n/README.pt-BR.md) · [Русский](docs/i18n/README.ru.md)

[MIT License](LICENSE). Independent open-source Agent Skill using clean-room UI reconstructions and original or open-source-inspired mascot geometry; unaffiliated with Duolingo, ByteDance, Kuaishou, Meta, X Corp., or Roblox Corporation.

## Related projects

More AI video and Agent Skill projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video): 9:16 Roblox R6/R15 blocky-avatar short-video Agent Skill and local 3D renderer.
- [lego-style-video](https://github.com/yuzhang-zhong/lego-style-video): 9:16 LEGO-style brickfilm stop-motion short-video Agent Skill and local 3D previewer.
- [minecraft-style-video](https://github.com/yuzhang-zhong/minecraft-style-video): 9:16 Minecraft voxel short-video Agent Skill and pixel-locked 3D animatic CLI.
- [skill-onboarding](https://github.com/yuzhang-zhong/skill-onboarding): Post-install read-only Agent Skill probe that builds a one-page cheat sheet of hidden commands and prompts.
- [API-Guard](https://github.com/yuzhang-zhong/API-Guard): Zero-dependency OS keychain API key vault CLI and Skill to keep `.env` secrets away from coding agents.
