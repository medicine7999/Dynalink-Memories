# 曲线：参数 u 上的结构与运算

曲线在存储上只是一种"只有边的 mesh"：点、顶点、图元三层，一个图元按顺序引用一串点。但在运算上它自成一体，所有运算都围绕同一个参数 u：曲线上每一点都有一个 u，邻居就是 u 的前一个和后一个，切线是沿 u 的差分，采样是在 u 上取值，Ramp 是 u 从 0 到 1 的一维查表，曲面是 (u, v) 两个参数，[channel](channel.md) 是把 u 当成时间的曲线。

## 存储：和 mesh 一样，只是点的含义不同

Bezier 和 NURBS 曲线在存储上和多边形 mesh 是同一种数据结构，所以归到 mesh 这一类，区别只在于点的含义不同。一条 NURBS 曲线就是一个图元，它通过顶点按顺序引用一串点，所以 point()、primpoints()、setpointattrib() 照样能用，用法和多边形没有区别。

唯一的区别是点不在曲线上。在多边形或 polyline 里，点就在线上，两点之间用直线连接；在 Bezier 或 NURBS 里，点是控制点，真正的曲线是这些控制点经过基函数加权混合计算出来的，一般不经过控制点，只有两端的点除外。曲线和曲面建模的出发点就是把几何视为连续的参数对象，用参数方程或基函数（Bezier、B-spline、NURBS）表示，在 u 或 uv 域上求值、控制连续性。一条这样的曲线由四样东西决定：控制点、节点矢量、次数，以及 NURBS 多出来的权重。

所以在 VEX 里，读取或移动控制点和多边形一样用 @P、point()、setpointattrib()；要取曲线"上"某个位置的值，用 primuv(0, "P", primnum, set(u, 0, 0))，Houdini 会自动按 NURBS 或 Bezier 的基函数计算；要按弧长均匀取位置而不是按参数 u，先用 primuvconvert 把弧长换算成参数 u 再交给 primuv；要查某个控制点对应的参数 u，用 vertexcurveparam。

最容易踩的坑：直接对 NURBS 曲线读 @P、算切线、算距离，算的其实是控制点组成的折线，不是真正的曲线。这时候不会报错，结果只是偏了一点，很难察觉。实际工作中大多数流程会先用 Resample 或 Convert SOP 把曲线转成 polyline，之后就完全当多边形 mesh 处理；只有在需要精确求值的时候，比如沿光滑曲线放置物体、取连续的切线，才保留 NURBS 并用 primuv 求值。NURBS 自己的结构和它在 CAD 里怎么和拓扑配合，见 [NURBS 与 B-Rep](nurbs-brep.md)。

## 曲线上的邻居：前后 vertex

曲线上一个点的邻居不需要半径查询，也不需要半边遍历，就是同一个图元里 u 的前一个 vertex 和后一个 vertex。首尾怎么接，取决于 primitive intrinsic "closed"：closed = 1 是闭合的 polygon，最后一个 vertex 的下一个回到第一个（取模）；closed = 0 是开放的 polyline，端点只有一侧邻居。

```c
setprimintrinsic(0, "closed", @primnum, 1);
```

这一点和其他结构的运算是同一个模子：mesh 上的拉普拉斯是"邻居加权重"，放到曲线上邻居只有前后两个，权重相等，就是 Lap(f) = f_prev + f_next − 2f，也就是沿 u 的二阶差分。

## 切线与标架：PolyFrame

PolyFrame 不访问 point 层级，只按 primitive → vertex 层级遍历来计算 Tangent、Normal；首尾 vertex 的关联方式取决于上面那个 "closed"。切线就是沿 u 对位置的中心差分：T = normalize(P_next − P_prev)，开放曲线的端点退化成单侧差分。法线再由切线和一个参考 up 方向造出来。这就是梯度与法线在曲线上的样子：在 mesh 和 Volume 上，梯度要从一圈邻居或六个方向的体素里拼出来，在曲线上只有一个方向可以求导，导数就是切线本身（更一般的讨论见 [梯度与法线](gradient-normal.md)）。

