# 加速结构与射线求交

做空间查询的软件，底下的加速结构业界就那几种：kd-tree/BVH、均匀网格/空间哈希、拓扑邻接表。任何做空间查询的软件都得选一个，趋同是必然的。Houdini 按查询的种类分派不同的结构，射线求交（intersect()、Ray SOP）则统一走 GU_RayIntersect 上懒构建的 BVH。

## 按查询分派结构

pcfind / nearpoints 用点 BVH（GEO::PointBVH）。pcopen / pcopenlod 用递归细分树（kd-tree 风格，带聚合 LOD）。pgfind 用均匀网格 / 空间哈希。minpos / xyzdist 是面向"面上最近位置"的另一套（射线/参数域，返回 primnum + uv）。tet_adjacent / hex_adjacent / neighbours() 是纯拓扑邻接数组，连树都不建。

最后一类尤其值得记：四面体/六面体的邻接就是查表，因为它拓扑规则。跟 neighbours() 是同一类思路——有拓扑就查表，没拓扑才需要空间结构（Point Cloud 为什么只能靠查询，见 [Point Cloud 半径查询](pc-query.md)）。

## pcopen 这一族：自适应递归树与聚合点

pcopen 这一族用的是自适应空间递归树，SideFX 在 pcopenlod 的文档里直接把构造过程写明了：树从一个包住所有点的包围盒开始，递归细分，直到某个节点里的点少于 min_pts（默认 8），此时停止细分、生成叶节点；查询从根节点下降，直到满足某个条件为止。pcopen / pcfilter / pcimport 这一族共用它；pcfind / nearpoints 不走这棵树，底层是点 BVH。

pcopen 下降到底，取真实点。pcopenlod 的内部节点是聚合点（aggregate point）——单个点代表整个子树的平均值；查询时近处的下降到叶，远处的直接吃聚合值，整组点当成一个点处理，这就是官方说的"dramatic performance increases"。它还能按立体角（面积 / 距离²）加权决定要不要继续分裂子节点。pcsampleleaf 在聚合点上做重要度采样，强制下降到一个叶后代。

## pgfind：半径恒定就用格子

pgfind 使用基于网格的加速结构。如果查询半径基本恒定，用那个半径当 divsize，初始化和查询都会更快。kd-tree 建树有成本，半径恒定的场景下均匀网格/空间哈希更划算，所以单独开了一个函数（格子的具体做法见 [空间哈希](spatial-hash.md)）。

## 射线求交：intersect() 与 Ray SOP

VEX 的 intersect() 和 Ray SOP 一样，都通过 GU_RayIntersect 类做射线查询。发射射线的核心调用是 sendRay() / intersectPrim()，它们共用同一套 BVH 遍历逻辑。

这个 BVH 不会在创建多边形时立即生成，而是第一次需要射线查询时才懒构建；建好后被缓存，直到几何体被修改（增删点或拓扑变化）才失效。

Houdini 里"投影"最标准的定义是：沿法线、沿固定方向或取最近距离，把点投到另一几何体的表面上。前两种是射线求交，最后一种是最近点查询（xyzdist / minpos），Ray SOP 的 Minimum Distance 模式就是后者。

> 原笔记：加速结构、Ray/Intersect
