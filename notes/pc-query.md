# Point Cloud 半径查询

Point Cloud 不存边，一个点的"邻居"不是存好的，而是每次用 pcfind() / pcopen() 在半径内临时查出来的；查询的快慢全靠底层的加速结构把大部分无关的点一次性跳过。pcfind() 底层是点 BVH，pcopen() 底层是 KD-tree，两者都在做"半径内最多 k 个最近点"的查找（k 最近邻，k-NN）。

这一点正是 Point Cloud 和 mesh 的根本区别：mesh 的邻居由拓扑存下来，用 neighbours() 查表即可；Point Cloud 没有拓扑，邻域每次都要靠空间查询算出来（见 [几何体的三类数据结构](structures.md)）。所以凡是在 Point Cloud 上做的"邻居运算"（平滑、[拉普拉斯](diffusion.md)、法线估计），第一步都是一次半径查询。各个查询函数分别用哪种结构，总表见 [加速结构与射线求交](accel-ray.md)；半径固定时更省的均匀格子做法见 [空间哈希](spatial-hash.md)。

## 查询过程

BVH 和 KD-tree 是索引结构，k-NN 是跑在这些结构上的查询算法。pcfind 和 pcopen 把两者封装成一个简单接口，过程分三步。

第一步，构建或取出加速结构。对输入的 SOP 点集，pcfind 会构建（或从缓存取出）这个几何体的点 BVH；pcopen 则通过 GVEX_GeoCache::getPCloud 拿到一个由 IMG3D_Manager 管理的 IMG3D_PCloud 对象，它内部用的是 KD-tree。

第二步，在加速结构上搜索：从根往下走，整块整块地剪掉不可能有邻居的区域，只深入检查可能靠近的部分，距离计算次数因此大幅减少。

第三步，返回结果。pcfind 直接返回点号数组；pcopen 把结果存进内部的 Point Cloud 缓存对象，返回一个引用它的句柄，再逐条迭代读取。

## 接口差异：数组 vs 句柄

pcfind 接口简洁，返回整数数组，所以在 Wrangle 里必须用数组接：

```c
int nearpts[] = pcfind(0, "P", @P, radius, maxpts);
```

pcopen 更偏底层，返回一个整数句柄（一个标量，用一个 int 存即可），它指向内存里保存的查询结果，要配合 pciterate / pcimport 遍历：

```c
int handle = pcopen(0, "P", @P, radius, maxpts);
while (pciterate(handle)) {
    pcimport(handle, "attrib", value);
}
```

pcopen 是沿袭渲染时代的接口，有配套的 pcfilter 可以直接对查到的点属性做加权平均；pcfind 没有对应功能，需要自己遍历数组来算。底层结构不同，两者性能也有差别。

## 底层实现：HDK 里看到的结构

pcfind（以及 nearpoints）：在 HDK 里最终调用 GVEX_GeoCache.h 的 getPointTree，返回类型定义为 GVEX_PointTreeType = GEO::PointBVH。GEO::PointBVH 是 PointBVHT<3>，即三维点的 BVH，内部是 UT_BVH<BVH_N>：开启 GEO_BVH_INTERLEAVED 时 BVH_N = 4（四叉），否则为 2（依据 GEO/GEO_BVH.h）。带半径的版本走 getRadTree，返回同一类型（依据 GVEX/GVEX_GeoCache.h）。

```c
static GVEX_PointTreeType* getPointTree(
    VEX_Instance<PREC> &state,
    const char *file,
    const char *group,
    const char *attrib
    );

using GVEX_PointTreeType = GEO::PointBVH;
```

pcopen（以及 pciterate / pcimport / pcnumfound / pcfilter）：走 Point Cloud 纹理缓存，对应类 IMG3D_PCloud，由 IMG3D_Manager 管理，直接对 Point Cloud 文件（.pc 或 .bgeo）做缓存和查询，适合反复访问同一邻域。公开头文件里没有 IMG3D_PCloud，但 libIMG3D.dll 的类型信息里同时有 IMG3D_PCloud、IMG3D_PCKDTree 和 UT_KDTree，说明 Point Cloud 缓存内部是 KD-tree（依据 bin/libIMG3D.dll）。早期 Houdini 的 .pc Point Cloud 文件本质上是一种特殊的图像格式，用"通道"概念存点的属性（原笔记记作扩展名 .tbf）。HDK 里也确实有给 C++ 用的 KD-tree：GEO_PointTreeT 继承 UT_KDTree（依据 GEO/GEO_PointTree.h），但 pcfind 不走它。

```c
static IMG3D_PCloud* getPCloud(VEX_Instance<PREC> &state, const char *file);
```

## 为什么 Point Cloud 也适合用 BVH

经典观念是"Point Cloud 用 KD-tree，多边形用 BVH"，但现代库（Embree、Houdini 底层几何引擎）已转向点 BVH（也叫 AABB 树）。核心想法很简单：一个点就是一个退化的包围盒，min = max = 这个点；叶子是一小撮相邻点的紧凑包围盒。

KD-tree 是二叉树，每次分支只比较一个轴（x 或 y 或 z），用不满 CPU 的宽向量指令。BVH 可以做成多叉（BVH4、BVH8），一个节点存 4 或 8 个子盒，一条 SIMD 指令就能同时测查询球和这几个子盒是否相交。多叉树深度更浅，遍历时内存跳转少，缓存命中率更高。Houdini 的 GEO::PointBVH 是四叉或二叉（见上）。

## pcfind 的遍历：球与盒子的剪枝

建树（点 BVH 的通用做法）：用表面积启发式（SAH）或按 Morton 码排序把点聚成团，自底向上给每个节点算轴对齐包围盒。

查询 pcfind(geometry, "P", Pq, maxdist, maxpoints) 是"球对盒子"的分支限界：

1. 以查询点 Pq 为球心、r = maxdist 为半径做搜索球；维护一个容量为 maxpoints 的最大堆，堆顶是当前已找到的点里最远的那个。
2. 对每个节点的包围盒 [min, max]，先求盒子里离球心最近的点：把球心夹到盒子里，q = clamp(Pq, min, max)（逐轴夹取）。若 |q − Pq|² > r²，整个盒子都在球外，整棵子树直接跳过；否则往下走。
3. 到了叶子，逐点算真实距离 dᵢ。若 dᵢ ≤ r：堆没满就直接放进去；堆满了且 dᵢ 小于堆顶距离，就弹出堆顶、放入新点，并把搜索半径 r 缩小为新的堆顶距离（球越缩越小，后面能剪掉的越多）。
4. 遍历结束，堆里的点按距离从近到远排序，输出 ptnum 数组。

原页面末尾有一张配图（未在此保留）。

> 原笔记：pcfind&pcopen点云查询
