<!-- notion-backup | exported 2026-12-22T21:52:55Z | id 4013d28547268122966ec77b67b5b111 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268122966ec77b67b5b111 as of 2026-11-10T04:21:22.796Z:
<page url="https://app.notion.com/p/4013d28547268122966ec77b67b5b111">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d28547268122966ec77b67b5b111","主题分组":"Bullet约束","分类":"约束","名称":"Slider 约束与 Motor 约束的结构关系","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在刚体动力学中，Slider 约束与 Motor 约束并非平级并列关系，而是\*\*基础约束（Base Constraint）<b>与</b>附加驱动约束（Driven Constraint）\*\*的层级关系。它们在 LCP（线性互补问题）求解器中共同作用于同一个参考轴。

### 约束的数学定义差异

- <b>Slider（滑动约束）：</b> 本质上是<b>等式约束（Equality Constraint）</b>。在 3D 空间的 6 个自由度（DOF）中，Slider 会显式移除 5 个 DOF（3 个旋转和 2 个平移），强制要求这 5 个维度上的相对运动速度为 0。其对应的雅可比方程组表现为 $J_{locked} v = 0$。它仅保留 1 个平移轴作为完全自由的维度。
- <b>Motor（马达约束）：</b> 本质上是<b>目标速度约束（Target Velocity Constraint）</b>。它不负责定义几何限制边界，而是专门针对 Slider 保留的那个平移轴，向求解器引入一个新的等式方程：$J_{free} v = v_{target}$。

### LCP 求解器中的协同计算

在进行矩阵迭代求解（如使用 PGS 投影高斯-赛德尔算法）时，这两套参数会被转化为不同的拉格朗日乘子（$\lambda$）进行计算，且边界条件（Limits）完全不同：

- <b>计算 Slider 的位置维持力：</b> 求解器计算出 5 个用于维持轨道几何关系的乘子 $\lambda_{locked}$。这些乘子的值域理论上是 $(-\infty, +\infty)$，代表为了保证物体不脱离轨道，引擎可以施加无限大的约束力。
- <b>计算 Motor 的驱动力：</b> 求解器针对 $J_{free} v = v_{target}$ 计算 1 个独立的乘子 $\lambda_{motor}$。为了符合马达功率有限的物理现实，求解器会在每次迭代后将其转化为不等式约束，对 $\lambda_{motor}$ 进行截断（Clamp）操作：$-max\_force \le \lambda_{motor} \le max\_force$。
</content>
</page>
