<!-- lang: zh-en | rig: desktop-webcam | style: duolingo-mascot -->
# 直播视角机位与画风设定卡 / Livestream POV Rig & Style DNA Card

| Dimension / 维度 | Locked Specification / 锁定参数 |
| --- | --- |
| **Host / 主播** | `LingoOwl` |
| **Camera Rig / 直播机位** | `desktop-webcam` — 桌面固定广角摄像头 / 环形灯主播机位 (Monitor-Top / Desk Ring-Light Webcam Rig) |
| **Visual Style / 画风适配包** | `duolingo-mascot` — 多邻国风圆润几何萌宠 / 扁平 3D 角色直播画风 (Duolingo-Inspired Rounded Geometric Mascot & Bold Cast Style) |
| **Optics & Mount / 镜头与架设** | 24mm–28mm广角桌面摄像头光学，显示器顶端5°–8°微俯拍，f/4.5清晰房间景深（不虚化死背景）<br>24mm–28mm webcam optics, 5–8° slight downward monitor-top angle, deep f/4.5 room focus |
| **Shake & Physics / 物理运动反馈** | 显示器/桌面支架刚性锁死，零推拉摇移，仅在拍桌瞬间产生真实高频桌面微震 |
| **4th-Wall Eye-Line / 眼神互动轴** | 在0°直视主摄像头对视与15°偏轴扫视副屏弹幕之间自然切换 |
| **Microphone Lock / 麦克风方位锁** | `boom-left` — 哑光黑悬臂电容麦克风配防喷棉从画面左下角伸入（全片跨镜头严格锁死左侧，严禁左右乱跳） |
| **Lighting / 直播补光方案** | `warm-desk-lamp` — 3000K暖黄台灯光晕搭配6500K显示器冷蓝屏幕光洒在键盘与手部，静谧深夜陪伴直播氛围 |
| **Style Invariants / 画风防崩几何锁** | 原创圆润几何角色，剪影清楚，低饱和哑光软陶质感；眼睛和眼皮贴合面部，小幅表情也能看清。拿起道具时，翅膀或圆手要托住它。竖屏内让脸和主要道具各有位置，互不遮挡<br>original rounded geometric character with a clear silhouette, a muted matte-clay palette, eyes and lids integrated into the face, and small readable expressions; wings or mitten hands visibly support any lifted prop. Keep the face and the key prop in separate parts of the vertical frame |
| **HUD Strategy / 弹幕UI分层策略** | `clean-post-hud` — 在可灵/即梦/Sora/万相中生成100%无UI文字的纯净底片（严禁AI直出弹幕防乱码），再通过 `render_preview.mjs` 或剪辑软件无损叠加高清 LIVE 角标、在线人数、滚动弹幕与PK条。 |
| **Track Compositing / 分轨合成规范** | 单轨纯净底片原则：先生成无任何文字涂层的纯净镜头画面，后置叠加高清直播间角标与滚动弹幕。 |

## 三态首帧锚定提示词 / 3-State Setup Anchor Prompts

### English Setup Sheet Prompt (Midjourney / Flux / Sora / GPT-4o Image)

```text
9:16 Livestream Setup Reference Sheet (3-panel consistency anchor for host "LingoOwl"): Panel 1 [0° Primary Live Frame]: 24mm–28mm webcam optics, 5–8° slight downward monitor-top angle, deep f/4.5 room focus, original rounded geometric character with a clear silhouette, a muted matte-clay palette, eyes and lids integrated into the face, and small readable expressions; wings or mitten hands visibly support any lifted prop. Keep the face and the key prop in separate parts of the vertical frame, matte-black condenser boom microphone arm entering cleanly from the lower-left edge with foam pop filter (locked to screen-left across all shots), warm 3000K architectural desk lamp pool paired with cool 6500K monitor screen glow across keyboard and hands, quiet cozy late-night room atmosphere, direct eye-contact into the lens as if greeting live chat; Panel 2 [15° Chat-Read Glance]: exact same room, outfit, and mic position, eyes flicked 15 degrees off-axis reading a glowing secondary chat monitor with subtle smile; Panel 3 [Rig & Optical Side Diagram]: clean side-view showing camera mount distance, ring-light placement, and room background props. Clean raw camera feed, zero burned-in UI text, zero platform watermarks.
```

### 中文首帧直播间参考卡提示词 (即梦 / 可灵 / 通义万相)

```text
9:16 直播间跨镜头一致性三态锚定参考卡（主播「LingoOwl」）：左格【0°主镜头直视态】：24mm–28mm广角桌面摄像头光学，显示器顶端5°–8°微俯拍，f/4.5清晰房间景深（不虚化死背景），原创圆润几何角色，剪影清楚，低饱和哑光软陶质感；眼睛和眼皮贴合面部，小幅表情也能看清。拿起道具时，翅膀或圆手要托住它。竖屏内让脸和主要道具各有位置，互不遮挡，哑光黑悬臂电容麦克风配防喷棉从画面左下角伸入（全片跨镜头严格锁死左侧，严禁左右乱跳），3000K暖黄台灯光晕搭配6500K显示器冷蓝屏幕光洒在键盘与手部，静谧深夜陪伴直播氛围，眼神0°直视镜头向直播间观众打招呼；中格【15°偏轴读弹幕态】：完全相同的房间陈设、穿搭与麦克风左右位置，视线偏转15°扫向副屏弹幕并露出实时反应；右格【机位与补光侧视锚点】：清晰交代摄像头架设距离、环形灯/霓虹光源方位与背景固定摆件。画面保持100%纯净无UI文字底片，零平台水印、零乱码弹幕。
```

## 负向防跑偏词 / Negative Prompts

- **EN Negative**: `uncanny valley mannequin face, plastic highlights, bulging plastic eyes, floating eyebrows, unsupported props, realistic human pores, sharp realistic bird feathers/talons, official trademarked brand wordmarks, burned-in gibberish UI text, floating omniscient crane camera, detached movie scene ignoring the lens, garbled AI-generated chat text, fake TikTok/Douyin/Twitch logo watermarks, microphone switching sides`
- **ZH Negative**: `恐怖谷假人脸，塑料反光，突出的塑料眼球，悬空眉毛，道具脱手悬浮，写实毛孔，写实尖锐鸟喙利爪，官方品牌字标，画面内烘死的乱码弹幕UI，上帝视角电影摇臂空镜，角色无视镜头演戏，AI直出乱码弹幕文字，虚假平台Logo水印，麦克风跨镜头左右跳位`
