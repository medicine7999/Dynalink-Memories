# VEX 与 VOP 按语义查找

先问"我要做什么"，再去找函数名：读写属性、空间查询、拓扑邻接、数学映射、分组筛选、数据结构、几何修改，各有一组常用函数。VEX 是表达式语言，VOP 是用节点连线构造程序的图形网络，Houdini 把 VOP 网络编译成 VEX；两者相关但不是一一对应：VOP 节点不一定有同名 VEX 函数，VEX 函数也不一定有对应节点（[VEX 文档](https://www.sidefx.com/docs/houdini/vex)、[VOP 节点索引](https://www.sidefx.com/docs/houdini/nodes/vop/index.html)）。

向量和数值运算可以跨几何与着色场景复用；属性读取、几何操作以及哪些函数可用，则受 VEX 执行上下文影响（[VEX 函数索引](https://www.sidefx.com/docs/houdini/vex/functions)）。

## 按问题查 VEX

| 要做什么 | 常见函数 / 写法 | 关键区别 |
| --- | --- | --- |
| 读写属性 | `@P`、`@N`；`point()`、`prim()`、`vertex()`、`detail()`、`attrib()`；`setpointattrib()` 等 | `@P` 是绑定属性的变量，不是函数；`primintrinsic()` / `detailintrinsic()` 读取内置属性。 |
| 查找空间位置 | `nearpoint()`、`nearpoints()`、`pcfind()`、`xyzdist()`、`minpos()`、`intersect()` | `pcfind()` 直接返回结果；`pcopen()` 返回句柄，再用 `pciterate()` / `pcimport()` 逐项读取（见 [Point Cloud 半径查询](pc-query.md)）。 |
| 查拓扑邻接 | `neighbours()`、`neighbourcount()`、`polyneighbours()`、`vertexnext()` | 查的是 mesh 连接关系，不是空间半径内的近邻（见 [mesh 的半边与邻接](mesh-halfedge.md)）。 |
| 做数学与变换 | `dot()`、`cross()`、`length()`、`normalize()`；矩阵与四元数运算 | 适合向量、方向、旋转和坐标变换；相关线性代数见原笔记里的"向量的积：点积、外积、叉积"和"矩阵：由线性映射规则推出的结构与变换编码"两页。 |
| 重映射与插值 | `fit()`、`fit01()`、`efit()`、`clamp()`、`smooth()`、`chramp()`、`spline()`、`lerp()`、`slerp()` | `fit` 改变数值区间；`chramp` / `spline` 按曲线映射；插值在已知值之间求值。 |
| 分组与筛选 | `inpointgroup()`、`setpointgroup()`、`expandpointgroup()`；比较、逻辑与 `if` | mask 是数值选择信号；group 是几何元素集合（见 [组就是属性](group.md)）。Connectivity / Cluster SOP 是节点，不是 VEX 函数。 |
| 创建或修改几何 | `addpoint()`、`addprim()`、`removeprim()`、`setpointattrib()` 等 | 几何写入与普通数值计算不同；要区分属性赋值、拓扑修改和 SOP 节点操作。 |
| 处理数组、字符串与字典 | `append()`、`find()`、`slice()`、`split()`、`sprintf()`、`keys()` | 这是数据组织与检索，不属于向量运算；VEX 函数索引按这些类型另有分类。 |
| 生成程序化信号 | `rand()`、`noise()`、`curlnoise()` | 随机值、连续噪声与向量场是不同用途；注意输入坐标、时间和上下文。 |
| 测量几何 | `distance()`、`getbbox()`、`primarclen()`、`surfacedist()` | 函数负责取值或计算；Measure SOP 等节点负责把测量流程封装成几何操作。 |

## VOP 节点层

| 节点用途 | 代表节点 | 读法 |
| --- | --- | --- |
| 算术与向量 | Add、Multiply、Length、Dot Product、Cross Product | 把基础表达式拆成可视化运算。 |
| 区间与曲线 | Fit Range、Mix / Lerp、Ramp、Bias、Gain | 节点名不保证存在同名 VEX 函数；例如 Bias / Gain 是 VOP 节点。 |
| 比较与分支 | Compare、And、Or、Not、Switch | 生成条件、选择或分支信号。 |
| 属性与上下文 | Bind、Global Variables、Attribute VOP 的输入/输出节点 | 从当前网络上下文取得数据，再把结果写回。 |
| 矩阵与旋转 | 构造、拆分、转换矩阵或四元数的节点 | 具体节点名随网络类型而异，先确认其输入输出类型。 |

## 使用时记住

先问它处理什么，再找名字：数据读写、空间查询、数学映射、分组筛选、数据结构、几何修改。

区分四种对象：VEX 函数、VEX 变量（如 `@P`）、VOP 节点、SOP 节点；它们可以协作，但不能混称。

核对上下文与版本：VEX 函数是否可用取决于执行上下文；完整名称、签名和限制以 Houdini 22 函数索引为准。本页是语义地图，不是完整函数清单；索引还覆盖数组、属性、几何、数学、字符串、USD 等更多类别。实际用法的片段见 [VEX 片段](vex-snippets.md)。

> 原笔记：VEX 与 VOP：按语义查找
