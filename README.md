<!-- 文件：README.md｜日期：2026-12-16｜来源：原创技能包整理｜状态：发布版 -->

# Reference Video Remix Skills

一套用于参考视频逐镜头拆解、模块提炼、创意重组与交付验收的 Agent Skills。适用于任何支持 `SKILL.md` 的技能运行环境。

核心目标不是“模仿某条视频”，而是把参考视频拆成可验证、可组合的模块，再围绕新主题进行原创搭配、分镜设计与质量验收。

## 技能包

| Skill | 作用 | 典型触发 |
| --- | --- | --- |
| `ref-remix-master` | 总控入口：意图判断、阶段路由、防止空转扣稿、交付闭环 | 提供参考视频，要求拆解、重组、多版方案或构建 |
| `ref-video-module-autopsy` | 逐镜头拆解并生成模块库 | 拉片、镜头分析、模块提炼、证据帧标注 |
| `remix-module-architect` | 原创重组、构图家族、差异化矩阵、分镜与构建单 | 基于模块库设计多版方案、做创意搭配、写构建规格 |
| `remix-delivery-gate` | 交付前八道门验收与返工清单 | 检查硬条件、原创边界、去重、动态文字和交付证据 |

## 工作流

1. `ref-remix-master` 接收任务并判断是诊断、拆解、重组还是构建。
2. `ref-video-module-autopsy` 输出 `VIDEO_BREAKDOWN.md` 与 `module_library.json`。
3. `remix-module-architect` 输出 `REMIX_BLUEPRINT.md`、`STORYBOARD.md` 与 `BUILD_PROMPT.md`。
4. 视觉类任务先交关键帧拼图和低码率预览，确认后再做全片。
5. `remix-delivery-gate` 输出 `QA_REPORT.md`，按 P0/P1/P2 只返工失败项。

## 安装

把 `skills/` 下的 4 个目录复制到你的 Agent 技能目录中，保持目录名和 `SKILL.md` 内的 `name` 一致：

```text
skills/
├── ref-remix-master/SKILL.md
├── ref-video-module-autopsy/SKILL.md
├── remix-module-architect/SKILL.md
└── remix-delivery-gate/SKILL.md
```

如果平台只扫描单层技能目录，请直接复制 4 个技能目录。优先确认运行环境支持 YAML frontmatter 中的 `name` 与 `description` 字段。

## 使用示例

```text
用 ref-remix-master 拆解这条参考视频，先给我模块库和 3 个差异化方案。
```

```text
按 remix-module-architect 的方案 2 写分镜和构建提示，先出 6 张关键帧拼图与 10 秒预览。
```

```text
用 remix-delivery-gate 检查这版是否满足硬条件、原创边界和动态文字要求。
```

## 设计原则

- **参考只取一半**：任一方案对单一参考的直接表面借用不超过 50%，其余来自跨参考组合、通用方法论和原创创意。
- **功能优先于样子**：先说明镜头和模块承担什么表达任务，再描述视觉形式。
- **证据可追溯**：实测、推断、未知分开标注，不编造时长、帧率、BPM、数据或来源。
- **画面没有死数死字**：可见文字与数字必须有动态机制或刷新逻辑。
- **多版必须可核算**：通过八维去重台账证明方案之间存在实质差异，禁止只换色、换字或镜像冒充新版。
- **交付必须可验收**：每个通过结论都要有文件、命令、回读或可见帧作为证据。

## 原创与版权边界

这些技能只帮助分析结构、节奏、功能和视觉语法。使用者应自行确保拥有参考素材与生成素材的合法使用权，不得照搬原视频的画面、音频、文案、Logo、角色、水印、品牌识别或独特镜头序列。涉及真实数据时必须标明来源，演示数据必须明确标注。

## 许可

本项目采用 [MIT License](LICENSE)。
