<!-- notion-backup | exported 2026-12-23T06:43:12Z | id 1e53d285472681eda5e5e38380a56b4b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b as of 2026-11-03T16:23:26.748Z:
<page url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<page-discussions discussion-count="2" url="pageDiscussions://1e53d285-4726-81ed-a5e5-e38380a56b4b">
<example-discussions>
<discussion id="discussion://1e53d285-4726-81ed-a5e5-e38380a56b4b/7fec7e85-b0c4-4ffa-8468-b8794ea12455/4043d285-4726-800a-88f5-001ce998df0c" comment-count="1" resolved="false" type="comment" context="block" text-context="均匀网格；">
<comment id="4043d285-4726-801a-98a0-001d0f2c8ae0" url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b?d=4043d2854726800a88f5001ce998df0c&amp;pvs=42#7fec7e85b0c44ffa8468b8794ea12455" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-25T03:13:04.129Z">VDB也能做七点差分运算的原因是，VDB的leafnode也是一个均匀网格</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b","分类":"压力投影去散度","名称":"<b>Gas Project Non Divergent</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
解一个泊松方程得到压力场，再用压力梯度把速度场里挤压 / 凭空消失的成分减掉。<br />用特征线法解决速度的移动，用五点差分法解决速度的合规。

<b>Helmholtz 分解</b>将速度场分解为无旋场和无散场。

求解 Poisson 方程的目的是在整个区域内确定一个压力分布，通过减去压力梯度来消除速度场中多余的散度。

---

# 1. 方程

### 连续形式

对流和外力之后得到中间速度 $\vec{u}^*$，它一般不满足 $\nabla\cdot\vec{u}=0$。求压力 $p$ 使得：

$$
\nabla^2 p = \frac{\rho}{\Delta t}\,\nabla\cdot\vec{u}^*
$$

$$
\vec{u}^{n+1} = \vec{u}^* - \frac{\Delta t}{\rho}\nabla p
$$

### 几何本质：Helmholtz–Hodge 分解

任何向量场都可以拆成一个无旋部分和一个无散部分之和：

$$
\vec{u}^* = \underbrace{\nabla\phi}_{\text{梯度场，无旋}} + \underbrace{\nabla\times\vec{A}}_{\text{旋度场，无散}}
$$

- 梯度场永远无旋：$\nabla\times(\nabla\phi) = 0$
- 旋度场永远无散：$\nabla\cdot(\nabla\times\vec{A}) = 0$

不可压缩流要求 $\nabla\cdot\vec{u} = 0$，也就是只留下无散部分。压力投影做的事情就是<b>算出那个梯度部分，然后减掉</b>：对照上式，$\frac{\Delta t}{\rho}\nabla p$ 扮演的就是 $\nabla\phi$。对分解式两边求散度，旋度项消失，就得到上面那个泊松方程。

连续方程里旋度部分完全不动，所以投影<b>不会改变涡量</b>。网格上的耗散主要来自平流，离散投影也有分辨率限制，见 <mention url="https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158">数值耗散问题</mention>。

压力在这里不是动量方程自己演化出来的物理量，而是不可压缩约束的<b>拉格朗日乘子</b>：哪里要违反 $\nabla\cdot\vec{u}=0$，哪里就长出压力把它顶回去。

### 边界条件（决定了这是哪一类问题）

| 边界 | 条件类型 | 含义 |
| --- | --- | --- |
| 固体 / 碰撞体 | 对<b>压力</b>是 Neumann：$\partial p/\partial n$ 由 $(\vec{u}^*-\vec{u}_{solid})\cdot\vec{n}$ 决定（对速度而言，$\vec{u}\cdot\vec{n} = \vec{u}_{solid}\cdot\vec{n}$ 是规定值） | 流体不能穿进固体；分类细节见 <mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention> |
| 自由液面（FLIP） | Dirichlet：$p = 0$（或 $p = p_{surface}$） | 液面外是空气，压力为大气压；表面张力就是在这里给非零值 |
| 烟雾域边界（Pyro） | 开放或封闭 | 整个域都是流体，没有自由液面 |

### 目标散度（源项）

把右边的 0 换成 $g$：$\nabla\cdot\vec{u} = g$。<mention url="https://app.notion.com/p/1e43d285472680cf93c5db10f66519c7">Volume Loss</mention> 和爆炸扩张都是靠这个口子注入体积的。

---

# 2. 离散

### 三步流程

<b>第 1 步：用速度算散度</b>（这一步还没有压力的事）

$$
\text{div}_{i,j} = \frac{u_{i+\frac12,j} - u_{i-\frac12,j}}{\Delta x} + \frac{v_{i,j+\frac12} - v_{i,j-\frac12}}{\Delta y}
$$

