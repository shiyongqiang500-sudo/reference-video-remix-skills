---
name: ref-video-module-autopsy
description: 参考视频逐镜头拆解与模块库构建。把本地视频、上传附件、链接、截图、字幕或逐字稿拆成带时间码、功能、构图、动态、字体、配色、声音、证据帧和置信度的可组合模块，禁止照搬原表达。
---

# 参考视频逐镜头拆解

目标是把参考视频从“看起来不错”拆成可验证、可组合、可重构的模块库，让下游能够换主题、换素材、换结构后重新构建，而不是描一遍原片。

## 一、输入与降级

接受本地视频、上传附件、可访问链接、关键帧拼图、截图、录屏、字幕、SRT/VTT 或逐字稿。优先使用运行时视频工具；具备 shell 时可用 ffprobe/ffmpeg；平台或权限受限时使用已有帧和字幕做降级拆解。任何限制必须写入 `evidence_limits`，不得假装已看完整片。

参考命令：

```bash
ffprobe -v error -print_format json -show_format -show_streams input.mp4
ffmpeg -hide_banner -i input.mp4 -vf "select='gt(scene,0.30)',showinfo" -f null -
ffmpeg -i input.mp4 -vf "fps=1,scale=480:-1,tile=4x4:padding=4:margin=4" -frames:v 1 contact_sheet.jpg
```

切点检测失败时，每 0.5–1.5 秒抽帧并人工看关键帧确认；不要只信 `scene` 阈值。

## 二、拆解步骤

1. **记源事实**：标题、平台、链接、时长、分辨率、帧率、画面比例、音轨、字幕、提供者、提取方式、限制。
2. **定镜头边界**：用场景检测 + 时间点抽查确认切点；每个镜头记起止秒、时长、关键帧证据。无法确认时标为推断。
3. **拆镜头功能**：先写“这个镜头在干什么”，再写“长什么样”。使用钩子、建立、证据、对比、升级、转折、揭示、总结、行动号召等功能名。
4. **拆视觉语法**：景别、构图骨架、主体与负空间、摄像机运动、转场、光感材质、配色、字号层级、对齐、装饰、网格、噪点、粒子、图表或 UI 密度。
5. **拆动态语法**：入场、持续、强调、退场；缓动和节奏；文字是滚动、递增、数位翻滚、打字机、乱码收敛、逐字错开还是刷新；数字和标签是否随时间变化。
6. **拆声音语法**：人声、音乐、音效、静音点；节拍和切点关系。不能测 BPM、响度或音轨内容时写“未测”，不得猜。
7. **抽象成模块**：把镜头表达抽象成可迁移规则，例如“开场 0.8 秒内用超大主数字抢占中心，再分层展开证据条”，而不是“蓝色玻璃卡片”。
8. **写原创边界**：逐条列出可借的结构规律和必须替换的受保护表达。

## 三、模块分类

每个模块必须归入至少一个类型：

- `structure`：段落顺序与叙事骨架。
- `rhythm`：切点密度、时长分配、快慢对比。
- `composition`：构图骨架、主体位置、层次与留白。
- `hero`：大主体或核心视觉奇观。
- `data_ui`：数据面板、图表、仪表盘、标签、列表。
- `typography`：字体气质、字号层级、排版与字动效。
- `motion`：运动方式、缓动、粒子、变形、景深变化。
- `transition`：切、推、拉、遮罩、溶解、形态转场。
- `lighting_material`：光带、玻璃、金属、反射、网格、噪点。
- `color`：主色、辅色、撞色、对比与情绪。
- `audio`：音乐结构、音效点和静音。
- `framing`：画幅、安全区、镜头语言。

## 四、标注口径

- `measured`：直接来自 ffprobe、可见帧或明确字幕，可复核。
- `inferred`：从多帧或上下文合理推断，必须写推断依据。
- `unknown`：证据不足，写清缺什么，不得硬填。
- 每个镜头、模块都要有 `confidence`（0–1）和 `evidence_frames` 或 `evidence_note`。
- 功能名要具体：写“用数字翻涌证明增长速度”，不写“很有科技感”。

## 五、必须输出

### VIDEO_BREAKDOWN.md

包含：

1. 来源事实与证据限制。
2. 一句话总判断。
3. 分段结构表：段落、时间码、任务、情绪变化。
4. 镜头级拉片表：镜号、时间码、时长、画面、功能、构图、动态、字体、色彩材质、声音、可复用规则、必须替换、置信度。
5. 模块库摘要：模块 ID、类型、功能、可迁移规则、限制。
6. 节奏与声音观察。
7. 原创边界清单。
8. 未验证项与缺口。

### module_library.json

顶层至少包含：

```json
{
  "schema_version": "1.0",
  "source": {},
  "analysis_summary": "",
  "media": {},
  "evidence_limits": [],
  "structure_segments": [],
  "shots": [],
  "modules": [],
  "originality_guardrails": [],
  "gaps": []
}
```

每个镜头至少包含：

`shot_id`、`start_sec`、`end_sec`、`duration_sec`、`evidence_frames`、`what_happens`、`shot_size`、`composition`、`hero_element`、`camera_motion`、`transition_out`、`typography`、`color_light_material`、`motion_graphics`、`audio`、`narrative_function`、`emotional_function`、`rhythm_role`、`reusable_rule`、`must_replace`、`confidence`、`evidence_status`。

每个模块至少包含：

`module_id`、`module_type`、`source_shots`、`function`、`visual_form`、`motion_behavior`、`typography_behavior`、`color_material`、`audio_behavior`、`reusable_rule`、`must_replace`、`transplantable_to`、`constraints`、`confidence`、`evidence_status`。

## 六、禁止与质量线

1. 禁止照搬原片镜头序列、原话文案、Logo、角色、水印、品牌识别和独特表情包。
2. 禁止只写“高级、科技感、电影感、节奏快”这类空话，必须给可执行结构。
3. 禁止把不确定的字体名、BPM、响度、数据或来源写成实测。
4. 所有可见文字和数字都要记录其动态机制；发现静态死字或死数字时，在 `must_replace` 中标明“改为动态机制”。
5. 镜头覆盖必须连续，无无证据空档；模块库不能为空；证据帧或证据说明必须可追溯。
