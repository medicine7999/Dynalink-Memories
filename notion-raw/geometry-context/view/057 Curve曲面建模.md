<!-- notion-backup | exported 2026-12-23T06:39:05Z | id 1fd3d2854726809f9fb1d5cacfb9a381 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fd3d2854726809f9fb1d5cacfb9a381 as of 2026-11-04T03:14:30.678Z:
<page url="https://app.notion.com/p/1fd3d2854726809f9fb1d5cacfb9a381">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1fd3d2854726809f9fb1d5cacfb9a381","分类":"原理","名称":"Curve曲面建模","来源":"","状态":"曲线"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
- 曲线/曲面建模：把几何视为连续的参数对象，用参数方程/基函数表示（Bézier/B‑spline/NURBS），在 uv 域上求值与控制连续性。表示：控制点 + 节点矢量 + 次数（+ 权重）。

<p />

### Revolve（旋转生成）

<b>功能</b>：将二维曲线绕指定轴（如Y轴）旋转生成三维几何体（如碗、瓶子、对称物体）。

<b>原理</b>：

- 输入一条二维曲线（如半圆形轮廓）
- 将曲线上每个点绕轴进行旋转变换，生成连续的环形结构
- 控制参数包括旋转角度（如360°）、分段数（细分精度）和旋转轴方向
- 数学上通过极坐标变换实现，每个点坐标转换为圆柱坐标系下的位置

### Loft（放样）

<b>功能</b>：通过多个截面曲线生成过渡曲面（如管道、船体、复杂有机形状）。

<b>原理</b>：

- 输入多条截面曲线（需拓扑一致或通过插值对齐）
- 在相邻截面之间生成连续的曲面，支持线性或样条插值
- 算法可能基于B样条或NURBS，确保曲面的平滑过渡
- 参数包括截面对齐方式、插值类型（均匀/参数化）和闭合选项

### Skin（蒙皮）

<b>功能</b>：将多个截面曲线或几何体"蒙皮"成封闭曲面（如角色躯干、生物器官）。

<b>原理</b>：

- 输入多个截面（如沿骨骼分布的圆形）
- 在截面之间生成三角面或四边面，形成连续表面
- 可能依赖拓扑优化算法（如Delaunay三角剖分）或基于权重的插值
- 与Loft的区别：Skin更强调封闭性和体积感，常用于角色建模

### Sweep（扫描）

<b>功能</b>：沿路径曲线扫描截面曲线生成三维模型（如弯曲管道、螺旋楼梯）。

<b>原理</b>：

- 输入一条路径曲线（定义扫描轨迹）和一个截面曲线（定义横截面）
- 沿路径逐点移动、旋转、缩放截面，并连接生成连续曲面
- 参数包括截面朝向（法线对齐）、扭转控制和缩放比例
- 数学上通过Frenet标架或并行传输算法确定截面的局部坐标系

### Rails（轨道扫描）

<b>功能</b>：沿两条轨道曲线（双轨）扫描截面生成曲面（如复杂曲面、工业设计造型）。

<b>原理</b>：

- 输入两条"轨道"曲线（定义曲面边界）和一个截面曲线
- 截面沿双轨移动，保持与轨道的对齐关系，生成过渡曲面
- 算法基于参数化映射，确保截面在双轨间的比例和方向平滑过渡
- 与单轨Sweep相比，双轨Rails能更精确控制曲面形态

### Loft/Sweep的本质

基于 <i>profile 截面</i> 来构建几何体的 "loft（铺面）" 思路，属于曲面插值建模的一种方式。其核心思想是：通过多个轮廓线（截面曲线、剖面曲线、profile）插值生成连续表面。

Loft / Sweep 的本质是一种 <b>曲线间插值 + 空间定位映射</b>，与以下数学概念有关：

- 曲面插值（Surface Interpolation）：如 B-spline/NURBS Loft
- 局部坐标系构造（Local Frame）：如 Frenet frame
- 参数映射（Parameter Mapping）：如 U-V 插值空间
- 曲线排序与采样一致性（Point Matching）：如 skin 要求每条 curve 点数一致

### Creep

不是 Ray 这样的射线投射，而是坐标重映射，是把整段几何的XYZ坐标重新解释为曲面UV参数空间的节点，并随曲面动画稳定跟随

- 输入 0：待变形的几何体
- 输入 1：提供 UV 参数空间的曲面
- 几何体的 X/Y 坐标→ U/V
- Z 坐标→ 沿曲面法线位移，从而把几何体贴到目标曲面上

