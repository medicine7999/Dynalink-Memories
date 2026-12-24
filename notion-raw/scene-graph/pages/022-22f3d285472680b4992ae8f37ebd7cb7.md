<!-- notion-backup | exported 2026-12-23T01:37:16Z | id 22f3d285472680b4992ae8f37ebd7cb7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/22f3d285472680b4992ae8f37ebd7cb7 as of 2026-11-28T12:43:51.631Z:
<page url="https://app.notion.com/p/22f3d285472680b4992ae8f37ebd7cb7">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/22f3d285472680b4992ae8f37ebd7cb7","名称":"<b>Lens Model</b>","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在 Houdini 22 中，<b>Karma Physical Lens</b> 指 Karma 提供的预制镜头着色器，用于加入散景、镜头畸变、色差、倾斜/移轴、曝光与快门等镜头效果。SideFX 文档介绍的是将镜头着色器或镜头材质指定给相机。

## Houdini 22 中的设置方式

SideFX 文档给出的 VOP 工作流：

1. 在 Solaris（例如 <code>/stage</code>）中创建或选择要渲染的相机。
2. 在相机旁创建 Material Network，在其中创建 <b>Karma Physical Lens</b> 节点，并设置镜头效果。
3. 回到相机的 <b>Karma</b> 选项卡，启用 <b>Use lens shader</b>，并在 <b>Lens shader VOP</b> 中指定该节点。
4. 从 Karma 视角检查渲染结果。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)

Karma 相机文档也介绍了 <b>Lens Material</b> 工作流：通过相机的镜头材质属性指定控制镜头的 USD 材质。文档称 Karma Lens Material 具有与 Physical Lens VOP 相同的功能，并有改进；镜头材质更高效、可动画化，VOP 则仍保留用于向后兼容。[\[2\]](https://www.sidefx.com/docs/houdini22.0/solaris/kug/cameras.html)

## 主要效果与控制

- <b>散景（Bokeh）</b>：圆形、多边形或纹理贴图形状；可调多边形边数、旋转和各向异性。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>镜头畸变</b>：支持多种投影方式，以及无畸变、二次/三次曲率或曲率贴图；也可模拟色差。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>OpenCV 畸变</b>：可启用 OpenCV 相机内参畸变参数，包括径向 <code>k1</code>–<code>k6</code> 和切向 <code>p1</code>、<code>p2</code>。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>色调与曝光</b>：可设置 Tint、Tint 贴图、Exposure、Intensity 和暗角（Vignetting）。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>Tilt / Shift</b>：Tilt X/Y 用于倾斜焦平面；Shift X/Y 用于移动镜头。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>焦点映射</b>：可用贴图逐像素控制 F-stop 和焦点距离，并通过 near/far 范围映射贴图值。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)
- <b>快门与运动效果</b>：Time Offset、Time Scale 控制快门时间采样；另有滚动快门方向、渐变/贴图控制，以及自定义快门曲线。文档将 Time Scale 解释为影响时间随机采样范围和模糊程度的控制量，不应直接把它等同于笔记中所列的 <code>shutterOpen</code> / <code>shutterClose</code> 属性。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html)

## 渲染器注意事项

Houdini 22 的 Karma 相机指南说明：Karma CPU 支持更多种类的镜头着色器，也支持自定义镜头着色器；Karma XPU 目前不支持自定义镜头着色器。此限制针对文档所说的<b>自定义镜头着色器</b>，不要据此扩大推断为所有 Physical Lens 或 Lens Material 功能都不受 XPU 支持。[\[2\]](https://www.sidefx.com/docs/houdini22.0/solaris/kug/cameras.html)

## 对原笔记的更正

原笔记把 Karma Physical Lens 写成通过一组 <code>karma:physical:*</code> 相机属性启用的“镜头模型”，并列出 <code>camera:lens = "karma:physical"</code>。我在 Houdini 22 的 SideFX 文档中没有找到这些属性作为此功能的官方设置方式；文档描述的是在相机上启用 <b>Use lens shader</b> 并指定 VOP，或使用 <b>Lens Material</b>。因此删除原属性表，不把这些名称当作已核实的 Houdini 22 属性。若需要记录底层 USD 属性名，应另以 SideFX USD/schema 文档或实际导出的 USD 作依据。[\[1\]](https://www.sidefx.com/docs/houdini22.0/nodes/vop/kma_physicallens.html) [\[2\]](https://www.sidefx.com/docs/houdini22.0/solaris/kug/cameras.html)
</content>
</page>