<!-- notion-backup | exported 2026-12-22T21:53:32Z | id 4013d28547268148b86ac99effccb944 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268148b86ac99effccb944 as of 2026-11-03T19:03:32.689Z:
<page url="https://app.notion.com/p/4013d28547268148b86ac99effccb944">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d28547268148b86ac99effccb944","分类":"原理","名称":"neighbor（半边）","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
VOP 里的 Neighbor（neighbour）是跟你连着一条边的点

纯拓扑查询

Houdini 的几何体是「点 → 顶点(vertex) → 图元(prim)」三层结构。一个点可以被多个顶点引用（比如网格交点被 4 个面共用）。

<code>neighbour()</code>

1. 找到引用当前点的所有<b>顶点</b>（对应 VEX 的 <code>pointvertices()</code>）；
2. 每个顶点属于某个 prim，在 prim 的顶点环里看它<b>前一个和后一个顶点</b>；
3. 这些前后顶点各自指向的<b>点</b>，就是邻居；去重后返回。

判断是否共享边

在 polygon表面上直接相邻

Houdini 内部维护的就是这套顶点环形链接和 half-edge 结构——<code>vertexnext()</code> / <code>vertexprev()</code>（共享同一点的下一个顶点）和 <code>hedge_*</code> 半边函数族，其实就是把这套邻接表直接暴露给你了。

<b>拉普拉斯平滑 / 属性模糊</b>——把邻居的属性值平均回自己：

```javascript
int nbs[] = neighbours(0, @ptnum);
vector sum = 0;
foreach(int nb; nbs)
    sum += point(0, "Cd", nb);
@Cd = sum / len(nbs);
```

同样的套路还能做：属性沿网格<b>扩散传播</b>（RBD 约束网络里把 <code>active=1</code> 一帧帧传给相邻点）、<b>边界检测</b>（<code>len(neighbours()) < 4</code> 判为边缘点）、法线/曲率估计。

没有半径搜索。和 <code>nearpoints()</code> / <code>pcfind()</code>（走点 BVH）、<code>pcopen()</code>（走 KD-tree 点云）那套不一样，

点云、未焊接的碎片、Facet 打断后的面，彼此都是邻居数为 0 的孤立点；

点与点之间需要连接关系，也就是拓扑。

想用就 <code>Poly Fill</code> 之类把拓扑补上。

性能上

它是 O(邻居数) 的常数级查表，非常廉价；而 <code>nearpoints</code> 要建/查点云树，贵得多。所以只要你的几何是<b>连通网格</b>，做平滑、扩散、松弛一律优先 <code>neighbours()</code>，别用半径搜索去模拟。

如果你问的其实是 <b>Volume VOP / POP 里的 neighbor</b>，那是另一回事（体素靠索引偏移取 6/26 邻域，粒子靠点云半径查询），告诉我具体场景我再展开。

这也是为什么volume vop也可以缝合高度场。

补充一下notion的那个高度场笔记，体素和体素之间也有拓扑关系。

<callout color="gray_bg">
<image source="../assets/4013d28547268148b86ac99effccb944/image_(3).png" />

<image source="../assets/4013d28547268148b86ac99effccb944/image_(2).png" />

<image source="../assets/4013d28547268148b86ac99effccb944/image_(1).png" />

<image source="../assets/4013d28547268148b86ac99effccb944/image.png" />

<p />
</callout>

### 跨几何体最近点查找（来自 Disintegration 笔记）

为几何体 A 的每个点找到几何体 B 中最近的点的 index（数组索引）并存为属性 <code>i@neargrowth</code>。

根据 <code>i@neargrowth</code> 从几何体 B 中用 <code>Point Wrangle</code> 读取属性 <code>custage</code>。

这一类是 <code>nearpoint()</code> 半径/最近点查询，和上面的拓扑 <code>neighbours()</code> 不同，不要求连接关系。
</content>
</page>
