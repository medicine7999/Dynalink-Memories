<!-- notion-backup | exported 2026-12-23T01:36:27Z | id 2553d285472680b480e9c29b65daf165 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d285472680b480e9c29b65daf165 as of 2026-11-03T21:26:16.389Z:
<page url="https://app.notion.com/p/2553d285472680b480e9c29b65daf165" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-809b-9740-007a2ac87d54">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d285472680b480e9c29b65daf165","分类":"原理","名称":"pcfind&pcopen点云查询 ","来源":"","状态":"Volume"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-809b-9740-007a2ac87d54","name":"volume","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/7c03e04d-43a7-42ca-8c5e-7efc52fb6d5e/volume.svg"}}</iconMetadata>
<content>
# 查询过程与 k-NN 算法

<b>BVH</b> 和 <b>KD-tree</b> 是用于快速查找的<b>索引结构</b>,<b>k-NN</b> 是运行在这些结构之上的<b>查询算法</b>。<code>pcfind</code> 和 <code>pcopen</code> 无论底层使用何种数据结构,最终都实现<b>k 最近邻搜索</b>(k-Nearest Neighbors,简称 k-NN)——在给定点集内找到距离查询点最近的 k 个点。这两个函数将索引结构和查询算法封装起来,通过简洁的接口为用户提供高效的最近邻查询功能。

1. <b>构建或获取加速结构</b>：调用 <code>pcfind</code> 或 <code>pcopen</code> 时,Houdini 首先为目标点集合准备加速查询的数据结构。对于已存在的几何(如输入的 SOP 点集),<code>pcfind</code> 会构建(或从缓存获取)该几何的 BVH 树。<code>pcopen</code> 则通过 <code>GVEX_GeoCache::getPCloud</code> 拿到一个由 IMG3D\_Manager 管理的 <code>IMG3D_PCloud</code> 对象，它内部用的是 KD-tree（见下文）。
2. <b>执行 k-NN 搜索</b>：在加速结构上调用 k-NN 搜索算法,找到查询位置指定半径内最近的最多 k 个点。加速结构快速跳过大部分无关点,只深入检查可能邻近的区域,大幅减少距离计算次数。
3. <b>返回查询结果</b>：<code>pcfind</code> 直接返回找到的点索引数组;<code>pcopen</code> 将结果存入内部的点云缓存对象,并返回引用该对象的句柄。通过这个句柄可以逐条迭代访问找到的点及其属性。

# 接口差异：数组/句柄

- 由于底层加速结构的差异,<code>pcfind</code> 和 <code>pcopen</code> 在性能上存在差别。<code>pcfind</code> 底层是点 BVH；<code>pcopen</code> 的点云缓存是 KD-tree。<code>pcopen</code> 支持一些额外功能,如 <code>pcfilter</code>。
- <b><code>pcfind</code></b>：接口简洁,直接返回<b>整数索引数组</b>,给出邻近点的点号列表。例如,在 Point Wrangle 中使用 <code>pcfind</code> 时,需要将结果赋值给数组变量：<code>int nearpts[] = pcfind(0, "P", @P, radius, maxpts);</code>。由于返回多个点索引(而非单一值),必须用数组承接结果。
- <b><code>pcopen</code></b>：更偏底层,返回一个<b>点云句柄(handle)</b>,即整数 ID,用于引用检索到的点集合。典型流程是：获得句柄后,配合 <code>pciterate</code> 和 <code>pcimport</code> 遍历和提取属性。例如：<code>int handle = pcopen(0, "P", @P, radius, maxpts);</code>,然后在循环中使用 <code>while(pciterate(handle)) { pcimport(handle, "attrib", value); }</code>。这个句柄本质上是指向内存中保存的点云查询结果的引用。<code>pcopen</code> 还有配套函数,如 <b><code>pcfilter</code></b> 可直接对查询到的点属性做加权平均。这些功能在 <code>pcfind</code> 接口中没有直接对应(使用 <code>pcfind</code> 时需自行遍历结果数组来实现类似计算)。

# 底层实现机制：HDK 加速结构对比

Houdini 在实现这些点云查询函数时,使用了不同的底层数据结构来加速空间查询。这些细节可在 <b>Houdini Development Kit (HDK)</b> 中看到：

