# 梯度与法线

梯度回答的是"值往哪个方向变得最快"。法线有两种来源：在 mesh 上，它是一个面自身的朝向，由顶点绕序和叉乘决定；在 Volume 上，它就是距离场（SDF）的梯度。两条路最后在离散微分几何里接上：mesh 上的点法线其实也是某个量对顶点位置的梯度。

用户最初的问题是："如果只是点线面的polygon的话，他是否也是在算梯度，我感觉就是一个离散微分几何的问题。"这个直觉是对的，下面按数据结构分开说。另一个观察也值得留着："houdini把法线功能零碎地分散在各个节点当中"：Normal、Facet 负责 mesh 上的离散计算，PolyFrame 负责切空间，Volume Analysis / VDB Analysis 负责场的梯度，VEX 负责底层重算。

## mesh

用户自己的总结："Winding 决定了输入向量的顺序，而叉乘处理这些向量并输出法线。"面法线就是这样算的：面由 A、B、C 三点构成，取边向量 u = B − A、v = C − A，N = (u × v)/|u × v|。点法线和顶点法线是先算出相邻各面的法线，再按面积或夹角做加权平均，最后归一化。Labs 的 Weighted Normal 一类工具在这一步用更严格的面积和夹角权重，专门修倒角很窄的低模，让它着色时像有高模倒角的高光。

从梯度的角度看，这个"面积加权平均的点法线"恰好是一个梯度：把物体包住的体积 V 看成顶点坐标的函数，∇ₓᵢ V = (1/3) Σ_f A_f·n_f，就是相邻面的面积乘法线之和。另一个相关的量是一环面积 A 对顶点位置的梯度：∇ₓᵢ A = (1/2) Σⱼ (cot αᵢⱼ + cot βᵢⱼ)(xᵢ − xⱼ)，它也沿法线方向，长度正比于平均曲率 H（再乘上这个点分到的面积），它就是坐标的曲面拉普拉斯差一个符号：Lap(x)ᵢ = (1/(2Aᵢ)) Σⱼ (cot αᵢⱼ + cot βᵢⱼ)(xⱼ − xᵢ) = −2H·n。（原文写作"表面积的梯度就是法线，求平滑点法线本质上就是在求面积梯度"，这里改正：面积梯度是平均曲率法线，在平坦处为零，给不出法线；面积加权的点法线对应的是体积梯度。原文的余切公式写成 (xᵢ − xⱼ)，与它自己写的 Lap(x) = −2H·n 符号矛盾，这里改为 (xⱼ − xᵢ)。）所以日常的 Normal SOP 用叉乘加面积加权，是最便宜的一阶做法；mesh 平滑、极小曲面、解偏微分方程这类深度几何处理，才会真正建余切权重矩阵，见 [扩散与拉普拉斯](diffusion.md)。

Cusp 是法线的另一面。用户的原话："把共享的 point 拆成多个独立 point，沿着折线角度阈值把 mesh 几何上断开，能让光栅化阶段出现锐角阴影。这种做法在早期渲染管线里很常见，感觉是个过时的概念。"硬边是边两侧的面用各自独立、不共享的顶点法线，不做平滑插值，于是光照出现清晰的棱线；软边是两侧共享顶点法线、平滑插值，视觉上连续。这个感觉有道理：现在 Normal SOP 设 Cusp Angle 直接把法线写在 vertex 上，同一个点在不同面上可以有不同法线，不必拆点就能出硬边；只有真的需要拓扑断开时才用 Facet 的 Unique Points。相关节点：Facet（Cusp Polygons、Cusp Angle、Unique Points，合并或拆分点、重算法线），Edge Cusp（对选定边制造折痕，Group、Update Point Normals），Normal（Compute Normals、Cusp Angle），Vertex Split（按 Attribute 和 Tolerance 拆点），PolyDoctor（检测修复，如 Globally/Locally Small Edges）。（原文说 Facet 是在底层"解绑共享的 Vertex"，这里改正：vertex 本来就不共享，Facet 拆的是共享的 point。）

反转法线有三层。数值上，Attribute Wrangle 里 `@N = -@N;` 就是把单位法线乘 −1；但这只改了属性，下游再跑一次 Normal SOP 就会按原绕序算回来。Reverse SOP 不碰法线属性，它把每个 primitive 的顶点顺序倒过来，[0, 1, 2] 变成 [2, 1, 0]。Houdini 按右手定则定正面：右手四指顺着顶点顺序弯，大拇指指的就是正面。顺序倒过来，边向量的叉乘顺序也倒过来，而 v × u = −(u × v)，所以 Reverse SOP 改的是"前置条件"，之后 Normal SOP 或渲染器动态算出的法线自然就翻了。几何上讲，反向法线就是改变参数化方向或叉乘顺序。

