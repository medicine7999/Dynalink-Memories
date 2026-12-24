<!-- notion-backup | exported 2026-12-23T01:35:23Z | id 2673d28547268061a4e0f95b941e6b7b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2673d28547268061a4e0f95b941e6b7b as of 2026-12-03T06:18:32.988Z:
<page url="https://app.notion.com/p/2673d28547268061a4e0f95b941e6b7b">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"灯光","date:日期:is_datetime":0,"url":"https://app.notion.com/p/2673d28547268061a4e0f95b941e6b7b","名称":"nuke的原子操作","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Nuke 节点数量很多，但大多数都是多个基础节点的变体或组合，比如 Keylight 就是抠像用的组合封装。

<table header-row="true">
<colgroup>
<col />
<col />
<col width="238" />
</colgroup>
<tr>
<td>
类别
</td>
<td>
常见子类/变种节点
</td>
<td>
主要功能说明
</td>
</tr>
<tr>
<td>
<b>Merge</b>（合成/图层混合类）
</td>
<td>
Merge、Plus、Minus、Multiply、Screen、Over、Under、Mask、ContactSheet
</td>
<td>
图层混合、算术合成、通道叠加，处理两个或多个图像流的合成关系
</td>
</tr>
<tr>
<td>
<b>Grade</b>（调色/对比度类）
</td>
<td>
Grade、ColorCorrect、HueCorrect、Exposure、Gamma、Log2Lin、Lin2Log、Saturation
</td>
<td>
调整色彩、亮度、对比度、饱和度、色温、色域转换
</td>
</tr>
<tr>
<td>
<b>Transform</b>（变换类）
</td>
<td>
Transform、Reformat、CornerPin、STMap、Card2D、Crop、Tile、SphericalTransform
</td>
<td>
平移、缩放、旋转、重格式化、空间映射、透视校正
</td>
</tr>
<tr>
<td>
<b>Roto</b>（遮罩绘制）
</td>
<td>
Roto、RotoPaint、Bezier、SplineWarp、EdgeBlur、Erode/BlurMask
</td>
<td>
绘制遮罩、Alpha 区域、形状动画、手绘修饰
</td>
</tr>
<tr>
<td>
<b>Blur</b>（卷积/滤波类）
</td>
<td>
Blur、Defocus、MotionBlur、VectorBlur、Sharpen、Soften、Median、Dilate/Erode
</td>
<td>
模糊、锐化、景深、运动模糊、去噪等卷积滤波处理
</td>
</tr>
<tr>
<td>
<b>Copy</b>（通道操作类）
</td>
<td>
Copy、Shuffle、ShuffleCopy、Remove、AddChannels、CopyBBox
</td>
<td>
通道数据传递、提取、重排、删除，Alpha 与 RGB 的交互
</td>
</tr>
<tr>
<td>
<b>Write</b>（输出类）
</td>
<td>
Write、WriteGeo、WriteFFmpeg、Render、FileOut
</td>
<td>
输出图像序列、视频、几何数据，渲染到硬盘或网络位置
</td>
</tr>
</table>

<image source="../assets/2673d28547268061a4e0f95b941e6b7b/2-2-image.png" />

<image source="../assets/2673d28547268061a4e0f95b941e6b7b/2-image.png" />

<image source="../assets/2673d28547268061a4e0f95b941e6b7b/2-2-2-image.png" />

难怪要单独渲染就是单独渲染的话他可以单独对每一个角色或者场景的物体呢做合成

<image source="../assets/2673d28547268061a4e0f95b941e6b7b/image.png" />

<p />
</content>
</page>