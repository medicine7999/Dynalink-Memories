# 交错之地

把 DOP 的概念完全剥掉，只用 SOP 里已有的节点、数据结构和 VEX 来描述，Vellum 和 Bullet 本质上都是包在 Solver SOP（反馈循环）加 For-Each Loop（子步迭代）里的几何体属性更新过程。两者的区别只在于改的是什么：Vellum 直接改非打包几何每个点的 @P，Bullet 只改打包图元的质心 @P 和 p@orient，再把旋转写进图元的内在变换矩阵。

## Vellum：非打包几何的点位移与拓扑松弛

Vellum 处理的是常规非打包几何（多边形、折线、Point Cloud），全部计算都能拆成对点位置 @P 的直接修改。主几何体（输入 1）的运动更新，等于在 Solver SOP 里放一个 Point Wrangle：每帧由上一帧位置 @pprev 求速度 @v = (@P − @pprev) / @TimeInc，再叠加外力位移 @P += @v · @TimeInc + 0.5 · g · @TimeInc²。厚度就是点上的 f@pscale，和 Copy to Points、Point Relax 里定义点半径的 pscale 是同一个东西。

约束网络（输入 2）就是从 mesh 里提出来的拓扑边。距离约束等于用 Convert Line SOP 把 mesh 的每条边变成独立的双点折线，f@restlength 等于在初始帧对这些折线跑一次 Measure SOP（测 Perimeter）存下来的长度；四面体体积约束对应 Measure SOP 测的 Volume。约束求解相当于一个带目标长度的 Smooth SOP，或多轮迭代的 Point Wrangle：在每个子步（For-Each Number 循环）里，用 primpoints(0, @primnum) 读折线两端的点号，算两点当前距离 length(P1 − P0)，和图元上的 f@restlength 比较，然后沿折线方向直接改这两个点的 @P，让距离向 restlength 靠拢。

```c
// Primitive Wrangle，跑在 For-Each Number 的每个子步里（示意）
int pts[] = primpoints(0, @primnum);
vector p0 = point(0, "P", pts[0]);
vector p1 = point(0, "P", pts[1]);
vector d = p1 - p0;
float len = length(d);
float C = len - f@restlength;          // 当前长度和静止长度之差
vector n = d / max(len, 1e-6);
setpointattrib(0, "P", pts[0], p0 + 0.5 * C * n);
setpointattrib(0, "P", pts[1], p1 - 0.5 * C * n);
```

（这段代码是按原文描述补写的示意。注意 setpointattrib 在同一个 wrangle 里多条约束改同一个点时会互相覆盖，真正的实现要么按点并行把修正量累加起来再平均（冻结旧态、归并修正式迭代），要么串行逐条改（即时回写式约束迭代）。）

碰撞分两种。自碰撞等于在 Point Wrangle 里调用 pcfind_radius(0, "P", "pscale", ...) 找距离小于两倍 pscale 的点，沿连线方向推开，和 Point Relax SOP 的三维排斥是同一个逻辑。外部碰撞等于用 xyzdist() 找碰撞体表面的最近点，或者用 volumesample() 加 volumegradient() 读碰撞体 SDF 的距离值和梯度方向，当采样值小于 f@pscale 时把 @P 沿梯度方向推出表面。撕裂在 SOP 里就是 PolySplit / Edge Cusp 把共用点断开，或者 removeprim 删掉约束图元。

## Bullet：打包图元的矩阵变换与名称匹配

Bullet 处理的是打包几何，它不碰底层模型的顶点，只改点上的变换属性，由此驱动图元的内在矩阵。主几何体（输入 1）对应 Assemble SOP（勾选 Create Packed Geometry）或 Pack SOP，处理后每个碎块变成 1 个点和 1 个 Packed Primitive，点上带字符串属性 s@name（如 piece0）。解算器对刚体位置的更新，在 SOP 里完全等同于 Transform Pieces SOP：只更新代表质心的 @P（平移）和四元数 p@orient（旋转），再把旋转写进打包图元的内在变换：

