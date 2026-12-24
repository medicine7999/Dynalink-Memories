<!-- notion-backup | exported 2026-12-23T06:39:29Z | id 1f03d285472680fea7cfc36072604b8c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f03d285472680fea7cfc36072604b8c as of 2026-08-22T23:02:57.622Z:
<page url="https://app.notion.com/p/1f03d285472680fea7cfc36072604b8c">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1f03d285472680fea7cfc36072604b8c","分类":"原理","名称":"Deform","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## FFD vs. Cage

<table>
<tr>
<td>
特性
</td>
<td>
<b>Lattice/Deform SOP</b>（经典 FFD – Free-Form Deform）
</td>
<td>
<b>Point Deform SOP</b>（基于 cage/point cloud）
</td>
</tr>
<tr>
<td>
捕获阶段
</td>
<td>
建一个规则 3D 网格（I×J×K 控制点）包住模型；计算每个顶点在格子单元里的 (s,t,u) 三线性权重
</td>
<td>
对“静态笼”或“低模动画网格”做最近点/重心捕获：记录 <b>primnum + uvw</b> 或 <b>barycentric + 近点矩阵</b>
</td>
</tr>
<tr>
<td>
驱动阶段
</td>
<td>
控制点移动 → 三线性插值得到顶点新位置
</td>
<td>
重新查询<b>对应三角形</b>当前位置 → 用 uv/barycentric 或捕获矩阵重建顶点
</td>
</tr>
<tr>
<td>
适用形状
</td>
<td>
任何封闭模型，但格子对大量凹洞“空扣”浪费
</td>
<td>
只要有 <b>拓扑一致</b>的低模/笼子；凹洞、薄片都 OK
</td>
</tr>
<tr>
<td>
记忆量
</td>
<td>
每点存 64 位×3 权重 + cellIdx
</td>
<td>
每点存 prim/uvw (int+float3) 或 12-byte 邻域矩阵
</td>
</tr>
<tr>
<td>
性能瓶颈
</td>
<td>
三线性插值相对便宜，<b>捕获</b>生成格子麻烦
</td>
<td>
捕获要最近点搜索 (kd-tree)，<b>驱动阶段重投影</b>要三角形法向矩阵运算
</td>
</tr>
<tr>
<td>
Houdini 节点
</td>
<td>
Lattice SOP + Deform SOP（或更早的 FFD）
</td>
<td>
Point Deform SOP（H16+），Skin SOP、Attribute Interpolate SOP
</td>
</tr>
</table>
</content>
</page>
