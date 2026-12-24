<!-- notion-backup | exported 2026-12-23T11:34:33Z | id 20a3d28547268039a561e5236a369991 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/20a3d28547268039a561e5236a369991 as of 2026-11-11T04:13:19.851Z:
<page url="https://app.notion.com/p/20a3d28547268039a561e5236a369991" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/20a3d28547268039a561e5236a369991","分类":"压力投影去散度","名称":"Gas Project Non Divergent Adaptive","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
压力只在液面附近需要细节，深处只需要大致正确。所以液面附近用细格子，越往里格子越粗（自适应八叉树），压力解完再插值回细网格并平滑。

原始论文：

<file source="../assets/20a3d28547268039a561e5236a369991/a-practical-octree-liquid-simulator-with-adaptive.pdf" />

需要在 FLIP Solver 上勾选 <b>Solve Pressure with Adaptivity</b> 才会生效。

---

# 1. 方程

和 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention> 解的是同一个压力泊松方程，只是<b>换了一张网格</b>：不再是均匀网格，而是八叉树。方程不变，未知数的数量大幅减少。

---

# 2. 离散化：哪里该细、哪里可以粗

### 2.1 节点的做法

- 沿液面保留一条最细的格子带（宽度由 <b>Fine-cell Bandwidth</b> 决定）。
- 往液体内部逐级变粗，最粗的格子是体素尺寸的 $2^{\text{Octree Levels}}$ 倍。
- 在八叉树上解出压力后，逐级<b>上采样</b>回细网格，每次上采样后做几次平滑（Clean-up Smoother）去掉噪声，再用它修正速度。

### 2.2 一般理论：误差指示器

“估计这里需要多高精度”这件事，在数值分析里叫<b>误差指示器（Error Indicator）</b>或<b>细化准则（Refinement Criteria）</b>。常见的有四类：

| 准则 | 判断依据 | 典型应用 |
| --- | --- | --- |
| <b>基于距离</b> | 离特征边界的距离：\$ | \\phi(\\mathbf x) |
| <b>基于梯度</b> | 物理量变化率：\$ | \\nabla\\mathbf u |
| <b>基于曲率</b> | 界面曲率：\$ | \\kappa |
| <b>基于残差（后验）</b> | 把数值解代回方程的残差 $\|L(u_h)-f\|$ | FEM 应力集中、自适应泊松求解 |

决定要细化之后，有两种做法：

- <b>h-refinement</b>：缩小格子尺寸 $h$，八叉树细分就是这种。
- <b>p-refinement</b>：格子不变，提高格子内插值多项式的阶数 $p$。

### 2.3 为什么距离准则对液体够用

压力的“细节”主要来自边界：液面的形状、碰撞体的形状。液体内部的压力基本是平滑的静水压分布，粗格子也能表示好。所以只按“离液面多远”来决定粗细，就已经抓住了误差的主要来源。

如果内部也有需要细节的地方（比如强涡旋），文档给了口子：<b>Custom Fine-cell Field</b> 里值为 1 的体素也会保留细格子，这相当于手动补上一个“梯度准则”。

---

# 3. 参数 ↔ 方法选项

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Octree Levels</b> | 最多粗化几级；最粗格子 = 体素 × $2^{\text{levels}}$ |
| <b>Fine-cell Bandwidth</b> | 液面附近保持最细的那条带有多宽（距离准则的阈值 $d$） |
| <b>Custom Fine-cell Field</b> | 内部额外需要细格子的区域，值为 1 处保留细格 |
| <b>Clean-up Smoother Iterations</b> | 每次上采样后的平滑次数，去掉上采样噪声 |
| <b>Use Gauss Seidel Smoother</b> | 平滑器用 Gauss-Seidel（每次去噪更多）还是默认的并行 Jacobi；两者每次成本相近 |
| <b>Error Tolerance / Max Solver Iterations</b> | 求解精度和迭代上限 |
| <b>Use Pressure To Warm Start Solver</b> | 用上一步的压力当初值，静态深水槽最有效 |
| <b>Surface / Surface Weights / Surface Pressure</b> | 自由液面及其体积分数、液面上的非零压力（表面张力） |
| <b>Collision / Collision Weights / Collision Velocity / Use Sharp Collisions</b> | 碰撞边界，与 Variational 版相同 |
| <b>Density / Min / Max Density</b> | 只支持均匀密度 |
| <b>Valid Field</b> | 标记哪些速度面被更新了，供后续外推使用 |
| <b>Surface Extrapolation Cells</b> | 部分被碰撞体占据的体素里，把液面延伸进碰撞体再建方程 |
| <b>Output Octree Visualization Geometry</b> | 输出八叉树格心点用于调试 |

---

# 4. 工程补丁

- <b>上采样 + 平滑</b>：粗格子解出的压力直接用会有块状误差，所以要逐级插值回细网格再平滑。这一步和多重网格 V-cycle 的上升阶段是同一个思路，见 <mention url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a">Gas Project Non Divergent Multigrid</mention>。
- <b>只支持均匀密度</b>：变密度在粗化时没法正确合并，所以不支持。
- <b>与空气不可压缩冲突</b>：FLIP Solver 文档说明 Enforce Air Incompressibility 不能和压力自适应同时用。
- <b>什么时候值得开</b>：分辨率高、水槽深时收益最大；浅水或飞溅为主的场景，液面附近的细带本来就占了大部分体素，省不了多少。

---

# 5. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：同一个方程，均匀网格版本
- <mention url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a">Gas Project Non Divergent Multigrid</mention>：上采样平滑的思路来源
- <mention url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de">Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）</mention>：黏度也有自适应版本（Gas Adaptive Viscosity）
</content>
</page>