用户曾因为名字里都有 Winding，问能不能用 Winding Number 做到 Reverse 的效果。答案是不能直接做到，两者是不同维度的东西。Reverse 改的是单个面的局部拓扑（顶点顺序），不关心面在空间哪里。Winding Number（广义环绕数，Houdini 里有 Winding Number SOP）做的是全局空间查询：从空间点 p 看整个曲面，把每个面张成的带符号立体角加起来再除以 4π，w(p) = (1/4π) Σ Ω_f(p)。点在闭合物体内部时，曲面把它包住，w ≈ 1；在外部时正反两面的立体角相互抵消，w ≈ 0；曲面有破洞时得到 0 到 1 之间的值，所以它比射线奇偶判断更稳。直觉对在哪里：Winding Number 是修复混乱法线的指南针。扫描模型的面有的朝外有的朝内，直接 Reverse 会把对的错的一起翻；可以先用 winding number 感知真正的内外，再检查每个面的法线是否指向内部（指向 w ≈ 1 的一侧），只对这些面单独做 Reverse。比喻是：Reverse 是执行者，Winding Number 是探测器。（原文说 Labs Orient Polygons 和 PolyDoctor 底层就是这样做的，这一点没有核实；原文提到的 VEX 函数 windingnumber() 也未核实，确定存在的是 Winding Number SOP。）内外判断本身见 [SDF 与布尔](sdf-boolean.md)，面朝向一致性和 mesh 合法性见 [拓扑与 mesh 合法性](mesh-topology.md)。

PolyFrame SOP 不只算法线 n，它在表面上建一整套局部正交基（切空间）：沿 mesh 拓扑的走向或 UV 的梯度算出切线 t 和副切线 b。引导流体或粒子沿表面走、各向异性材质着色都要靠它。

## Volume

Volume 上法线完全变成求导。设 SDF 是 φ(x, y, z)，它的梯度 ∇φ = (∂φ/∂x, ∂φ/∂y, ∂φ/∂z) 指出距离变化最快的方向；理想的 SDF 处处满足 |∇φ| = 1，所以梯度本身就是单位法线，∇φ ≈ N。注意方向：φ 外正内负，梯度指向距离增大的方向，也就是背离表面、朝外（原文写作"这个方向就是指向最近表面的方向"，这里改正：在外部它背离最近表面；指向最近表面点的是 −∇φ，最近表面点 = p − φ(p)·∇φ(p)）。

离散时用中心差分：∂φ/∂x ≈ (φ[i+1] − φ[i−1]) / (2h)，y、z 同理。Volume Analysis / VDB Analysis 选 Gradient 就是这样对相邻体素采样算出梯度场；VEX 里用 volumegradient()。

```c
// Volume Wrangle：输入 0 有 SDF "surface" 和向量 Volume "N"
// 内置写法
v@N = normalize(volumegradient(0, "surface", @P));

// 手写中心差分（按体素索引）
float h = volumevoxeldiameter(0, "surface") / sqrt(3);   // 立方体素的边长
vector g;
g.x = volumeindex(0, "surface", set(@ix+1, @iy, @iz)) - volumeindex(0, "surface", set(@ix-1, @iy, @iz));
g.y = volumeindex(0, "surface", set(@ix, @iy+1, @iz)) - volumeindex(0, "surface", set(@ix, @iy-1, @iz));
g.z = volumeindex(0, "surface", set(@ix, @iy, @iz+1)) - volumeindex(0, "surface", set(@ix, @iy, @iz-1));
g /= 2 * h;
```

VDB Smooth SDF 对 SDF 做平滑时，选"平均曲率流"一类运算才真正依赖法线和曲率去收缩或扩张表面。（原文写作"VDB Smooth 选 Mean Value 模式本质上是在做曲率流"，这里改正：Mean Value 是盒式均值滤波，曲率流是 VDB Smooth SDF 里单独的一种运算。）

## 曲线

曲线上对应法线的是切线：位置对参数 u 的导数，离散时同样用中心差分，tᵢ = (xᵢ₊₁ − xᵢ₋₁)/|xᵢ₊₁ − xᵢ₋₁|，端点用单侧差分。曲线只有一个方向是确定的，法线和副法线要另外约定（PolyFrame、Orient Along Curve 负责），详见 [曲线：参数 u 上的结构与运算](curve.md)。参数曲面（NURBS、Bezier）上可以对 u、v 两个参数方向求偏导再叉乘，N = ∂P/∂u × ∂P/∂v，得到数学上精确的解析法线，而不是多边形的离散近似；VEX 里 prim_normal() 可以在参数 (u, v) 处取法线（原文写作 surfacenormal()，这个函数名没有核实到）。

最后一个常见误会：原文说在 VEX 里改了 @P 之后调用 computenormal() 就能按新拓扑重算法线。这里改正：computenormal() 是着色语境里的函数，SOP 的 wrangle 里改完 @P 后要接一个 Normal SOP 重算。

> 原笔记：法线与梯度、从离散微分几何的角度看法线的操作、reserve和winding number、Cusp polygon（normal）、SDF Gradient