- <b><code>pcfind</code></b>：底层采用<b>层次包围体</b>结构,即 <b>BVH (Bounding Volume Hierarchy)</b> 来加速查询。在 HDK 源码中,<code>pcfind</code> 最终调用 <code>GVEX_GeoCache.h</code> 中的 <code>getPointTree</code> 函数,该函数返回的类型被定义为 <code>GVEX_PointTreeType = GEO::PointBVH</code>。<code>GEO::PointBVH</code> 实际上是 <code>PointBVHT&lt;3&gt;</code> 类型,是一个三维点的 BVH 树。它内部是 <code>UT_BVH&lt;BVH_N&gt;</code>：开启 <code>GEO_BVH_INTERLEAVED</code> 时 BVH\_N = 4，即四叉；否则为 2（依据：GEO/GEO\_BVH.h）。带半径的版本走 <code>getRadTree</code>，返回同一类型（依据：GVEX/GVEX\_GeoCache.h）。BVH 将点按空间位置组织到层级包围盒中,快速剪枝与查询无关的区域,大幅提高邻域搜索效率。
- <b><code>pcopen</code></b><b>(以及 </b><b><code>pciterate</code></b><b>/</b><b><code>pcimport</code></b><b> 等)</b>：底层使用<b>点云纹理缓存</b>机制,对应的类为 <b><code>IMG3D_PCloud</code></b>。在 VEX 中调用 <code>pcopen</code> 时,Houdini 通过 <code>GVEX_GeoCache.h</code> 中的 <code>getPCloud</code> 函数获取 <code>IMG3D_PCloud</code> 对象。该对象由 Houdini 的 <b>IMG3D\_Manager</b> 管理,直接对点云文件(如 <code>.pc</code> 点云文件或 <code>.bgeo</code> 几何)进行缓存和查询。公开头文件里没有 <code>IMG3D_PCloud</code>，但 libIMG3D.dll 的类型信息里同时有 <code>IMG3D_PCloud</code>、<code>IMG3D_PCKDTree</code> 和 <code>UT_KDTree</code>，说明点云缓存内部用的是 KD-tree（依据：bin/libIMG3D.dll）。早期 Houdini 使用的 <code>.pc</code> 点云文件本质上是一种特殊的<b>图像格式</b>(扩展名 <code>.tbf</code>),带有"通道"(channel)概念来存储点的属性。

## pcfind 及 nearpoints 的实现

- <b><code>pcfind</code></b> 直接返回结果数组,底层使用 <b>BVH 作为数据结构</b>。
- <b>BVH(Bounding Volume Hierarchy)</b> 是加速空间查询的<b>数据结构</b>,按层级包围盒组织点云,快速剪枝无关区域。
- <b>pcfind 需要声明数组</b>：<code>pcfind</code> 返回多个点的索引,类型为整数数组。因此在 Wrangle 中必须用数组变量接收结果,例如 <code>int pts[] = pcfind(...);</code>。而 <code>pcopen</code> 返回的是整数句柄,属于标量值,用一个 int 即可存储。

<code>GEO::PointBVH</code> 是一种 <b>Bounding Volume Hierarchy (BVH)</b>——基于层次包围盒的空间加速结构。

在 VEX 实现中,调用的函数是：

```c++
static GVEX_PointTreeType* getPointTree(
    VEX_Instance&lt;PREC&gt; &state,
    const char *file,
    const char *group,
    const char *attrib
    );
```

<code>GVEX_PointTreeType</code> 在同一文件中被定义为：

```c++
using GVEX_PointTreeType = GEO::PointBVH;
```

## pcopen 的实现

- <b>pcopen</b> 使用 <b>IMG3D\_PCloud</b>，内部是 KD-tree（<code>IMG3D_PCKDTree</code>）。
- <b><code>pcopen</code></b> 是沿袭渲染时代的接口,返回句柄需迭代访问,底层依赖点云缓存 <code>IMG3D_PCloud</code>。

<b>pcopen(及 pciterate/pcimport/pcnumfound 等点云文件查询)</b>

对应的缓存接口是：

```c++
static IMG3D_PCloud* getPCloud(VEX_Instance&lt;PREC&gt; &state,const char *file);
```

- <code>IMG3D_PCloud</code> 是点云的缓存容器，由 <code>GVEX_GeoCache</code> 缓存后供 <code>pciterate</code>、<code>pcfilter</code> 等后续查询使用，适合反复访问同一邻域。它内部持有 KD-tree（<code>IMG3D_PCKDTree</code>，依据：bin/libIMG3D.dll）。HDK 里确实有 KD-tree：<code>GEO_PointTreeT</code> 继承 <code>UT_KDTree</code>（依据：GEO/GEO\_PointTree.h），但那是给 C++ 端用的，<code>pcfind</code> 不走它。