```c
setprimintrinsic(0, "transform", @primnum, matrix3(qconvert(p@orient)));
```

解算前生成的碰撞代理，在 SOP 里直接对应三类节点：Convex Hull 对应对每个碎片单独跑 Shrinkwrap SOP（求凸包）；Concave / Compound 对应 Convex Decomposition SOP，把凹体拆成多个凸包的组合；Box / Sphere / Capsule 对应 Bound SOP 生成的包围盒或包围球。

约束网络（输入 2）就是 Connect Adjacent Pieces SOP 生成的双点折线。折线两个端点不属于主几何体，但端点上存着和主几何体一致的 s@name，靠这个名字去匹配对应的打包图元。空间锚点的算法是：初始帧时折线端点的 @P 与对应 s@name 打包图元质心 @P 的差向量，经过旋转矩阵的逆变换，记录为局部偏移（Local Offset），之后刚体怎么转，锚点就跟着在局部坐标里不动。断裂在 SOP 里就是一个 Primitive Wrangle 读折线上的 f@force 或 f@distance 做判断，超过就把这条折线删掉：

```c
if (@force > @strength) removeprim(0, @primnum, 1);
```

## SOP 概念对照

输入几何类型：Vellum 是常规多边形、折线、Point Cloud；Bullet 是打包图元。点的含义：Vellum 的点是 mesh 的局部顶点；Bullet 的点是整块刚体的质心（pivot / centroid）。运动方式：Vellum 直接改每个点的 @P（等同 Point Wrangle 移点）；Bullet 改点的 @P 和 p@orient，再更新图元的 intrinsic:transform（等同 Transform Pieces SOP）。约束线的来源：Vellum 从模型自身的拓扑边或四面体提取（类似 Convert Line SOP）；Bullet 在相邻块之间生成跨接连线（Connect Adjacent Pieces SOP）。约束和主体怎么绑定：Vellum 通过点序号 @ptnum 直接共享或索引对应点；Bullet 通过两端点上的字符串属性 s@name 匹配打包图元。静止状态的记录：Vellum 是图元属性 f@restlength（Measure SOP 的周长或体积）；Bullet 是约束端点相对质心在初始帧的局部偏移。碰撞的 SOP 等效：Vellum 是基于 @pscale 的 pcfind 排斥加 SDF 梯度投影；Bullet 是基于 Shrinkwrap 凸包或 Bound 几何的检测，先用包围盒粗筛，再对凸形状做精确的最近点与穿透检测（原文写作"包围盒相交检测"，只说了粗筛那一步，这里补全）。断裂：Vellum 用 PolySplit / Edge Cusp 断开共用点，或 removeprim 删约束图元；Bullet 用 removeprim(0, @primnum, 1) 删约束折线。

## 相关节点（取自旧节点目录）

ExtractCentroid 提取中心点，常在刚体碎块上用：提取每块的中心点，再把物体的动画信息通过 Copy to Points 传回去。这正是上面"Bullet 的点就是质心"的那一步。

Connect Adjacent Pieces（原文写作 Connective Adjust Piece，这里改正为节点的实际名称）在 primitive 层级创建一条带 restlength 的 polyline 把两点连起来，一般作为动力学约束；主要基于 pcfind 函数和 addprim 函数。

ShrinkWrap 在这里的作用是给每个碎块求凸包，作为 Convex Hull 碰撞代理（原文目录里写作"收缩几何体使其贴合目标表面，本质最近点投射"，这里改正：Houdini 的 Shrinkwrap SOP 输出的是输入几何的凸包，并不投射到另一个目标表面上）。

Connectivity / Partition / Assemble 根据物体的连接性给出 class 属性用于分组；Assemble 再把每组打包成带 s@name 的 Packed Primitive，就是 Bullet 的输入。

相关笔记：[几何节点背后的能量最小化](energy.md)、[Point Cloud 半径查询](pc-query.md)、[SDF 与布尔](sdf-boolean.md)、[连通分量与分岛](connectivity.md)、[实例与复制](instance.md)

> 原笔记：交错之地、Geometry Nodes 目录(待删除)
