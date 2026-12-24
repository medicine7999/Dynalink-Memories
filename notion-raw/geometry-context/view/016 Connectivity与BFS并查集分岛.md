<!-- notion-backup | exported 2026-12-23T01:35:58Z | id 4013d2854726817cb873ccef9d0b2940 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726817cb873ccef9d0b2940 as of 2026-11-03T18:48:50.886Z:
<page url="https://app.notion.com/p/4013d2854726817cb873ccef9d0b2940">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726817cb873ccef9d0b2940","分类":"原理","名称":"<b>Connectivity与</b>BFS并查集分岛","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Houdini 中的几何体连通性分析（如使用 Connectivity SOP 节点生成 <code>class</code> 属性，并基于此进行区分着色）与物理求解器中的分岛算法在底层的图论模型和算法实现上完全一致。

先有底层的图论模型，后将无向图的连通分量概念引入刚体动力学 ，并将其封装定名为约束岛 (Constraint Islands)

- <b>图的构建</b>：将物理求解系统抽象为无向图 $G = (V, E)$。顶点 $V$ 代表物理实体（粒子、刚体或软体顶点），边 $E$ 代表实体间的约束条件或碰撞接触。
- <b>分岛算法 (Island Partitioning)</b>：通过广度优先搜索 (BFS) 或并查集 (Union-Find) 算法遍历图 $G$，提取出所有独立的连通分量 (Connected Components)。每个连通分量即为一个“碰撞岛”或“约束岛”。
- <b>数学解耦与并行计算</b>：因为不同岛之间不存在交集（即没有共享的顶点和边），系统的全局求解矩阵（例如雅可比矩阵）会呈现严格的块对角 (Block-diagonal) 结构。

<b>连通分量计算 (Connected Components)</b>：

Houdini 的 Connectivity 节点在底层执行 BFS（广度优先搜索）或 Union-Find（并查集）算法。

### 1. 基于面元遍历的并查集 (Union-Find) 算法

这是 HDK 中处理静态拓扑分岛或大规模约束合并时最高效的代数方法。算法无需预先建立点到点的直接无向图邻接表。

- <b>数据初始化</b>：
  <p>
  分配一个长度为 <code>GA_Detail::getNumPoints()</code> 的数组 $P$。
  </p>

  <p>
  初始状态下，对于所有的点 $i \in V$，其根节点指向自身：$P[i] = i$。
  </p>
- <b>执行逻辑 (HDK </b><b><code>GU_Detail</code></b><b> 层面)</b>：
  1. 遍历所有面元或约束线段 (Primitives, <code>GA_Primitive</code>)。
  2. 对于当前面元 $prim_k$，获取其包含的所有顶点对应的点偏移量集合 $V_k = \{v_{k,1}, v_{k,2}, ..., v_{k,n}\}$。
  3. 选取 $v_{k,1}$ 作为基准点，依次将其与 $v_{k,2}$ 到 $v_{k,n}$ 执行 $Union$ 操作。
- <b>数学定义</b>：
  <p>
  $Find(x)$ 操作包含路径压缩 (Path Compression) 以保证近似 $O(1)$ 的均摊时间复杂度：
  </p>

$$
Find(x) = \begin{cases} x, & \text{if } P[x] = x \\ Find(P[x]), & \text{if } P[x] \neq x \end{cases}
$$

并在递归返回时更新 $P[x]$。

$Union(x, y)$ 操作合并两个子集：

$$
P[Find(x)] = Find(y)
$$

- <b>后处理</b>：
  <p>
  遍历所有点，计算 $Find(i)$，具有相同根节点的点即属于同一个连通分量，分配相同的整数 ID。
  </p>

### 2. 基于点邻接关系的广度优先搜索 (BFS)

当需要局部查询、计算测地距离 (Geodesic distance) 或在 VEX 中动态追踪连接关系时，采用 BFS 算法。VEX 中的 <code>neighbours()</code> 函数和 HDK 中的点邻接查询即封装了此逻辑。

- <b>底层数据依赖</b>：
  <p>
  需要底层维持点到面元的反向查找表。HDK 的 <code>GA_Topology</code> 默认维护此关系。
  </p>
- <b>执行逻辑</b>：
  1. 选取未被标记的起始点 <code>pt_offset</code>，将其推入队列 $Q$，并记录其连通分量 ID。
  2. 当 $Q \neq \emptyset$ 时，出队当前点 $p_i$。
  3. 通过 <code>GA_Topology</code> 查询包含 $p_i$ 的所有面元。
  4. 遍历这些面元上的所有顶点，利用布尔数组或 Hash Set 过滤得到去重后的直接邻接点集合 $N(p_i)$。
  5. 对于 $N(p_i)$ 中未被标记的点 $p_j$，分配相同的 ID，推入 $Q$ 并打上标记。
  6. 重复步骤 2-5 直至 $Q$ 为空，提取出一个完整的碰撞岛或约束网络岛。

在图论层面执行分岛算法（提取极大连通子图），在数值线性代数中等价于<b>矩阵的块对角化 (Block-Diagonalization)</b> 或<b>矩阵重排 (Matrix Reordering)</b>。

当图算法通过 BFS 或并查集计算出各顶点所属的岛屿 ID 后，求解器根据这些 ID 对全局索引进行排序。这在代数上等价于构造一个置换矩阵 (Permutation Matrix) $P$ 并执行基变换：

$$
P A P^T = \begin{bmatrix} A_{1} & 0 & \dots & 0 \\ 0 & A_{2} & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & A_{k} \end{bmatrix}
$$

其中，$A_{k}$ 为第 $k$ 个约束岛内部的非零子矩阵。非对角块位置全为 $0$，通过代数证明了各个 $A_{k}$ 对应的子方程组是完全独立且可以并发求解的。
</content>
</page>