---

# 〔并入自：PCFIND〕

<code>pcfind</code> 利用 BVH（准确地说是 <b>Point BVH / AABB Tree</b>）来做近邻检测在现代计算架构中完全科学，且在现代 CPU/GPU 架构下通常比经典 KD-Tree 性能更优。

### 1. 为什么“点云”也能且更适合用 BVH

经典观念认为“点云用 KD-Tree，多边形用 BVH”，但现代高性能计算库（如 Intel Embree、Houdini 底层几何引擎）已全面转向 <b>Point BVH</b>：

- <b>SIMD 矢量化指令优势</b>：
  - <b>KD-Tree</b> 是二叉树，每次分支比较只有 1 维（\$x\$ 或 \$y\$ 或 \$z\$），无法充分利用 CPU 的 AVX-512 或 GPU 的宽矢量单元。
  - <b>BVH</b> 可以构建为多叉树（如 <b>BVH4</b> 或 <b>BVH8</b>），每个节点存 4 个或 8 个子包围盒（AABB）。通过一条 SIMD 指令即可并行测试查询球与 8 个子 AABB 的重叠关系。Houdini 的 <code>GEO::PointBVH</code> 是四叉或二叉（见上文）。
- <b>内存紧凑性与 Cache 命中率</b>：
  - 多叉 BVH 的树深度远低于 KD-Tree，遍历时内存跳转次数少，CPU 缓存命中率更高。
- <b>点作为退化的 AABB</b>：
  - 单个点 \$P(x,y,z)\$ 在数学上就是 \$\\text\{min\} = \\text\{max\} = (x,y,z)\$ 的退化 AABB；叶子节点则是由一组邻近点构成的紧凑 AABB。

### 2. <code>pcfind</code> 的底层原理与遍历机制

<code>pcfind(geometry, 'P', P_query, maxdist, maxpoints)</code> 的核心是<b>基于球体与 AABB 距离测试的分支限界（Branch and Bound）遍历</b>。

<b>构建阶段（Build Phase）</b>（Point BVH 的通用做法）：

1. 读取点集 \$P\$，使用 <b>SAH（Surface Area Heuristic，表面积启发式）</b> 或 Morton 码（LBVH）将空间中的点聚类。
2. 自底向上生成每个节点的多轴对齐包围盒（AABB），形成一颗 Point BVH 树。

<b>查询阶段（Query Phase）：</b>

1. <b>初始化</b>：以待查询点 \$P\_\{query\}\$ 为球心，输入的最大半径 \$R\_\{max\} = \\text\{maxdist\}\$ 为半径构建搜索球。维护一个最大堆（Max-Heap / Priority Queue）存储最近点，堆的最大容量为 \$\\text\{maxpoints\}\$。
2. <b>树遍历与包围盒求距（Pruning / Culling）</b>：
   - 计算 \$P\_\{query\}\$ 到当前 BVH 节点 AABB 的<b>最短欧几里得距离平方</b> \$d\_\{box\}\^2\$：
     <p>
     \$\$d\_\{box\}\^2 = \\sum\_\{i \\in \\\{x,y,z\\\}\} \\left( \\max(0, \\text\{AABB\}\_\{min\}\[i\] - P\_q\[i\])\^2 + \\max(0, P\_q\[i\] - \\text\{AABB\}\_\{max\}\[i\])\^2 \\right)\$\$
     </p>
   - <b>剪枝判定</b>：如果 \$d\_\{box\}\^2 > R\_\{current\}\^2\$，说明整个子树的所有点都落在搜索范围外，直接跳过（Prune）该分支。
3. <b>叶子节点遍历与堆更新</b>：
   - 当遍历到叶子节点时，计算 \$P\_\{query\}\$ 与叶子内每个点 \$P\_i\$ 的实际距离 \$d\_i\$。
   - 若 \$d\_i \\le R\_\{current\}\$：
     - 如果堆未满，直接插入 \$P\_i\$。
     - 如果堆已满，且 \$d\_i \< \\text\{[Heap.top](http://Heap.top)()\}\$，则弹出堆顶的最大距离点，插入 \$P\_i\$，并将当前动态搜索半径 \$R\_\{current\}\$ 缩小为新的堆顶距离。
4. <b>输出</b>：遍历完成后，堆中的点按距离升序排列，输出对应的 <code>ptnum</code> 数组。

<image source="../assets/2553d285472680b480e9c29b65daf165/image.png" />
</content>
</page>
