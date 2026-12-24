<!-- notion-backup | exported 2026-12-23T01:40:29Z | id 2283d28547268052ac27d7e03a4d3348 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2283d28547268052ac27d7e03a4d3348 as of 2026-10-27T14:00:24.972Z:
<page url="https://app.notion.com/p/2283d28547268052ac27d7e03a4d3348">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2283d28547268052ac27d7e03a4d3348","主题":"PDE·算子·约束","名称":"<b>泊松方程Poisson Equation</b>"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
泊松方程 $\Delta u = f$（$\Delta = \nabla^2$，$u$ 未知，$f$ 已知源项）是<b>二阶、线性、椭圆型</b> PDE。$f = 0$ 时就是拉普拉斯方程。

- <b>线性</b>：叠加原理成立，$\Delta(\alpha u_1 + \beta u_2) = \alpha\Delta u_1 + \beta\Delta u_2$。
- <b>椭圆</b>：描述稳态，解全局耦合：任意一点都受整个区域的边界和源项影响。所以离散后必须解一个全局线性方程组，不能像对流那样逐点局部推进。分类见 <mention url="https://app.notion.com/p/2283d2854726803b83a2fd022759e8ed">PDE分类（阶数、线性和双曲/抛物/椭圆）</mention>。

## 离散：从 PDE 到拉普拉斯矩阵

1D 三点差分：

$$
\frac{u_{i-1} - 2u_i + u_{i+1}}{h^2} = f_i
\quad\Rightarrow\quad
\frac{1}{h^2}\begin{bmatrix} -2 & 1 & & \\ 1 & -2 & 1 & \\ & \ddots & \ddots & \ddots \\ & & 1 & -2 \end{bmatrix} u = f
$$

2D 五点差分（3D 七点同理，中心系数变成 −6）：

$$
u_{i-1,j} + u_{i+1,j} + u_{i,j-1} + u_{i,j+1} - 4u_{i,j} = h^2 f_{i,j}
$$

得到的系数矩阵 $A$ 就是离散拉普拉斯矩阵：稀疏、对称，$-A$ 正定（纯 Neumann 时只是半正定）。所以可以用 PCG / Multigrid 求解。矩阵结构的图论视角见 <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>。

## 边界条件

| 类型 | 给定什么 | 流体里的例子 |
| --- | --- | --- |
| Dirichlet | $u$ 的值 | FLIP 自由液面 $p = 0$ |
| Neumann | 法向导数 $\partial u / \partial n$ | 固体壁：流体不能穿进去 |

纯 Neumann（全封闭域，如封闭的 Pyro 容器）：解只能确定到相差一个常数，矩阵奇异，并且要求 $\int f$ 等于边界净通量（相容性条件），否则无解。

## 应用

- 不可压缩流体的压力投影：$\nabla^2 p = \frac{\rho}{\Delta t}\nabla\cdot\vec{u}^*$。推导、离散、收敛性和 Houdini 节点对应全部见 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>。
- 静电势、引力势：同一个方程，换了源项。
</content>
</page>
