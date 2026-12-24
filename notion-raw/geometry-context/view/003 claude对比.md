<!-- notion-backup | exported 2026-12-22T21:47:54Z | id 40d3d285472680c7a4e0e9f2459f0f9c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40d3d285472680c7a4e0e9f2459f0f9c as of 2026-11-03T10:17:29.672Z:
<page url="https://app.notion.com/p/40d3d285472680c7a4e0e9f2459f0f9c">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40d3d285472680c7a4e0e9f2459f0f9c","分类":"原理","名称":"claude对比","来源":"","状态":"曲线"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Rhino 是 <b>NURBS / B-rep 精确曲面</b>

<b>Houdini 做不好的（Rhino 的核心）</b>

- <b>精确曲面建模</b>：倒角/圆角曲面（Fillet、Blend）、G1/G2 连续性控制、曲面延伸。Houdini 虽有 NURBS primitive，但没有完整的 B-rep 体系，裁剪曲面和 NURBS 布尔都很弱。
- <b>公差与尺寸</b>：Rhino 以绝对公差工作，可以精确到 0.01mm。Houdini 的布尔、细分本质上都是 mesh 近似。
- <b>制造与工程输出</b>：STEP/IGES 实体、2D 出图、标注、展开，这些面向 CNC、模具、建筑施工图的流程 Houdini 基本不具备。

<b>Houdini 能替代甚至更强的</b>

- <b>Grasshopper 那一块</b>：参数化、生成式设计。Houdini 的程序化能力更强，VEX、for-each 循环、属性体系都比 GH 的数据树好维护，大数据量下性能也好很多。
- <b>最终输出是网格的场景</b>：影视、游戏、可视化、概念造型、VDB 体积建模、mesh 修复与重拓扑。

<p />
</content>
</page>