速度存在面上、压力存在中心，这就是 <mention url="https://app.notion.com/p/4013d28547268134a4c4c5db7b5bf766">MAC网格（太抽象了真重写并整合，用新的图）</mention> 的意义：散度和梯度都正好落在需要的位置，不用插值。

<b>第 2 步：用五点差分解压力</b>（最耗算力）

$$
\frac{p_{i+1,j} + p_{i-1,j} + p_{i,j+1} + p_{i,j-1} - 4p_{i,j}}{h^2} = \frac{\rho}{\Delta t}\,\text{div}_{i,j}
$$

直觉：左边就是“我和每个邻居的压力差之和”，也就是压力把多少流体推出这个格子，正好用来抵消右边的散度。

3D 是七点模板。所有格子连成一个巨大的<b>对称正定稀疏矩阵</b>（离散拉普拉斯矩阵取负号：对角元 = 非固体邻居数（空气格算、固体格不算），与流体邻居相连的非对角元为 −1；矩阵结构见 <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>，方程背景见 <mention url="https://app.notion.com/p/2283d28547268052ac27d7e03a4d3348">泊松方程Poisson Equation</mention>），用 PCG 或 Multigrid 迭代求解。

<b>第 3 步：用压力梯度修正速度</b>

$$
u_{i+\frac12,j} \mathrel{-}= \frac{\Delta t}{\rho}\,\frac{p_{i+1,j} - p_{i,j}}{\Delta x}
$$

再算一次散度，所有格子的流入流出相互抵消，散度为 0。

### 为什么它最贵：全局 vs 局部

- <b>压力是全局的、瞬间的</b>：任何角落的散度误差，产生的压力必须在一帧之内通过五点模板传遍全图。所以必须解全局线性方程组。
- <b>对流是局部的、历史的</b>：这一秒的值只取决于上一秒从哪里来，顺着特征线回溯即可，不需要关心邻居。

### 什么决定迭代次数

- 松弛法难消低频误差，因为一次迭代信息只走一格，原理见 <mention url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a">Gas Project Non Divergent Multigrid</mention>。
- 拉普拉斯矩阵最小的特征值对应最低频的模式，约为 $O(h^2)$，条件数约 $O(1/h^2)$：分辨率翻倍，CG 迭代数约 ×2，松弛法约 ×4。
- 所以迭代数主要由<b>网格尺寸、边界形状、连通结构</b>决定，而不是流动有多剧烈。剧烈翻腾的影响是间接的：散度更大，液面和气泡拓扑更碎、边界更复杂，压到同样的容差需要更多次。
- 对策一一对应：多重网格（在粗网格上直接处理低频）、MIC 预条件（改善条件数）、热启动（上一帧的压力已经包含大部分低频解）。

---

# 3. 参数 ↔ 方法选项（Gas Project Non Divergent）

| 字段名 / 参数 | 数据类型 | 读写方向 | 对应的数值方法选项 |
| --- | --- | --- | --- |
| <b>Velocity Field</b> | 向量场 | 读 + 写 | 要去散度化的速度场，就地覆盖。<b>采样方式决定算法</b>：Face Sampling（MAC）→ PCG；Center Sampling → 松弛迭代 |
| <b>Surface Field (SDF)</b> | 标量 SDF | 只读 | 定义求解域：只在 $\phi<0$ 的内部体素强制无散；外部就是 Dirichlet 边界 |
| <b>Collision Field</b> | 向量或标量 | 只读 | 固体边界速度，视为固定值 → Neumann 边界 |
| <b>Goal Divergence Field</b> | 标量场 | 只读 | 方程右边的源项 $g$；未指定时为 0。按体素面积缩放，与分辨率无关 |
| <b>Pressure Field</b> | 标量场 | 新建 | 解出的 $p$ |
| <b>Component Index</b> | 整数场 | 新建 | 连通分量编号：互不相连的几团流体各自是一个独立的线性系统 |
| <b>Preconditioner</b> | 菜单 | — | 共轭梯度的预条件子，默认 Modified Incomplete Cholesky（收敛最快） |
| <b>Iterations</b> | 整数 | — | 只对 Center Sampling 的松弛法有效；迭代次数也决定信息能传多远，应约等于体积宽度（体素数） |
| <b>Preserve Bubbles</b> | 开关 | — | 被包住的空气单独给压力，不再当作 $p=0$，气泡不会塌缩 |
| <b>Ghost Fluid</b> | 开关 | — | 把压力外推进空气格子，而不是直接设 0，用亚体素精度定位液面 |
| <b>Variational</b> | 开关 | — | 按格子被液体占据的比例加权，减轻斜边界的阶梯状 |

