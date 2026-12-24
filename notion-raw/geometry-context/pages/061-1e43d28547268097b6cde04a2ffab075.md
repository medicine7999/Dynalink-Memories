<!-- notion-backup | exported 2026-12-23T06:39:51Z | id 1e43d28547268097b6cde04a2ffab075 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e43d28547268097b6cde04a2ffab075 as of 2025-07-29T18:49:14.117Z:
<page url="https://app.notion.com/p/1e43d28547268097b6cde04a2ffab075">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"date:日期:start":"2025-04-30","url":"https://app.notion.com/p/1e43d28547268097b6cde04a2ffab075","分类":"原理","名称":"UV Project","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
几何体坐标投射到平面的常见模式及其含义和应用场景如下：

1. <b>Orthographic（正交投影）</b>
   - 将模型沿Transformation 定义的方向拍平到 UV 平面上。
   - UV 坐标即投影平面上的 XYZ → UV 映射，忽略深度（Z 轴）信息。
2. <b>Polar（极坐标投影）</b>
   - 根据模型顶点在投影平面上的极坐标（半径 R、角度 θ）生成 UV：
     <p>
     $U = \frac{θ}{2π},\quad V = \frac{R}{R_{\max}}$
     </p>
   - 结果呈现为同心圆展开（中心点会汇聚为一点）。
3. <b>Cylindrical（圆柱投影）</b>
   - 将几何体绕某轴（由 Transformation 定义）投影到展开的圆柱面上，然后将圆柱切开铺平到 UV。
   - U = 角度 θ / 2π，V = 高度 / 总高度。
4. <b>Toroidal（环面投影）</b>
   - 类似圆柱投影，但将模型投影到环面（环状圆柱）上再展开。
   - U = 主环（大半径）方向的角度，V = 次环（小半径）方向的角度。
5. <b>Plastic Wrap（塑料膜投影）</b>
</content>
</page>
