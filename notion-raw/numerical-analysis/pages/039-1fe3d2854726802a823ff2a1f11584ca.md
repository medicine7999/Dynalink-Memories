<!-- notion-backup | exported 2026-12-23T01:40:55Z | id 1fe3d2854726802a823ff2a1f11584ca -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fe3d2854726802a823ff2a1f11584ca as of 2026-11-03T15:43:59.036Z:
<page url="https://app.notion.com/p/1fe3d2854726802a823ff2a1f11584ca">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1fe3d2854726802a823ff2a1f11584ca","主题":"PDE·算子·约束","名称":"Eikonal Equation&SDF"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
节点落地：沿 SDF 法线外推速度的 <mention url="https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129">Gas Extrapolate（速度外推：沿法线的常值延拓）</mention> 解的 $\mathbf n\cdot\nabla q = 0$ 和本页的 $|\nabla\phi| = 1$ 是同一类 Hamilton–Jacobi 方程；SDF 本身由 <mention url="https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3">Rebuild （Gas Particle to SDF）& Advect （Gas Advect Field）</mention> 从粒子重建。

### <b>核心思想提炼：水平集方法、SDF与Eikonal方程</b>

这是一个关于如何用一种高效、隐式的方法来表示和追踪几何形状（如流体表面）的逻辑链条。核心在于将一个复杂的几何问题转化为一个在固定网格上求解偏微分方程的数值问题。

---

### <b>1. 核心思想：用函数“等高线”定义几何</b>

- <b>水平集方法 (Level Set Method)</b>：核心是一种<b>间接</b>或<b>隐式</b>的几何表示法。我们不再直接追踪界面上的点（拉格朗日方法），而是引入一个更高维的辅助函数 $\phi(\mathbf x)$，在整个计算区域内定义。我们关心的几何界面 $\Gamma$ 被定义为这个函数的<b>零等值面 (Zero Level Set)</b>，即所有满足 $\phi(\mathbf x) = 0$ 的点的集合。
  - <b>优势</b>：处理拓扑结构变化（如水滴合并、分裂）时极其自然，无需复杂的重新网格化。

### <b>2. 关键概念：最优的辅助函数——符号距离函数</b>

- <b>符号距离函数 (Signed Distance Function, SDF)</b>：虽然任何满足界面上 $\phi = 0$ 的函数都可以作为水平集函数，但<b>SDF</b>是其中<b>最理想、性质最好</b>的一种。
  - <b>定义</b>：$\phi(\mathbf x)$ 的值是点 $\mathbf x$ 到最近界面 $\Gamma$ 的<b>最短欧氏距离</b>。
  - <b>符号</b>：通过正负号来区分区域。通常约定界面外部 $\phi > 0$，内部 $\phi < 0$。
  - <b>关系</b>：<b>所有SDF都是水平集函数，但并非所有水平集函数都是SDF。</b> SDF是水平集函数的一个具有优良性质的真子集。

### <b>3. 核心性质：SDF的梯度模长恒为1</b>

这是SDF最关键的数学性质，也是其所有优势的来源：

$$
|\nabla\phi(\mathbf x)| = 1
$$

这个性质意味着，沿着梯度方向（变化最快的方向，垂直于等值面），$\phi$ 的变化率恒为 1。

- <b>直观理解（从定义出发）</b>：
  - $\phi$ 的值就是“距离”。从点 $\mathbf x$ 沿垂直于界面的方向移动一小段距离 $h$，离界面的距离正好也变化了 $h$，所以梯度模长就是 $h/h = 1$。在其他任何方向上，变化率都小于 1。
- <b>数学本质（从偏微分方程视角）</b>：
  - 这个性质本身就是一个著名的一阶非线性偏微分方程——<b>Eikonal方程</b>。

### <b>4. 数学关联：Eikonal方程</b>

- <b>Eikonal方程 (Eikonal Equation)</b>：标准形式为 $|\nabla u(\mathbf x)| = f(\mathbf x)$，用于描述波前传播或计算最短路径。
  - 特殊情况：当传播速度处处为 1（$f = 1$）时，方程变为 $|\nabla u| = 1$。
  - <b>结论</b>：<b>符号距离函数（SDF）正是这个特殊形式Eikonal方程的解。</b> 这句话建立了SDF的几何定义与其作为特定PDE解之间的桥梁。

### <b>5. 数值意义与实际应用</b>

- <b>为何重要</b>：
  1. <b>数值稳定性</b>：$|\nabla\phi| = 1$ 保证了计算界面法向量 $\mathbf n = \nabla\phi / |\nabla\phi| = \nabla\phi$ 和曲率等几何量时的准确性和稳定性。
  2. <b>高效计算</b>：只需在界面附近的“<b>窄带 (Narrow Band)</b>”区域（$|\phi|$ 较小的区域）进行精确计算，极大节省了计算资源。
- <b>实际操作：重初始化 (Reinitialization)</b>
  - <b>问题</b>：界面随速度场演化后，$\phi$ 的零水平面仍然正确，但本身不再是严格的SDF（$|\nabla\phi| \neq 1$）。
  - <b>解决方案</b>：周期性地对 $\phi$ 进行<b>重初始化</b>，在保持零水平面不变的同时恢复距离函数的性质。本质上就是重新求解一次 $|\nabla\phi| = 1$，常见写法是伪时间演化 $\partial\phi/\partial\tau + \text{sign}(\phi)\,(|\nabla\phi| - 1) = 0$。

---

### <b>总结归纳</b>

| 概念 | 角色与核心思想 | 关键性质 / 方程 |
| --- | --- | --- |
| <b>水平集方法</b> | 框架：用辅助函数 $\phi$ 的零等值面隐式定义和追踪界面 | $\Gamma = \{\mathbf x : \phi(\mathbf x) = 0\}$ |
| <b>符号距离函数 (SDF)</b> | 理想的选择：$\phi$ 是到界面的最短距离，用正负号区分内外 | $\phi(\mathbf x) = \pm\, d(\mathbf x, \Gamma)$ |
| <b>梯度模长为 1</b> | SDF 的核心性质：变化率处处稳定 | $\lvert\nabla\phi\rvert = 1$ |
| <b>Eikonal 方程</b> | 数学本质：上面那条性质就是 $f=1$ 的 Eikonal 方程 | $\lvert\nabla u\rvert = f(\mathbf x)$ |
| <b>重初始化</b> | 数值修正：周期性把变形的 $\phi$ 拉回 SDF | $\partial\phi/\partial\tau + \text{sign}(\phi)(\lvert\nabla\phi\rvert - 1) = 0$ |

简而言之，整个逻辑链是：<b>为了优雅地处理拓扑变化，采用水平集方法；为了让它稳定高效，选择SDF作为水平集函数；SDF的关键优势是</b> $|\nabla\phi|=1$<b>，这个性质的数学根源是Eikonal方程；数值计算中通过重初始化来维持这一性质。</b>

### <b>待办</b>

- [ ] SDF 的程函方程是不是理论人“脱裤子放屁”的补充？
</content>
</page>
