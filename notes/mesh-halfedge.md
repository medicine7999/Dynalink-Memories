# mesh 的半边与邻接

mesh 的邻居不是搜出来的，而是显式存下来的：两个点之间有没有一条边，写在点、顶点、图元的连接关系里。所以 neighbours() 是纯拓扑查询，查表就行，不需要半径；没有边连着，就不算邻居。

VOP 里的 Neighbor（neighbour）是跟你连着一条边的点。纯拓扑查询。它判断的是两个点是否共享边，也就是在 polygon 表面上直接相邻，和两点在空间里离得近不近无关。这正是 mesh 这种结构和 Point Cloud、Volume 的分别所在（见 [几何体的三类数据结构](structures.md)）：Point Cloud 没有连接，邻居只能靠半径搜；Volume 的邻居藏在索引里；mesh 的邻居就是存下来的边。

## 点、顶点、图元三层，以及 neighbours() 怎么查

Houdini 的几何体是「点 → 顶点(vertex) → 图元(prim)」三层结构。一个点可以被多个顶点引用，比如 mesh 交点被 4 个面共用。neighbours() 的查法是三步：先找到引用当前点的所有顶点（对应 VEX 的 pointvertices()）；每个顶点属于某个 prim，在这个 prim 的顶点环里看它前一个和后一个顶点；这些前后顶点各自指向的点就是邻居，去重后返回。

vertexnext() / vertexprev() 走的是"共享同一个点的下一个/上一个顶点"这条链，hedge_* 半边函数族则让你沿着边走（半边的起点、终点、下一条、同一条边的另一侧等）。这些函数就是把这套邻接表直接暴露给你。补一句实现上的事：Houdini 并不另外存一张半边表，一条半边用它起点顶点的编号来表示，hedge_* 是在顶点环和点到顶点的链接上现算出来的（原文写作"内部维护的就是这套顶点环形链接和 half-edge 结构"，这里说得更准确一些）。

## 用法：平滑、扩散、边界

最典型的用法是拉普拉斯平滑或属性模糊，把邻居的属性值平均回自己：

```c
int nbs[] = neighbours(0, @ptnum);
vector sum = 0;
foreach (int nb; nbs)
    sum += vector(point(0, "Cd", nb));
if (len(nbs) > 0)
    @Cd = sum / len(nbs);
```

（原代码没有判断邻居数为 0 的情况，孤立点会除以 0，这里加了判断；point() 前加 vector() 是为了让返回类型明确。）这就是"邻居加权重"的最简单形式，权重全取 1/n，拉普拉斯在 mesh 上就是这么来的，更完整的讨论见 [扩散与拉普拉斯](diffusion.md)。

同样的套路还能做：属性沿 mesh 扩散传播（RBD 约束网络里把 active=1 一帧帧传给相邻点）、边界检测、法线和曲率估计。边界检测原文写的是 len(neighbours()) < 4 判为边缘点，这只在规则的四边面 mesh 上成立，三角 mesh 内部点的邻居数常常是 5、6、7（原文写作"len(neighbours()) < 4 判为边缘点"，这里改正为只适用于规则四边 mesh）；通用的判断是看这个点上有没有只属于一个面的边，也就是某条半边找不到另一侧的同边半边。

## 没有半径搜索

neighbours() 没有半径搜索。它和 nearpoints() / pcfind() / pcopen() 那套完全不一样，后者要先给点建一棵空间树再查（见 [Point Cloud 半径查询](pc-query.md)）。所以 Point Cloud、未焊接的碎片、Facet 打断后的面，彼此都是邻居数为 0 的孤立点。点与点之间需要连接关系，也就是拓扑。想用就 Poly Fill 之类把拓扑补上。

性能上，neighbours() 是 O(邻居数) 的常数级查表，非常廉价；nearpoints 要建/查 Point Cloud 树，贵得多。所以只要几何是连通 mesh，做平滑、扩散、松弛一律优先 neighbours()，别用半径搜索去模拟。

Volume VOP 或 POP 里说的 neighbor 是另一回事：体素靠索引偏移取 6 或 26 邻域（见 [Volume 的索引坐标与 VEX](volume-index.md)），粒子靠 Point Cloud 半径查询。这也是为什么 volume vop 也可以缝合高度场。补充一下那篇高度场笔记，体素和体素之间也有拓扑关系，只不过这种拓扑不用存，规则网格的索引本身就说明了谁挨着谁。

原页末尾有 4 张截图，在原笔记里。

## 对照：跨几何体最近点查找（来自 Disintegration 笔记）

为几何体 A 的每个点找到几何体 B 中最近的点的 index，存为属性 i@neargrowth；然后在 Point Wrangle 里根据 i@neargrowth 从几何体 B 读取属性 custage。这一类是 nearpoint() 最近点查询，和上面的拓扑 neighbours() 不同，不要求连接关系，两份几何之间本来就没有边可走。

> 原笔记：neighbor（半边）
