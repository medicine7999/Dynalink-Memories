<!-- notion-backup | exported 2026-12-23T01:42:20Z | id 1e53d285472680cd8e84cfa1015f8caa -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472680cd8e84cfa1015f8caa as of 2026-11-08T15:09:36.725Z:
<page url="https://app.notion.com/p/1e53d285472680cd8e84cfa1015f8caa">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1e53d285472680cd8e84cfa1015f8caa","主题":"线性方程组与迭代求解","名称":"迭代Iteration"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
迭代：不断重复同一个计算，让结果逐步逼近目标。

## 1. 线性迭代：解 $A\mathbf x = \mathbf b$

把方程改写成不动点形式，反复代入：

$$
\mathbf x^{(k+1)} = M\mathbf x^{(k)} + \mathbf c
$$

收敛条件是 $M$ 的谱半径 $\rho(M) < 1$。它不是总能收敛：Jacobi / Gauss-Seidel 在 $A$ 对角占优或对称正定时才保证收敛（见 <mention url="https://app.notion.com/p/1df3d285472681f7bdfadece24be80d5">对角占优矩阵与迭代法收敛性</mention>）。

| 方法 | 做法 | 特点 |
| --- | --- | --- |
| Jacobi | 拆成对角 + 其余项，每个分量只用上一轮的值独立更新 | 简单、容易并行，但慢 |
| Gauss-Seidel | 用本轮已经更新的分量 | 通常比 Jacobi 收敛快，但有顺序依赖 |
| SOR（超松弛） | Gauss-Seidel 加松弛因子 $\omega$ | $\omega$ 选得好能明显加速 |
| 共轭梯度 CG | 对称正定矩阵；等价于最小化 $\tfrac12\mathbf x^TA\mathbf x - \mathbf b^T\mathbf x$ | 稀疏对称正定矩阵上很高效；加预条件就是 PCG |
| 多重网格 Multigrid | 在粗细网格之间来回 | 专治 Jacobi / GS 消不掉的低频误差 |

## 2. 非线性迭代：解 $f(\mathbf x) = 0$ 或 $\min f(\mathbf x)$

每一步在当前点做线性（或二次）近似，解这个近似问题，再挪过去。

- 求根 $f(\mathbf x)=0$：Newton 用 <b>Jacobian</b>，$J\,\Delta\mathbf x = -f(\mathbf x)$
- 优化 $\min f$：Newton 用 <b>Hessian</b>，$H\,\Delta\mathbf x = -\nabla f$。Hessian 就是梯度的 Jacobian，所以两者其实是同一个方法用在不同的函数上。

| 方法 | 一阶信息 | 二阶信息 | 说明 |
| --- | --- | --- | --- |
| Newton（求根） | Jacobian | — | 收敛快，但要好的初值 |
| Newton（优化） | 梯度 | Hessian | 同上 |
| Gauss–Newton | Jacobian | 用 $J^TJ$ 近似 Hessian | 非线性最小二乘 |
| Levenberg–Marquardt | Jacobian | $J^TJ + \lambda I$ | 在 Gauss–Newton 和梯度下降之间切换，更稳 |
| Broyden | 近似 Jacobian | — | 不显式计算 Jacobian，省代价 |
| Gradient Descent | 只用梯度 | — | 一阶，步进式收敛 |

## 3. 两者的关系：非线性每一步都在解线性方程组

Newton 每一步都是在切线（切平面）上解一个线性方程 $J\,\Delta\mathbf x = -f$（见 <mention url="https://app.notion.com/p/4013d285472681b182b1d95e1e5ad01f">牛顿迭代法</mention>）。反过来看：线性系统 $A\mathbf x - \mathbf b$ 的 Jacobian 就是 $A$ 本身，Newton 对它一步就到。

为什么计算机这么适合解线性方程组、为什么非线性问题总要化成线性来解，见 <mention url="https://app.notion.com/p/4013d2854726810a8499eacfdda0f70f">线性方程组解法</mention>。

## 4. 在模拟里对应什么

| 方法 | 解什么 | 例子 |
| --- | --- | --- |
| Jacobi / GS / PCG / Multigrid | 泊松方程 | FLIP / Pyro 压力投影（<mention url="https://app.notion.com/p/2283d28547268052ac27d7e03a4d3348">泊松方程Poisson Equation</mention>） |
| 迭代投影 | 逐个满足约束 | XPBD 的 constraint solver |
| 隐式时间积分 | 每一步解一个（非）线性方程 | 隐式黏性、backward Euler 的 FEM |
</content>
</page>
