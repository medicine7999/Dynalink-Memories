<!-- notion-backup | exported 2026-12-23T06:37:58Z | id 2223d285472680cc947dc92c0bec28fb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2223d285472680cc947dc92c0bec28fb as of 2026-02-24T03:15:10.176Z:
<page url="https://app.notion.com/p/2223d285472680cc947dc92c0bec28fb">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2223d285472680cc947dc92c0bec28fb","分类":"原理","名称":"Cusp polygon（normal）","来源":"","标签":["已完成"],"状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
把共享的 point 拆成多个独立 point，沿着折线角度阈值把网格几何上断开，能让光栅化阶段出现锐角阴影。这种做法在早期渲染管线里很常见，感觉是个过时的概念。

### Houdini 中处理 Cusp 的相关 SOP 节点

<table>
<tr>
<td>
节点 (Node)
</td>
<td>
功能 (Function)
</td>
<td>
相关参数 (Parameters)
</td>
</tr>
<tr>
<td>
<b>Facet </b>
</td>
<td>
合并/拆分点、重算法线等
</td>
<td>
<code>Cusp Polygons</code>, <code>Cusp Angle</code>, <code>Unique Points</code>
</td>
</tr>
<tr>
<td>
<b>Edge Cusp </b>
</td>
<td>
选定边制造折痕
</td>
<td>
<code>Group</code>  <code>Update Point Normals</code>
</td>
</tr>
<tr>
<td>
<b>Normal </b>
</td>
<td>
修改 <code>N</code> 
</td>
<td>
<code>Compute Normals</code>, <code>Cusp Angle</code>
</td>
</tr>
<tr>
<td>
<b>Vertex Split </b>
</td>
<td>
拆分点
</td>
<td>
<code>Attribute</code>, <code>Tolerance</code>
</td>
</tr>
<tr>
<td>
<b>PolyDoctor </b>
</td>
<td>
检测/修复
</td>
<td>
<code>Globally/Locally Small Edges</code>
</td>
</tr>
</table>

- <b>硬边 (Hard Edge)</b>：边界处呈现锐利的折角，因为法线不进行平滑插值，从而产生明显的棱线。边界两侧的面使用独立、不共享的顶点法线，在光照计算时形成清晰的折角效果。
- <b>软边 (Soft Edge)</b>：边界两侧的法线进行平滑插值，使边界在视觉上呈现光滑连续的效果。边界两侧的面共享顶点法线，从而实现平滑的视觉过渡。
</content>
</page>
