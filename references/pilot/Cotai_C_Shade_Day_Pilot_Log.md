# 路氹 C 点园路遮阴日间试渲染记录

## 输入与出图

| 项目 | 实际记录 |
|---|---|
| 日期 | 2026-11-29 |
| 技术路径 | B，基于既有轴测 PNG 的图像编辑 |
| 输入底图 | `output/Cotai_C_Shade_Axon_Clean.png`，3200 × 1800，方案 B 无标注轴测白模 |
| 实际工具 | ChatGPT 内置图像编辑（`image_gen`），每次传入一张引用图，透明背景选项为 `false` |
| 选定输出 | `output/Cotai_C_Shade_Day_Pilot.png`，1672 × 941，PNG |
| 输出绝对路径 | `/workspace/scratch/caa93d01dcd5/output/Cotai_C_Shade_Day_Pilot.png` |

## 本轮要求

> 采用技术路径 B，用 `Cotai_C_Shade_Axon_Clean.png` 做一次日间景观试渲染。保持原轴测视角、连续顶棚、北侧单排 8 根柱和步道两端衔接。顶棚用浅暖灰金属，立柱用深灰钢，步道用浅灰铺装，加入两名步行者作为尺度参考，尽量让柱位清楚可数。请实际出图并另存 PNG，同时记录输入图、实际使用的工具、完整指令、输出路径和核对结果。

## 实际执行

| 轮次 | 引用图 | 实际结果 |
|---|---|---|
| 01 日间材质试出图 | 原轴测底图 | 生成日间效果。连续棚盖、八柱和两端铺装可辨。行人相对柱高偏大。 |
| 02 人物尺度修正 | 01 输出 | 两名行人缩小，脚点仍落在两端铺装上，八根柱均可见。选作交付版。 |
| 03 尺度复试 | 02 输出 | 再要求缩小行人，目视未见进一步明显缩小。选用 02。 |

## 选定图核对

| 核对项 | 判断 | 观察 |
|---|---|---|
| 轴测视角与取景 | 通过 | 遮阴廊由画面左上向右下延伸，底座四边和两端均入画。相对投影与原图基本一致。 |
| 连续顶棚 | 通过 | 薄金属棚盖保持为连续一带，分缝可见。 |
| 北侧单排柱 | 通过 | 从画面左至右逐根点数，共 8 根深灰钢柱。柱脚与柱身可辨，行人未遮挡柱位。 |
| 步道衔接 | 通过 | 浅灰铺装从棚下延伸至两端，步行带连续。局部铺装边缘随生成式编辑略有变化。 |
| 材质与光照 | 通过 | 浅暖灰金属棚面、深灰钢柱、浅灰铺装均可辨，阴影方向一致。 |
| 行人数量与落地 | 通过 | 两名步行者分别位于棚外两端，脚部接触铺装，人物与柱位分开。 |
| 行人精确比例 | 部分达到 | 相较首版已缩小。画面上人物约为邻近柱身可见高度的七至八成，仍略高于指令中的目标比例。 |

本轮结果用于材质、日照与使用尺度表达。步道宽度、柱脚净距与构件尺寸以 STEP 白模和带尺寸剖面为准。

## 完整工具指令

### 01 日间材质试出图

引用图 `Cotai_C_Shade_Axon_Clean.png`。

```text
Use case: precise-object-edit, architectural white-model to materials render.
Image 1, Cotai_C_Shade_Axon_Clean.png, is the sole edit target and the fixed geometry and camera reference. Make one polished daylight landscape visualization by rendering the supplied image in place. Match the original wide 16:9 orthographic axonometric view, its exact yaw, pitch, object scale, position, wide white studio surround and full base perimeter. The long canopy and path run from upper left to lower right. Keep the slender, flat, continuous canopy, both eaves and both end cuts, existing subtle bends, height, thickness and original panel seams. Keep the existing straight-through walkway and its extended connections beyond the roof at BOTH ends, at their original width and position.
Apply only materials, daylight, low landscape surface treatment and two walkers. Finish the roof in LIGHT WARM GREY satin metal, with fine subdued existing joints. Finish the existing columns in deep graphite-grey painted steel so each silhouette is legible against the paving. Finish the existing path in light neutral-grey large modular paving, flush and continuous at both end approaches; give the adjacent ground of the existing base a restrained low grass surface, with no tall plants or new geometry. Natural soft clear daylight and believable, restrained shadows. Keep the clean white surround for a crisp architectural landscape model presentation.
CRITICAL COLUMN LOCK: The reference shows exactly EIGHT slender supports, forming a single row on the near (north) eave. Recolor those eight supports in place, one for one; preserve spacing, alignment, junctions and ground contact. Counting left to right, their base centers are approximately 26%, 33%, 40%, 47%, 54%, 61%, 68%, 75% of the full image width. The far eave must remain visually unsupported, as in the source. All eight original column feet and shafts should be clearly visible and separate. Use lighting that does not make extra vertical bars.
Add exactly two realistically scaled adult pedestrians, both on the paving, both walking, one on the left exposed path approach and the other on the right exposed path approach beyond the roof so neither overlaps any of the 8 columns. Their height is approximately 55–60% of the canopy clearance. Contemporary understated clothing. Preserve the ground plane, slab edge and full composition. No structural additions, second row of columns, rails, benches, trees, signage, captions, typography or watermarks.
```

### 02 人物尺度修正

引用图为 01 的实际输出。

```text
Use case: precise-object-edit, local scale correction only.
Image 1 is the daylight Cotai shelter render to edit in place. Keep the fixed orthographic 16:9 frame, camera and exact background and model perimeter. Preserve the thin continuous warm-grey metal roof and original seams, the row of exactly EIGHT dark grey columns on the near/north side, all eight post foot locations and visible shafts, the light grey paved path continuing beyond BOTH ends, the lawn, and the existing sunlight direction. From left to right the posts are at roughly 26%, 33%, 40%, 47%, 54%, 61%, 68%, 75% of frame width. Keep them all visible and distinct.
Edit ONLY the two pedestrians and their small cast shadows. The existing people look far too big for the model scale. Replace each at its current foot location with the same kind of naturally walking adult depiction strictly HALF as tall on the image, 34–37 pixels tall in a 1672×941 frame, about 3.7% of the total canvas height, and scale the width of each figure proportionately. The image-space height of each complete body should be about 55–60% of the clear shaft height of the adjacent support column. One walker remains on the left open approach and one on the right open approach, outside the roof span. Feet contact the paving and neither person obscures any post. Adjust their shadows to match the smaller people. Keep the rest of the image materially and geometrically identical to this input. No added people, objects, signs, captions, lettering or watermarks.
```

### 03 尺度复试

引用图为 02 的实际输出。

```text
Surgical image edit of Image 1, the already rendered 16:9 fixed axonometric landscape model. Adjust just the two existing walking figures. Make both figures visibly 25–30 percent shorter and narrower than they are now, growing upwards from the exact same feet positions; use miniature 1.6–1.7 m adults in relation to the canopy clearance, with their complete visible height around 35 pixels out of the 941-pixel canvas, or a little over half the visible height of the nearest dark post. One figure at each end of the path and two people total. Scale each person's shadow down accordingly. Keep the surrounding image and existing fixed camera and crop as precisely as possible, especially all EIGHT individually visible graphite-gray columns in ONE row on the near north eave, the unbroken warm-grey flat metal canopy, all light-grey paving edges and both walk connections, grassy model base and white outside background. Retain the same atmosphere, no captions and no other changes.
```