```c
// Primitive Wrangle：按 primitive → vertex 遍历，写 vertex 属性
int Nv   = primvertexcount(0, @primnum);
int loop = primintrinsic(0, "closed", @primnum);   // 0 或 1

for (int i = 0; i < Nv; i++)
{
    int v_prev = (!loop && i == 0   ) ? i : (i - 1 + Nv) % Nv;
    int v_next = (!loop && i == Nv-1) ? i : (i + 1) % Nv;

    vector P_prev = point(0, "P", primpoint(0, @primnum, v_prev));
    vector P_next = point(0, "P", primpoint(0, @primnum, v_next));

    vector T  = normalize(P_next - P_prev);          // 切线：沿 u 的中心差分
    vector up = {0, 1, 0};
    vector N  = normalize(up - dot(up, T) * T);      // 从 up 里减掉沿 T 的分量（逐个减投影的正交化）

    setvertexattrib(0, "tangent", @primnum, i, T, "set");
    setvertexattrib(0, "normal",  @primnum, i, N, "set");
}
```

原文这段是伪代码，写的是 @P[v_next] 和 build_normal()，VEX 里不能这样按下标取 @P，这里改成用 primpoint() 取点号再 point() 读位置，并把 build_normal 展开成一行投影；切线和 up 平行时 N 会退化，需要换一个参考方向。

建模节点里的"局部坐标系"也是同一件事。Sweep 沿路径移动截面时，要在每个 u 上确定截面的朝向，有两种做法：用曲线自身弯曲方向造标架（切线、主法线、副法线），或者用平行传输，把上一点的标架以最小旋转带到下一点，避免在曲线变直或拐点处翻转。Orient Along Curve 就是单独把这一步做出来，Copy to Curves 等于 Copy to Points 加 Orient Along Curve。

## 沿 u 采样与重采样

不管是分段的 polyline 还是连续的 NURBS，都存在一个从 [0, 1] 到空间点的映射 γ(u): [0,1] → R³。采样就是在 u 上取值，重采样（Resample、Refine）就是换一组 u 重新取。Carve 用于裁剪曲线或 NURBS 表面，按曲线参数区间截取出一段，可以裁剪段、保留段或提取特定点，其本质是对参数化曲线和曲面执行区间截取：找到 u1 和 u2 之间的所有几何，并在 u1 与 u2 处插入精确的空间点。对多段 polyline，它先把整条曲线按长度归一化为 [0, 1]，再对每一段判断是否位于裁剪区间内，段头或段尾落在边界处就按比例线性插值出新的点（断点）。

直接生成或编辑曲线 primitive 的节点，作用都可以读成"在 u 上做什么"：PolyPath 把边清理为连续的多边形曲线；Carve 按 U/V 截取曲线或等参线；Ends 开闭或夹紧曲线端点；Join 把曲线或面连成单一 primitive；Spline Fillet 在两条曲线或曲面间做圆角过渡；Spline Basis 调整 NURBS/Bezier 的基和节点矢量；Refine 增减 CV 而不改形；Spline Fit 把点拟合为样条；Curve Intersect 求曲线交点并分割；Spline Profile 和 Spline Project 在曲面上提取或投射出 profile 曲线；Trace 从图像或高度场追踪出曲线；Find Shortest Path 在 mesh 边上输出最短路径曲线；PolySpline 把多边形拟合成样条的折线近似。

## Ramp：u 当查表输入

Ramp 就是一条定义在 u ∈ [0, 1] 上的曲线，输入一个 u，查出一个值（chramp()）。它是一组逐段多项式插值，Interpolation 里每种类型背后对应不同的基函数：选 Bezier 时，每段用标准的三次 Bezier 多项式插值，由控制点左右手柄决定切线方向；选 B-spline 时，用三次 B 样条基函数和首尾带重数的节点矢量做平滑过渡，段与段之间二阶导数连续（C2）；Catmull-Rom、Monotone Cubic、Hermite 三种都是"给两端值和两端切线的三次样条"，区别只在切线怎么定。

| 类型 | 本质 |
| --- | --- |
| Constant | 阶跃函数 |
| Linear | 一次多项式插值 |
| Catmull-Rom | 切线由前后两个关键点自动算出的三次端点切线样条 |
| Hermite | 用户可控切线的三次端点切线样条 |
| Monotone Cubic | 保单调的三次端点切线样条 |
| Bezier | 三次 Bezier 曲线 |
| B-spline | 三次均匀 B 样条 |

