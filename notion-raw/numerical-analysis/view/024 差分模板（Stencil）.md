<!-- notion-backup | exported 2026-12-22T21:47:59Z | id 4013d285472681418358cdf04c14a7bd -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681418358cdf04c14a7bd as of 2026-11-03T15:43:07.637Z:
<page url="https://app.notion.com/p/4013d285472681418358cdf04c14a7bd">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681418358cdf04c14a7bd","主题":"离散化·对流·时间积分","名称":"差分模板（Stencil）"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
差分模板（stencil）：算一个格点时要读哪些邻居、每个邻居乘什么系数。五点（2D）/ 七点（3D）模板就是离散拉普拉斯，系数矩阵的图论视角见 <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>；九点模板多了对角邻居。它在扩散 / 黏性里的用法见 <mention url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de">Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）</mention>，在压力投影里的用法见 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>。

<callout color="yellow_bg">
注意区分两件事：本页讲的“差分模板（stencil）”是数学概念；而 microsolver 上的 <b>Stencil Field 参数</b>是另一回事——它是一个遮罩，只在值大于 0.5 的体素上执行该节点的计算，没给就全域计算（见 <mention url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a">Gas Project Non Divergent Multigrid</mention> 的参数表）。
</callout>

## 1. 内存读取单位

计算内核遍历网格时，不是一次处理一个孤立体素，而是按模板的形状去取数据。

- 3D 七点模板：1 次中心读取 + 6 次邻居读取。
- 在一维连续数组里，7 个点的偏移是 <code>i</code>、<code>i±1</code>（X）、<code>i±RowSize</code>（Y）、<code>i±SliceSize</code>（Z）。Y、Z 方向的邻居在内存里离得很远，所以缓存命中率主要被这两个方向拖累。

## 2. 矩阵的一行

在隐式求解（压力投影、Gas Viscosity）里，每处理一个中心体素，就等于生成稀疏矩阵的一行：

$$
p_{x-1} + p_{x+1} + p_{y-1} + p_{y+1} + p_{z-1} + p_{z+1} - 6p_c = \Delta x^2 \cdot \text{rhs}_c
$$

所有激活体素的这一行叠起来，就是 $A\,x = b$。网格中材料各向异性或系数悬殊时，这个矩阵会变成高条件数的病态矩阵。

## 3. MAC 网格上各个算子用的模板

| 算子 | 模板 | 说明 |
| --- | --- | --- |
| 散度 $\nabla\cdot\mathbf u$ | 中心两侧的面速度差 | $\frac{u_{i+1/2}-u_{i-1/2}}{\Delta x} + \dots$ |
| 压力梯度 $\nabla p$ | 面两侧的中心压力差 | $\frac{p_{i+1}-p_i}{\Delta x}$ 落在面 $i+\tfrac12$ 上 |
| 拉普拉斯 $\nabla^2 p$ | 七点 | 中心 + 6 个邻居 |
| 平流插值 | 八点 | 三线性插值周围 8 个体素 |

<b>校正</b>：MAC 网格上的压力梯度不是中心差分 $\frac{p_{i+1}-p_{i-1}}{2\Delta x}$。梯度是相邻两个中心压力直接相减，正好落在它们之间的面上，这正是交错网格的好处；中心差分是同位网格的写法，会漏掉棋盘格模式。

## 4. 遮罩场怎么介入模板

- <b>collision / collisionweight</b>：模板碰到固体时，那个方向的系数被截断或按比例缩小，在代数层面实现不穿透条件。
- <b>active</b>：决定在哪些区块上执行模板计算，背景体素直接跳过。OpenVDB 的稀疏拓扑本身就是一个宏观的“激活遮罩”。
- <b>mask / control</b>：作为逐体素的混合权重，$q_{new} = q_{old} + (q_{calc} - q_{old})\cdot m$，控制局部滤波或耗散的强度。

## 术语约定

| 层级 | 推荐术语 | 常用说法 | 用法规则 |
| --- | --- | --- | --- |
| <b>数值方法层</b> | <b>差分模板 / Stencil</b> | 差分算子、离散算子、Stencil 模板 | 建议：在 CFD 语境里用 <b>差分模板（Stencil）</b>，需要表示线性映射时再说“离散算子”。不要和“空间导数算子”混用。 |
| <b>数值方法层</b> | <b>离散算子（离散拉普拉斯等）</b> | 拉普拉斯算子离散后、离散拉普拉斯矩阵 | 这个专门指“已经差分完得到的矩阵/线性算子”。放在<b>数值方法层</b>，不要误当“数学上的 ∇²”。 |
</content>
</page>
