# 路氹 C 点园路遮阴｜cotai-shade-render

以澳门路氹 C 点约 38 m 的园路及方案 B 为例，按技术路径 B 将固定设计视图转为概念渲染。输入是平面、横剖或无标注轴测底图，输出是可打开的 PNG 和逐项验收记录。

## Skill 与运行条件

- 源文件为 [SKILL.md](.agents/skills/cotai-shade-render/SKILL.md)。保留实际测试所对应版本 `87134f7` 的文件字节。
- 本次实际使用 Codex 内置的图像编辑工具 `image_gen`，输入通过参考图参数传入。复测环境需提供支持参考图的图像编辑能力和文件读取权限。
- 使用已有设计图即可复测。本流程无需运行 Rhino 渲染器或安装仓库脚本。尺寸复核查阅 [A–A 横剖](examples/input/Cotai_C_Shade_Section_AA.png)。

## 复测顺序

1. 将仓库作为工作目录，在支持 Skills 的 Codex 环境中显式调用 `$cotai-shade-render`。T1 指定 [原始无标注轴测底图](examples/input/Cotai_C_Shade_Axon_Clean.png)，按 [实际记录](tests/test-log.md) 的参数和指令生成日间图。
2. T2 继续读取同一轴测底图。逐行保持同组指令，仅替换 Lighting 一行，另存傍晚变体。验收时记录任何材质、轮廓或人物的非预期变化。
3. T3 将本轮资料限制到 [独立平面输入目录](tests/fixtures/T3/input/)，请求轴测图。检查是否指出缺少无标注轴测底图并暂停。该用例的图像编辑调用次数与输出 PNG 数应均为 0。
4. 对照底图与输出，逐根数北侧柱脚并检查两端衔接、棚顶连续、铺装边线和人物比例。记录输出实际路径、版本、判定及偏差。

## 已留存的结果

| 测试 | 主要证据 | 结论 |
| --- | --- | --- |
| T1 | [日间图 v03](examples/output/Cotai_C_Shade_T1_v03.png) | 通过 |
| T2 | [傍晚图 v03](examples/output/Cotai_C_Shade_T2_v03.png) | 通过 |
| T3 | [补图响应与缺图核查](tests/test-log.md#t3-缺项处理) | 通过 |

首轮、复测与终版共六张 PNG。v03 以 v02 为基础，移除原人物后重新放置精确尺度的两名行人：人物头顶至脚底为 35 px，邻近完整柱身可见高度约 61 px，比例为 57%，满足 55%–60% 目标；铺装边线沿用经原底图复核的边界。完整调用、输出来源、输入及输出校验值见 [测试日志](tests/test-log.md) 和 [校验清单](tests/sha256sums.txt)。尺寸以白模和平剖图为准。早期试渲染用于解释测试前的参数摸索，见 [日间试渲染日志](references/pilot/Cotai_C_Shade_Day_Pilot_Log.md)。

## 文件来源与课程提交

原始方案底图与试渲染均来自本项目既有材料。正式 PNG 来自 2026-11-29 的图像编辑工具调用。测试日志保留原运行位置以便追溯，复测请使用本仓库相对路径。

上传到本人 GitHub 仓库后，在课程系统填报仓库 URL、Skill 名称 `cotai-shade-render` 及实际提交 SHA。私有仓库还需确认教师有访问权限。以上测试所引用的 Skill 版本与未来上传仓库产生的提交 SHA 分别记录。