---

# 4. 同一个方程的四种解法

| 节点 | 离散 / 求解器 | 支持的边界 | 典型用途 |
| --- | --- | --- | --- |
| <b>Gas Project Non Divergent</b> | <span discussion-urls="discussion://1e53d285-4726-81ed-a5e5-e38380a56b4b/7fec7e85-b0c4-4ffa-8468-b8794ea12455/4043d285-4726-800a-88f5-001ce998df0c">均匀网格；</span>MAC 用 PCG，中心采样用松弛法 | 固体 + 自由液面 | 通用基础版 |
| <b>Gas Project Non Divergent Multigrid</b> | 均匀网格；多重网格（首轮 Full Multigrid，之后 V-cycle），可选 OpenCL | <b>不支持</b>碰撞体和自由液面 | 烟雾 / Pyro：整个域都是流体，速度快很多 |
| <b>Gas Project Non Divergent Variational</b> | 均匀网格 + 体积分数权重（cut-cell）；PCG，预条件可选 MIC / Jacobi / 代数多重网格，可选 OpenCL | 固体 + 自由液面，亚体素精度 | FLIP 液体 |
| <b>Gas Project Non Divergent Adaptive</b> | 八叉树：边界一圈细格子，内部逐级粗化；解完再上采样回均匀网格并平滑 | 同 Variational | 大水体（海洋、深水池），需在 FLIP Solver 打开 Solve Pressure with Adaptivity，详见 <mention url="https://app.notion.com/p/20a3d28547268039a561e5236a369991">Gas Project Non Divergent Adaptive</mention> |

---

# 5. 工程补丁：教科书没讲、但离不开的部分

- <b>体积分数权重</b>：Variational / Adaptive 需要 Surface Weights 和 Collision Weights 两个场，通常由 Gas SDF to Fog 生成，记录每个格子（或格面）有多少比例在液体或固体里。这是 cut-cell 方法的输入，见 <mention url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e">Surface Weights</mention>。
- <b>Use Sharp Collisions</b>：更精确的 cut-cell 碰撞，但会让速度不稳定，官方建议默认关闭。
- <b>Surface Extrapolation Cells</b>：把液面外推进碰撞体，曲面碰撞更稳，代价是流体会略微“粘”在固体上。
- <b>非零液面压力</b>：Surface Pressure Field 让 Dirichlet 边界从 $p=0$ 变成 $p=p_{surface}$，表面张力就是这么接进投影的，见 <mention url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f">Surface Pressure 与表面张力</mention>。
- <b>预条件子的并行性</b>：MIC 收敛最快但是单线程；Jacobi 多线程友好，但需要约 6 倍迭代次数。CPU 插槽多时 Jacobi 反而可能更快。
- <b>热启动（Adaptive）</b>：用上一帧的压力作为初值。深水池里压力随深度线性增加，帧间几乎不变，收敛会快很多。
- <b>Multigrid 不支持碰撞的绕法</b>：手动把碰撞体内的速度清零，再投影一次，重复几轮。
- <b>中心采样的棋盘模式</b>：中心采样速度场投影后可能残留伪散度模式（hourglass / checkerboard），要用 Gas Filter Hourglass Modes 专门过滤。这是 MAC 网格天然避免、而同位网格必须打补丁的问题。
- <b>Waterline</b>：把水线以上的封闭边界改成开放边界，水池里的水能自然流出域外。

---

# 6. Pyro 和 FLIP 里的差别

- <b>Pyro</b>：整个域都是流体，没有自由液面，用 Multigrid 版最划算。
- <b>FLIP</b>：有自由液面（Dirichlet）和亚体素边界，用 Variational 或 Adaptive 版。

两者解的是同一个方程，差别只在边界条件和求解器的选择。

## 待办

- [ ] “去散度”（Project Non-Divergent）是彻头彻尾的“体（Volume）”运算，绝非仅发生在“面（Surface）”上。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-81ed-a5e5-e38380a56b4b/7fec7e85-b0c4-4ffa-8468-b8794ea12455/4043d285-4726-800a-88f5-001ce998df0c" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="block" text-context="均匀网格；">
<comment id="4043d285-4726-801a-98a0-001d0f2c8ae0" url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b?d=4043d2854726800a88f5001ce998df0c&amp;pvs=42#7fec7e85b0c44ffa8468b8794ea12455" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-25T03:13:04.129Z" by-you="true">VDB也能做七点差分运算的原因是，VDB的leafnode也是一个均匀网格</comment>
</discussion>
</discussions>
