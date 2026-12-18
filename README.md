# 几何笔记库

36 篇几何笔记，按两个视角组织：数据结构视角（Point Cloud、mesh、Volume 三类，曲线单列）和运算视角。同一种运算换一种结构，变的只是邻居从哪里来。

打开 index.html 是首页；每篇笔记在 notes 文件夹里有一份 Markdown 和一份单文件 HTML。

## 运算 × 数据结构

| 运算 | Point Cloud | mesh | 曲线 | Volume |
| --- | --- | --- | --- | --- |
| **邻域查询** | [Point Cloud 半径查询](notes/pc-query.md)<br>[空间哈希](notes/spatial-hash.md) | [半边与邻接](notes/mesh-halfedge.md)<br>[加速结构与射线求交](notes/accel-ray.md) | [前后 vertex](notes/curve.md#曲线上的邻居前后-vertex) | [索引坐标与 VEX](notes/volume-index.md)<br>[VDB 树结构](notes/vdb-tree.md)<br>[稀疏网格对比](notes/spgrid.md) |
| **扩散与拉普拉斯** | [Point Cloud 上的拉普拉斯](notes/diffusion.md#point-cloud) | [曲面上的拉普拉斯](notes/diffusion.md#mesh)<br>[Smooth 与 Relax](notes/energy.md) | [曲线平滑](notes/diffusion.md#曲线) | [卷积与核函数](notes/diffusion.md#volume)<br>[VDB 节点一览](notes/vdb-nodes.md) |
| **梯度与法线** |  | [面法线、点法线、绕向](notes/gradient-normal.md#mesh) | [切线与标架](notes/curve.md#切线与标架polyframe) | [SDF 梯度](notes/gradient-normal.md#volume)<br>[外微分与旋度](notes/exterior.md) |
| **距离与内外** | [粒子转距离场](notes/particles-to-volume.md) | [winding number](notes/gradient-normal.md#mesh)<br>[热方法测地线](notes/diffusion.md#测地线与热方法) |  | [SDF 与布尔](notes/sdf-boolean.md) |
| **连通与路径** |  | [连通分量与分岛](notes/connectivity.md)<br>[最短路径](notes/graph.md) |  | [Volume 上的连通](notes/connectivity.md#volume-上的连通) |
| **结构之间的转换** | [Point Cloud → Volume](notes/particles-to-volume.md) | [mesh → 平面 UV](notes/uv.md)<br>[重新划分 mesh](notes/remesh.md)<br>[mesh → SDF](notes/sdf-boolean.md#mesh-转-sdf-的三步) | [曲线 → 曲面](notes/curve.md#从曲线到曲面curve-曲面建模polybridge)<br>[NURBS 与 B-Rep](notes/nurbs-brep.md) |  |
| **形变与插值权重** |  | [形变与捕获](notes/deform.md)<br>[能量最小化](notes/energy.md) | [Ramp](notes/curve.md#rampu-当查表输入)<br>[时间曲线 channel](notes/channel.md) | [晶格形变](notes/deform.md) |

## 总纲

- [引言](notes/intro.md)
- [几何体的三类数据结构](notes/structures.md)
- [语境分析](notes/context.md)
- [几何节点背后的能量最小化](notes/energy.md)
- [局部规则到全局秩序](notes/automaton.md)
- [图与数组](notes/graph.md)

## mesh

- [mesh 的半边与邻接](notes/mesh-halfedge.md)
- [拓扑与 mesh 合法性](notes/mesh-topology.md)

## Volume

- [VDB 树结构](notes/vdb-tree.md)
- [稀疏网格对比](notes/spgrid.md)
- [VDB 节点一览](notes/vdb-nodes.md)
- [Volume 的索引坐标与 VEX](notes/volume-index.md)

## 变换单元

- [实例与复制](notes/instance.md)

## 属性层

- [属性存储精度](notes/attr-cast.md)
- [随机分布与种子](notes/random.md)
- [组就是属性](notes/group.md)

## 曲线

- [曲线：参数 u 上的结构与运算](notes/curve.md)
- [NURBS 与 B-Rep](notes/nurbs-brep.md)
- [时间曲线 channel](notes/channel.md)

## 运算

- [Point Cloud 半径查询](notes/pc-query.md)
- [空间哈希](notes/spatial-hash.md)
- [加速结构与射线求交](notes/accel-ray.md)
- [扩散与拉普拉斯](notes/diffusion.md)
- [梯度与法线](notes/gradient-normal.md)
- [外微分与旋度](notes/exterior.md)
- [SDF 与布尔](notes/sdf-boolean.md)
- [连通分量与分岛](notes/connectivity.md)
- [粒子转 Volume](notes/particles-to-volume.md)
- [UV 投影](notes/uv.md)
- [重新划分 mesh](notes/remesh.md)
- [形变与捕获](notes/deform.md)

## VEX

- [VEX 与 VOP 按语义查找](notes/vex-lookup.md)
- [VEX 片段](notes/vex-snippets.md)

## 迁出

- [交错之地](notes/out-jiaocuo.md)
- [Detangle](notes/out-detangle.md)
- [岩石建模与河曲侵蚀](notes/out-rock.md)