### Carve

用于裁剪曲线或 NURBS 表面，它的作用是根据曲线参数区间（U 参数）提取出部分几何段，支持裁剪段、保留段或提取特定点。<b>其本质是对参数化曲线/表面执行区间截取（parameter trimming）</b>。

曲线参数空间映射（Parametric Evaluation）对于一条曲线，不管其是分段的 polyline，还是连续的 NURBS，都存在一个从 <code>[0, 1]</code> 到空间点的映射：

<code>γ(u): [0,1] → R³</code>

- <code>carve</code> 实际是找到 <code>u1</code> 和 <code>u2</code> 之间的所有几何，并在 <code>u1</code> 与 <code>u2</code> 处插入精确的空间点
- 如果是多段线（polyline），它会按比例线性插值生成新点

插值与切断（Segment Interpolation）

对于多段 polyline：

- 将整条曲线按长度归一化为 <code>[0,1]</code>
- 对于每个段，判断其是否位于裁剪区间内
- 如果段头或段尾在边界处，则插值出新的点（即断点）

### A. 直接生成/编辑曲线 primitive

- PolyPath（将边清理为连续的多边形曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/polypath.html?utm_source=chatgpt.com))
- Carve（按 U/V 截取/抽取曲线或等参线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/carve.html?utm_source=chatgpt.com))
- Ends（开闭/夹紧曲线端点）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/ends.html?utm_source=chatgpt.com))
- Join（连接曲线/面为单一 primitive）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/join.html?utm_source=chatgpt.com))
- Spline Fillet（在两条曲线/曲面间创建圆角过渡）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/fillet.html?utm_source=chatgpt.com))
- Spline Basis（调整 NURBS/Bezier 的基/结点向量）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/basis.html?utm_source=chatgpt.com))
- Refine（增加/减少曲线 CV/点而不改形）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/refine.html?utm_source=chatgpt.com))
- Spline Fit（点拟合为样条曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/fit.html?utm_source=chatgpt.com))
- Curve Intersect（曲线相交/分割）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/curvesect.html?utm_source=chatgpt.com))
- Spline Profile（提取/重映射曲面上的 profile 曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/profile.html?utm_source=chatgpt.com))
- Spline Project（投射生成曲面上的 profile 曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/project.html?utm_source=chatgpt.com))
- Trace（从图像/高度场追踪生成曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/trace.html?utm_source=chatgpt.com))
- Find Shortest Path（在网格边上输出最短路径曲线）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/findshortestpath.html?utm_source=chatgpt.com))
- PolySpline（将多边形拟合为样条曲线的折线近似）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/polyspline.html?utm_source=chatgpt.com))

### B. 以曲线为主要输入/驱动的建模或变形

- Sweep 2.0（截面沿脊线扫掠成面）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/sweep.html?utm_source=chatgpt.com))
- Cross Section Surface（围绕截面生成网格/管/环面拓扑）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/crosssectionsurface.html?utm_source=chatgpt.com))
- Skin / Loft（在若干条形状曲线之间蒙皮成面）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/skin.html?utm_source=chatgpt.com))
- PolyLoft（连接边/轮廓生成新多边形面）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/polyloft.html?utm_source=chatgpt.com))
- Rails（两条导轨 + 截面生成表面）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/rails.html?utm_source=chatgpt.com))
- Revolve 2.0（围轴旋转曲线成面/体壳）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/revolve.html?utm_source=chatgpt.com))
- PolyPatch（由边界曲线生成光顺多边形贴片）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/polypatch.html?utm_source=chatgpt.com))
- Chain（将几何重复/变形到路径曲线上）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/chain.html?utm_source=chatgpt.com))
- Copy to Curves（按曲线切线/法向复制并定向几何）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/copytocurves.html?utm_source=chatgpt.com))
- Path Deform（用路径曲线弯曲/拉伸已有模型）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/pathdeform.html?utm_source=chatgpt.com))
- Wire Capture / Wire Deform（用曲线捕获并按曲线变形几何）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/wirecapture.html?utm_source=chatgpt.com), [SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/wiredeform.html?utm_source=chatgpt.com))
- PolyWire（将折线“包覆”为可渲染多边形管）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/polywire.html?utm_source=chatgpt.com))
- Orient Along Curve（根据曲线切线计算朝向/参考坐标系）。([SideFX](https://www.sidefx.com/docs/houdini/nodes/sop/orientalongcurve.html?utm_source=chatgpt.com))
</content>
</page>
