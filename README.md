# 几何笔记库

整理出的 36 篇几何笔记，按两个视角组织：数据结构视角（点云、网格、体积三类，曲线单列）和运算视角（邻域查询、扩散与拉普拉斯、梯度与法线、距离与内外、连通与路径、结构之间的转换、形变）。同一种运算换一种结构，变的只是邻居从哪里来。

打开 index.html 是带对照表和目录的首页；每篇笔记在 notes 文件夹里有一份 Markdown 和一份单文件 HTML，不依赖任何外部服务。

## 运算 × 数据结构

| 运算 | A 点云 | B 网格 | C 曲线 | D 体积 |
| --- | --- | --- | --- | --- |
| **1 邻域查询** 谁是我的邻居 | [点云半径查询](notes/pc-query.md)<br>[空间哈希](notes/spatial-hash.md) | [半边与邻接](notes/mesh-halfedge.md)<br>[加速结构与射线求交](notes/accel-ray.md) | [前后 vertex](notes/curve.md#曲线上的邻居前后-vertex) | [索引坐标与 VEX](notes/volume-index.md)<br>[VDB 树结构](notes/vdb-tree.md)<br>[稀疏网格对比](notes/spgrid.md) |
| **2 扩散与拉普拉斯** 邻居的加权平均减去自己 | [点云上的拉普拉斯](notes/diffusion.md#点云)（补） | [曲面上的拉普拉斯](notes/diffusion.md#网格)<br>[Smooth 与 Relax](notes/energy.md) | [曲线平滑](notes/diffusion.md#曲线)（补） | [卷积与核函数](notes/diffusion.md#体积)<br>[VDB 节点一览](notes/vdb-nodes.md) |
| **3 梯度与法线** 往哪个方向变得最快 | 原笔记缺：点云法线估计 | [面法线、点法线、绕向](notes/gradient-normal.md#网格) | [切线与标架](notes/curve.md#切线与标架polyframe) | [SDF 梯度](notes/gradient-normal.md#体积)<br>[外微分与旋度](notes/exterior.md) |
| **4 距离与内外** 离表面多远、在里还是在外 | [粒子转距离场](notes/particles-to-volume.md) | [winding number](notes/gradient-normal.md#网格)<br>[热方法测地线](notes/diffusion.md#测地线与热方法)（补） | 原笔记缺：点到曲线的距离 | [SDF 与布尔](notes/sdf-boolean.md) |
| **5 连通与路径** 哪些连在一起、怎么走过去 | 原笔记缺 | [连通分量与分岛](notes/connectivity.md)<br>[最短路径](notes/graph.md) | 原笔记缺 | [体积上的连通](notes/connectivity.md#体积上的连通)（补） |
| **6 结构之间的转换** 从一种存法换到另一种 | [点云 → 体积](notes/particles-to-volume.md) | [网格 → 平面 UV](notes/uv.md)<br>[重新划分网格](notes/remesh.md)<br>[网格 → SDF](notes/sdf-boolean.md#网格转-sdf-的三步) | [曲线 → 曲面](notes/curve.md#从曲线到曲面curve-曲面建模polybridge)<br>[NURBS 与 B-Rep](notes/nurbs-brep.md) | 原笔记缺：体积 → 网格 |
| **7 形变与插值权重** 点跟着什么动、按什么比例 | 原笔记缺 | [形变与捕获](notes/deform.md)<br>[能量最小化](notes/energy.md) | [Ramp](notes/curve.md#rampu-当查表输入)<br>[时间曲线 channel](notes/channel.md) | [晶格形变](notes/deform.md) |

标（补）的是原笔记没有、整理时补写的；写着“原笔记缺”的格子还空着。

## 总纲

- 01 [引言](notes/intro.md)：学习原理是为了重新获得对 Houdini 的推导权：知道怎样把一个问题拆解成点、边、面、邻接关系和场，再一步步把流程构建出来。
- 02 [几何体的三类数据结构](notes/structures.md)：几何体的"长相"只有三种存法：点云、网格、体积；它们最关键的区别是"邻居从哪里来"。
- 03 [语境分析](notes/context.md)：Houdini 的几何节点可以按"语境"分成三类：线性代数语境算的是属性数值，图论语境看的是连接关系，离散微分几何语境近似的是连续的几何…
- 04 [几何节点背后的能量最小化](notes/energy.md)：很多几何节点（Smooth、Remesh、UV Flatten、Find Shortest Path、PolyReduce）背后都是"在…
- 05 [局部规则到全局秩序](notes/automaton.md)：局部规则 → 全局秩序，这个结构到处都在。
- 06 [图与数组](notes/graph.md)：图是点加上边；很多数据结构都是对图加了约束的特例，也是为了让某个图算法跑得快而发明出来的。

## 网格

- 07 [网格的半边与邻接](notes/mesh-halfedge.md)：网格的邻居不是搜出来的，而是显式存下来的：两个点之间有没有一条边，写在点、顶点、图元的连接关系里。
- 08 [拓扑与网格合法性](notes/mesh-topology.md)：拓扑是点、边、面之间的连接关系，和点的坐标无关，但它决定网格能不能正确细分、绑定形变、拆 UV。

## 体积

- 09 [VDB 树结构](notes/vdb-tree.md)：VDB 是一棵深度固定、每层很宽的树：最底层的 LeafNode 装 8×8×8 个真体素，上面两层 InternalNode 只负责"…
- 10 [稀疏网格对比](notes/spgrid.md)：在 Houdini 没有任何模块使用 SPGrid。
- 11 [VDB 节点一览](notes/vdb-nodes.md)：这是 Houdini 里 VDB 节点的索引，按用途分组；后半是一张"每个节点背后是哪种核或算子"的对照表，帮你从运算的角度认节点：生成…
- 12 [体积的索引坐标与 VEX](notes/volume-index.md)：体积的每个体素有两套坐标：整数索引 (i, j, k) 和空间位置 @P，两者之间只差一个仿射变换。

## 变换单元

- 13 [实例与复制](notes/instance.md)：变换单元是"引用 + 变换矩阵"：它说的是一份几何体放在哪里、放几份，本身不是第四种几何体。

## 属性层

- 14 [属性存储精度](notes/attr-cast.md)：Attribute Cast 改的是属性的存储宽度，不是算法：FP16 和 FP32 做同一件事的步骤数一样，差别在于每个值占多宽、一次…
- 15 [随机分布与种子](notes/random.md)：随机有两件事要分开想：分布决定"值落在哪儿的概率是什么形状"，种子决定"哪个点拿到哪个随机值"。
- 16 [组就是属性](notes/group.md)：group 本身是属性的一种：打一个组，其实还是在声明一个属性，只是这个属性的作用是打组，每个元素存 0 或 1，表示在不在组里。

## 曲线

- 17 [曲线：参数 u 上的结构与运算](notes/curve.md)：曲线在存储上只是一种"只有边的网格"：点、顶点、图元三层，一个图元按顺序引用一串点。
- 18 [NURBS 与 B-Rep](notes/nurbs-brep.md)：在 CAD 内核里，B-Rep 负责拓扑（谁和谁相连），NURBS 负责几何（每块面、每条边弯成什么形状），两者合起来才能精确定义一个封…
- 19 [时间曲线 channel](notes/channel.md)：channel 就是把参数 u 当成时间的曲线：一条通道是一串随时间采样的 float，CHOP 一次拿到整段时间的数据，所以能像处理曲…

## 运算

- 20 [点云半径查询](notes/pc-query.md)：点云不存边，一个点的"邻居"不是存好的，而是每次用 pcfind() / pcopen() 在半径内临时查出来的；查询的快慢全靠底层的加…
- 21 [空间哈希](notes/spatial-hash.md)：空间哈希就是：把空间切成大小相同的格子，用格子坐标 (i, j, k) 当键，存进一张哈希表，每个格子只记一串落在里面的元素编号。
- 22 [加速结构与射线求交](notes/accel-ray.md)：做空间查询的软件，底下的加速结构业界就那几种：kd-tree/BVH、均匀网格/空间哈希、拓扑邻接表。
- 23 [扩散与拉普拉斯](notes/diffusion.md)：拉普拉斯在所有几何结构上都是同一件事：邻居的加权平均减去自己，Lap(f) = Σ wᵢ (fᵢ − f)；扩散一步就是 f ← f +…
- 24 [梯度与法线](notes/gradient-normal.md)：梯度回答的是"值往哪个方向变得最快"。
- 25 [外微分与旋度](notes/exterior.md)：梯度、旋度、散度在离散网格上是同一个算子 d：按"点 → 边 → 面 → 体"逐级往上，每一级都是"沿边界做带符号的求和"。
- 26 [SDF 与布尔](notes/sdf-boolean.md)：VDB 格式的 SDF 其实是 SDF 的离散的网格表达：实际上用网格存了一组标量场。
- 27 [连通分量与分岛](notes/connectivity.md)：用户的原话："判断几何的拓扑连通性，本质上就是把几何看作一个图，然后在这个图里做连通分量搜索。
- 28 [粒子转体积](notes/particles-to-volume.md)：粒子到体积有两条主线：一条是体素里存到粒子的距离，用它定义表面（距离场）；另一条是体素里存属性值或总量（密度、速度、温度等属性场）。
- 29 [UV 投影](notes/uv.md)：UV 投影是一次"网格 → 平面"的结构转换：把三维网格上每个点的位置，按某种简单形状（平面、圆、圆柱、环面）展开的规则，换算成二维坐标…
- 30 [重新划分网格](notes/remesh.md)：Remesh 的目标是把网格变成"大小接近、角度接近正三角形、边长约等于目标长度 h"的三角形网格，做法是反复跑四个局部小操作：太长的边…
- 31 [形变与捕获](notes/deform.md)：驱动类形变都分两步：先"捕获"，给模型上每个点记下它相对一个简单控制物（规则格子，或一个低模/点笼）的位置；控制物动了以后，再按记下的相…

## VEX

- 32 [VEX 与 VOP 按语义查找](notes/vex-lookup.md)：先问"我要做什么"，再去找函数名：读写属性、空间查询、拓扑邻接、数学映射、分组筛选、数据结构、几何修改，各有一组常用函数。
- 33 [VEX 片段](notes/vex-snippets.md)：这里收的是零散的实用 VEX 片段，每段前一句话说它做什么，代码基本原样保留，只把挤成一行的代码拆开、把明显的错误改掉。

## 迁出

- 34 [交错之地](notes/out-jiaocuo.md)：把 DOP 的概念完全剥掉，只用 SOP 里已有的节点、数据结构和 VEX 来描述，Vellum 和 Bullet 本质上都是包在 So…
- 35 [Detangle](notes/out-detangle.md)：Detangle 是一个能量最小化问题。
- 36 [岩石建模与河曲侵蚀](notes/out-rock.md)：做岩石和地貌时，先按三个尺度拆参考图（大形、中频结构、细节风化），每个尺度提炼出能直接变成程序化参数的量。
