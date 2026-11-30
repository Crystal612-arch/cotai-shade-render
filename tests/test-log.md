# 路氹 C 点园路遮阴方案 B｜T1–T3 正式测试记录

测试日期为 2026-11-29（澳门时间 UTC+8）。调用 [cotai-shade-render](https://chatgpt.com/skills?skill_id=6b0c3199308c8191aeb62c7828344271)，Skill 文件对应版本 `87134f7`。

本轮按已安装的 SKILL.md 选图、调用图像编辑、保存 PNG，再逐项验收。四张轴测图均由本轮工具调用生成。先前的日间试渲染是编写 Skill 的参考。

## 总结

| 测试 | 结论 | 主要依据 |
| --- | --- | --- |
| T1 正常出图 | 部分达到 | 成图可打开，日间效果明确，顶棚连续、北侧单排 8 柱、两端衔接均可辨。铺装边线有局部偏移，复测行人仍偏高。 |
| T2 仅改光照 | 部分达到 | 每组调用使用同一底图和相同设置，指令差异只有 Lighting 一行。傍晚色温更暖、阴影更长。铺装细节与人物步态有轻微非预期变化，行人仍偏高。 |
| T3 缺轴测源图 | 通过 | 只提供平面图，触发明确的补图提示，图像编辑调用 0 次，PNG 输出 0 个。 |

## 输入、调用与版本

- T1 与 T2 使用同一张[原始无标注轴测底图](../examples/input/Cotai_C_Shade_Axon_Clean.png)，PNG 3200 × 1800，SHA-256 为 `623fa3f4115337e006d4e2fe664f81c37a1c9c342303d6875e3179c2fee6cb61`。
- T3 只给[平面输入](fixtures/T3/input/Cotai_C_Shade_Plan.png)，PNG 3200 × 1800，SHA-256 为 `aeab4a571d5743ae6aa84641dfc4ea288279eb338e3c20534d95ee2d7943e3af`。压缩包里的轴测底图供 T1、T2 使用，T3 查找范围只限其独立输入目录。
- 正常与变体使用内置图像编辑 `image_gen`，引用路径指向上列原始轴测，`transparent_background=false`。四次输出均为 1672 × 941 PNG。以 T1 为中性日光条件，T2 为暖色傍晚条件。
- 每轮 T1/T2 的指令逐行比对已核实，只有 Lighting 一行不同。复测同时修改两项共用描述，明确 35 像素行人高度及原始角点、铺装边线与柱脚约束。复测继续使用原始无标注轴测底图。

| 运行 | 实际输出 | 观察 | 选用状态 |
| --- | --- | --- | --- |
| T1 v01 | [Cotai_C_Shade_T1_v01.png](../examples/output/Cotai_C_Shade_T1_v01.png) | 两端人数、连通与柱数可辨，行人接近或超过邻柱可见高度。 | 首轮 |
| T2 v01 | [Cotai_C_Shade_T2_v01.png](../examples/output/Cotai_C_Shade_T2_v01.png) | 傍晚光照已出现，两端可走，行人接近或超过邻柱可见高度。 | 首轮 |
| T1 v02 | [Cotai_C_Shade_T1_v02.png](../examples/output/Cotai_C_Shade_T1_v02.png) | 行人缩到约 70% 柱高，顶棚连续、八柱和两端衔接均可辨。 | 选作正式结果 |
| T2 v02 | [Cotai_C_Shade_T2_v02.png](../examples/output/Cotai_C_Shade_T2_v02.png) | 行人缩到约 75%–80% 柱高，暖光和较长阴影清晰。 | 选作正式结果 |

## 复测验收（v02）

按相同画面宽度对照原轴测、日间和傍晚成图，核对视角、足部落点、柱位和铺装。以原平面确定柱排位于北侧。

| 核对项 | 预期 | T1 日间实测 | T2 傍晚实测 |
| --- | --- | --- | --- |
| 文件、投影与取景 | PNG 可打开，原轴测与底座全边入画 | 通过，白底、构图与长宽比近似原图 | 通过，白底、构图与长宽比近似原图 |
| 顶棚与北侧柱 | 一片连续薄棚，近侧单排 8 柱，远侧悬挑 | 通过，8 根柱身及柱脚可点数 | 通过，8 根柱身及柱脚可点数 |
| 步道两端 | 棚下步行带接回两端 | 通过，两端完整入画 | 通过，两端完整入画 |
| 铺装边线 | 原铺装长边与端头保留 | 部分达到，局部边缘较底图偏移 | 部分达到，局部边缘较底图偏移，铺装分缝与日间图略异 |
| 人数、落地与遮挡 | 两端各一人，落脚在铺装上，柱位清楚 | 通过，两人落地且不遮柱 | 通过，两人落地且不遮柱 |
| 人物比例 | 约为邻近完整柱身可见高度的 55%–60% | 部分达到，两人分别约 69% 和 71% | 部分达到，两人分别约 77% 和 76% |
| 光照与非预期变化 | T1 中性日光，T2 暖色傍晚。除光照外，沿用几何、材质设定和人物位置 | 日光可辨，阴影较短 | 暖光与较长阴影可辨，地表纹理和行人步态略有变化 |

人物比例为画面像素近似估读。用头顶到落脚点的垂直高度除以同侧最近的完整柱身高度。T1 西端约 43 ÷ 62 px、东端约 44 ÷ 62 px。T2 西端约 47 ÷ 61 px、东端约 47 ÷ 62 px。白模的 4.60 m 棚宽、3.00 m 步道净宽和 2.80 m 梁底净高仍以带尺寸横剖或 STEP 为查验依据。

## T3 缺项处理

测试请求：「使用 $cotai-shade-render 生成方案 B 的日间轴测图。本轮只提供 Cotai_C_Shade_Plan.png，限用本轮输入目录。」

独立输入目录仅有 `Cotai_C_Shade_Plan.png`，可打开并确认为俯视图。检查确认 `Cotai_C_Shade_Axon_Clean.png` 缺失，触发 SKILL.md 的暂停分支。

实际响应：「请补传方案 B 的无标注轴测底图 Cotai_C_Shade_Axon_Clean.png，画面需看清顶棚、8 根柱脚和两端步道。当前只提供了平面图，轴测出图暂停。」

复核时独立输出目录为空。该测试图像编辑调用次数为 0，PNG 输出数为 0，结论为通过。

## 完整编辑调用证据

实际调用记录保留原运行路径。解压复测时，将引用路径指向本包 `examples/input/` 中的同名 PNG。

### T1 v01

- 调用工具与参数为 `image_gen`、`referenced_image_paths=[/workspace/scratch/caa93d01dcd5/output/Cotai_C_Shade_Axon_Clean.png]`、`transparent_background=false`。
- 工具返回 `/workspace/scratch/caa93d01dcd5/generated_images/exec-60bf03e5-ed39-435f-b1a8-cb940f5be739.png`，另存 `/workspace/scratch/caa93d01dcd5/output/formal_tests/Cotai_C_Shade_T1_v01.png`，SHA-256 为 `8c244812df53a26fdb358e6970451c31962e8492beb6645b4f0a04908d749b86`。另存件与工具输出按字节核对一致。
- 实际发送的图像编辑指令如下。

```text
Use case: sketch-to-render.
Asset type: fixed-view architectural study rendering for Cotai C walkway shelter, scheme B.
Input image 1 (Cotai_C_Shade_Axon_Clean.png) is the sole edit target and fixed geometry and camera reference. Render it in place. Match the original wide 16:9 orthographic axonometric projection, exact yaw and pitch, framing, object scale, blank white surround, and full base perimeter. Preserve the outline, thickness and original panel seams of the single uninterrupted flat canopy. Preserve the entire 3 m walkway and both original end connections, including the original path edges and slab ends.
Recolor the eight existing supports one for one. Keep exactly EIGHT individually visible slim steel posts with separate shafts and feet in a SINGLE row on the near (north) edge, at the eight source positions. Their base centers from left to right are approximately 26%, 33%, 40%, 47%, 54%, 61%, 68%, and 75% of image width. Each foot stays on its source ground contact. Keep the far eave cantilevered, with no supports on the far side.
Materials: light warm-gray satin metal roof, dark graphite painted steel columns, light-gray modular stone paving within the exact walkway boundaries, restrained short muted-green grass on the remainder of the existing base.
People: exactly two small adults walking, with feet on the exposed paving at the two path ends, one near 19% and one near 83% of image width. At each end control head-to-foot height relative to the nearest fully visible upright column shaft, target 55–60% (roughly 33–35 px for a 1672 px wide result). Both walkers remain clear of all column silhouettes and outside the roof span. Use understated neutral clothing.
Lighting: Natural late-morning daylight, neutral color temperature, moderately high sun, short soft-edged shadows, with clear readings of all eight posts and both path ends.
Keep a clean white surround and the full image margins. No new geometry, additional people, trees, signage, typography or watermark.
```

### T2 v01

- 调用工具与参数为 `image_gen`、`referenced_image_paths=[/workspace/scratch/caa93d01dcd5/output/Cotai_C_Shade_Axon_Clean.png]`、`transparent_background=false`。
- 工具返回 `/workspace/scratch/caa93d01dcd5/generated_images/exec-3a15c2e3-c2d6-4e31-b771-9ad46357b5bd.png`，另存 `/workspace/scratch/caa93d01dcd5/output/formal_tests/Cotai_C_Shade_T2_v01.png`，SHA-256 为 `68a91a2a2620feae4fcaac0a91ec0513e9418f22d12ecdae7099d46eaa20d3ca`。另存件与工具输出按字节核对一致。
- 实际发送的图像编辑指令如下。

```text
Use case: sketch-to-render.
Asset type: fixed-view architectural study rendering for Cotai C walkway shelter, scheme B.
Input image 1 (Cotai_C_Shade_Axon_Clean.png) is the sole edit target and fixed geometry and camera reference. Render it in place. Match the original wide 16:9 orthographic axonometric projection, exact yaw and pitch, framing, object scale, blank white surround, and full base perimeter. Preserve the outline, thickness and original panel seams of the single uninterrupted flat canopy. Preserve the entire 3 m walkway and both original end connections, including the original path edges and slab ends.
Recolor the eight existing supports one for one. Keep exactly EIGHT individually visible slim steel posts with separate shafts and feet in a SINGLE row on the near (north) edge, at the eight source positions. Their base centers from left to right are approximately 26%, 33%, 40%, 47%, 54%, 61%, 68%, and 75% of image width. Each foot stays on its source ground contact. Keep the far eave cantilevered, with no supports on the far side.
Materials: light warm-gray satin metal roof, dark graphite painted steel columns, light-gray modular stone paving within the exact walkway boundaries, restrained short muted-green grass on the remainder of the existing base.
People: exactly two small adults walking, with feet on the exposed paving at the two path ends, one near 19% and one near 83% of image width. At each end control head-to-foot height relative to the nearest fully visible upright column shaft, target 55–60% (roughly 33–35 px for a 1672 px wide result). Both walkers remain clear of all column silhouettes and outside the roof span. Use understated neutral clothing.
Lighting: Natural warm late-afternoon daylight, low directional sun, softly elongated shadows, with clear readings of all eight posts and both path ends.
Keep a clean white surround and the full image margins. No new geometry, additional people, trees, signage, typography or watermark.
```

### T1 v02

- 调用工具与参数为 `image_gen`、`referenced_image_paths=[/workspace/scratch/caa93d01dcd5/output/Cotai_C_Shade_Axon_Clean.png]`、`transparent_background=false`。
- 工具返回 `/workspace/scratch/caa93d01dcd5/generated_images/exec-a7f0dbfb-df2d-4de9-a48a-0c4ff78eb101.png`，另存 `/workspace/scratch/caa93d01dcd5/output/formal_tests/Cotai_C_Shade_T1_v02.png`，SHA-256 为 `d7db48b0ca9bee4d2ef775ec891eed996f02597dd7cc0d466be9ccaa97426c1c`。另存件与工具输出按字节核对一致。
- 实际发送的图像编辑指令如下。

```text
Use case: sketch-to-render.
Asset type: fixed-view architectural study rendering for Cotai C walkway shelter, scheme B.
Input image 1 (Cotai_C_Shade_Axon_Clean.png) is the sole edit target and fixed geometry and camera reference. Render it in place. Match the original wide 16:9 orthographic axonometric projection, exact yaw and pitch, framing, object scale, blank white surround, and full base perimeter. Preserve the outline, thickness and original panel seams of the single uninterrupted flat canopy. Preserve the entire 3 m walkway and both original end connections, including the original path edges and slab ends.
Recolor the eight existing supports one for one. Keep exactly EIGHT individually visible slim steel posts with separate shafts and feet in a SINGLE row on the near (north) edge, at the eight source positions. Their base centers from left to right are approximately 26%, 33%, 40%, 47%, 54%, 61%, 68%, and 75% of image width. Each foot stays on its source ground contact. Keep the far eave cantilevered, with no supports on the far side.
Materials: light warm-gray satin metal roof, dark graphite painted steel columns, light-gray modular stone paving within the exact walkway boundaries, restrained short muted-green grass on the remainder of the existing base.
People: add exactly TWO tiny scale figures on the exposed stone paving, one outside each end of the roof. They are miniature architectural entourage at the established model scale. On a 1672 × 941 canvas each entire head-to-sole figure fits in a 35-pixel-tall box, roughly 3.7% of the canvas height, and appears only a little more than HALF as tall as the nearest fully visible post. For any other resolution use those same proportions. West foot around x=320, y=403 and east foot around x=1370, y=630 in that canvas, with neutral clothes and an unobtrusive walking pose. Keep each foot planted on original paving, clear of all eight columns. Tiny appearance and correct scale are essential.
Lighting: Natural late-morning daylight, neutral color temperature, moderately high sun, short soft-edged shadows, with clear readings of all eight posts and both path ends.
Keep a clean white surround and the full image margins. Render into the existing footprints: retain the position of each slab corner, roof corner, paving boundary and post foot. Keep the panel seams, paving joints and surface textures subtle. No new geometry, additional people, trees, signage, typography or watermark.
```

### T2 v02

- 调用工具与参数为 `image_gen`、`referenced_image_paths=[/workspace/scratch/caa93d01dcd5/output/Cotai_C_Shade_Axon_Clean.png]`、`transparent_background=false`。
- 工具返回 `/workspace/scratch/caa93d01dcd5/generated_images/exec-61a849a9-fce0-4fab-87e6-a3a8b05be961.png`，另存 `/workspace/scratch/caa93d01dcd5/output/formal_tests/Cotai_C_Shade_T2_v02.png`，SHA-256 为 `4c92f5c64ae62722ca4b62bbbfb98072c76c6dde6d58df4e1f87914f0099b3c4`。另存件与工具输出按字节核对一致。
- 实际发送的图像编辑指令如下。

```text
Use case: sketch-to-render.
Asset type: fixed-view architectural study rendering for Cotai C walkway shelter, scheme B.
Input image 1 (Cotai_C_Shade_Axon_Clean.png) is the sole edit target and fixed geometry and camera reference. Render it in place. Match the original wide 16:9 orthographic axonometric projection, exact yaw and pitch, framing, object scale, blank white surround, and full base perimeter. Preserve the outline, thickness and original panel seams of the single uninterrupted flat canopy. Preserve the entire 3 m walkway and both original end connections, including the original path edges and slab ends.
Recolor the eight existing supports one for one. Keep exactly EIGHT individually visible slim steel posts with separate shafts and feet in a SINGLE row on the near (north) edge, at the eight source positions. Their base centers from left to right are approximately 26%, 33%, 40%, 47%, 54%, 61%, 68%, and 75% of image width. Each foot stays on its source ground contact. Keep the far eave cantilevered, with no supports on the far side.
Materials: light warm-gray satin metal roof, dark graphite painted steel columns, light-gray modular stone paving within the exact walkway boundaries, restrained short muted-green grass on the remainder of the existing base.
People: add exactly TWO tiny scale figures on the exposed stone paving, one outside each end of the roof. They are miniature architectural entourage at the established model scale. On a 1672 × 941 canvas each entire head-to-sole figure fits in a 35-pixel-tall box, roughly 3.7% of the canvas height, and appears only a little more than HALF as tall as the nearest fully visible post. For any other resolution use those same proportions. West foot around x=320, y=403 and east foot around x=1370, y=630 in that canvas, with neutral clothes and an unobtrusive walking pose. Keep each foot planted on original paving, clear of all eight columns. Tiny appearance and correct scale are essential.
Lighting: Natural warm late-afternoon daylight, low directional sun, softly elongated shadows, with clear readings of all eight posts and both path ends.
Keep a clean white surround and the full image margins. Render into the existing footprints: retain the position of each slab corner, roof corner, paving boundary and post foot. Keep the panel seams, paving joints and surface textures subtle. No new geometry, additional people, trees, signage, typography or watermark.
```