## 从曲线到曲面：Curve 曲面建模、Polybridge

曲面是 (u, v) 两个参数：一组截面曲线各自带着 u，再沿 v 方向把它们连起来。用户总结的 Loft/Sweep 的本质是"曲线间插值 + 空间定位映射"，即通过多个轮廓线（截面曲线、剖面曲线、profile）插值生成连续表面。它牵涉四件事：曲面插值（如 B-spline/NURBS 放样）；局部坐标系构造（上一节的标架）；参数映射（U-V 插值空间）；曲线排序与采样一致性，比如 Skin 要求每条曲线点数一致，否则 u 对不上。

几个具体节点：Revolve 把二维轮廓绕轴旋转成碗、瓶子这类对称体，参数是角度、分段数和轴方向，数学上是把每个点换到圆柱坐标里转一圈，这时 v 就是旋转角。Loft 在多条截面曲线之间生成过渡曲面（管道、船体），截面需要拓扑一致或插值对齐，参数有对齐方式、插值类型和闭合。Skin 把多个截面"蒙皮"成连续表面，常用于角色躯干一类，它是把各截面上序号相同的点连成四边或三角面（原文写作可能依赖空外接圆三角剖分，这里改正：Skin 按截面上的点序一一对应连接，不做三角剖分）。Sweep 沿路径曲线移动、旋转、缩放截面，参数是截面朝向、扭转和缩放。Rails 用两条导轨加一个截面，截面在双轨之间保持比例和方向平滑过渡，比单轨 Sweep 更能控制曲面形态。

Creep 不是 Ray 那样的射线投射，而是坐标重映射：把整段几何的 XYZ 坐标重新解释为曲面 UV 参数空间里的位置，并随曲面动画稳定跟随。输入 0 是待变形的几何，输入 1 是提供 UV 参数空间的曲面；几何的 X/Y 变成 U/V，Z 变成沿曲面法线的位移，从而把几何贴到目标曲面上。

Polybridge 是同一思路在多边形边上的版本：根据两组边的点序匹配关系，在它们之间创建四边形 mesh 带（quad strip）或三角形连接面。两组边本质上是两组连续点序列 A = [a₀, a₁, ..., aₙ] 和 B = [b₀, b₁, ..., bₘ]，点数相等（或插值处理）后，对每对 (aᵢ, aᵢ₊₁) 和 (bᵢ, bᵢ₊₁) 生成一个面片 [aᵢ, aᵢ₊₁, bᵢ₊₁, bᵢ]，四边形，右手顺序；点数不一致时自动重采样或插点。两组序列的下标就是 u，A 到 B 就是 v 从 0 到 1。

以曲线为主要输入或驱动的其他节点：Sweep 2.0（截面沿脊线扫成面）、Cross Section Surface（围绕截面生成 mesh、管或环面拓扑）、Skin/Loft、PolyLoft（连接边或轮廓生成新面）、Rails、Revolve 2.0、PolyPatch（由边界曲线生成光顺贴片）、Chain（把几何重复到路径上）、Copy to Curves、Path Deform（用路径曲线弯曲已有模型）、Wire Capture/Wire Deform（用曲线捕获并带动几何）、PolyWire（把折线做成可渲染的管）、Orient Along Curve。

## Trail：点随时间留下的轨迹

Trail 的 Result Type 设为 Connect as Polygons 时，会把每个点在前后各帧的位置连成一条曲线，这时参数 u 就是时间，和 channel 是同一个视角。它的 Velocity Approximation 定义了用有限差分近似 ∂P/∂t 的方式：Backward Difference 是 (P(t) − P(t−Δt)) / Δt，Central Difference 是 (P(t+Δt) − P(t−Δt)) / (2Δt)，Forward Difference 是 (P(t+Δt) − P(t)) / Δt。Central Difference 和 PolyFrame 求切线是同一个公式，只是一个沿时间，一个沿 u：速度就是"时间曲线"的切线。

> 原笔记：Curve曲面建模、Polybridge、PolyFrame、Trail、Ramp、数据结构与运算
