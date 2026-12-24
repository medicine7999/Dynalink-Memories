<!-- notion-backup | exported 2026-12-23T06:42:55Z | id 2143d285472680ea82e4dc3459d515de -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2143d285472680ea82e4dc3459d515de as of 2026-11-03T16:26:47.330Z:
<page url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<page-discussions discussion-count="1" url="pageDiscussions://2143d285-4726-80ea-82e4-dc3459d515de">
<example-discussions>
<discussion id="discussion://2143d285-4726-80ea-82e4-dc3459d515de/2143d285-4726-80ea-82e4-dc3459d515de/2563d285-4726-8359-8a41-0347aa588acf" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2153d285-4726-8089-9cf0-001d559b4808" url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de?d=2563d285472683598a410347aa588acf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-17T01:05:30.365Z">gas blur等价</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver","Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2143d285472680ea82e4dc3459d515de","分类":"Solver Pipeline（主流程）","名称":"Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<callout color="gray_bg">
<b>一句话</b>：两个节点解的是同一个扩散方程，Gas Diffuse 用<b>显式</b>（切子步、只问邻居），Gas Viscosity 用<b>隐式</b>（解全局线性方程组）。这是“显式 vs 隐式时间积分”最直观的一对锚点。
</callout>

NS 方程三项各有锚点：平流 <mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>、扩散（本页）、投影 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>。

---

# 1. 方程

### 扩散方程（热方程）

$$
\frac{\partial q}{\partial t} = \nu\,\nabla^2 q
$$

- 作用在<b>标量</b>上（密度、温度）：抹平浓度或热量的差异 → Gas Diffuse 的主要用法。
- 作用在<b>速度</b>上：动量扩散，就是 NS 里的黏性项 $\nu\nabla^2\vec{u}$ → Gas Viscosity。

$\nabla^2$ 的几何含义：<b>“我”和周围邻居平均值的差</b>。差越大，被同化得越快。离散后就是七点模板，也就是网格图的 <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>（$L = D - A$）：

- 非对角元素：连接相邻体素的“弹簧”，数值是传导系数（扩散率）。
- 对角元素：所有邻居系数之和。

### 黏度的单位链条

1. 读取 viscosity 场 × Scale → 动力黏度 $\mu$
2. 读取 massdensity（Density Field）→ $\rho$
3. 运动黏度 $\nu = \mu / \rho$ 进入方程

所以同样的黏度值，在低密度流体里效果更明显。

---

# 2. 离散：显式 vs 隐式（这页的核心）

### 显式（Gas Diffuse）

$$
q^{n+1} = q^n + \Delta t\,\nu\,\nabla^2 q^n
$$

直接用当前值算新值，每个格子只和六个邻居交换一次信息。

<b>稳定性限制</b>：步长太大时，格子会从邻居那里“借”得比自己差值还多，来回震荡直至爆炸。3D 七点模板下需要：

$$
\Delta t \le \frac{h^2}{6\nu}
$$

几何直觉：每个子步信息只能走一格。注意右边是 $h^2$：<b>分辨率翻倍，子步数要变成 4 倍</b>。这就是高分辨率下显式扩散会变得很贵的原因。

### 隐式（Gas Viscosity）

$$
\big(I - \Delta t\,\nu\,\nabla^2\big)\,q^{n+1} = q^n
$$

用<b>未来</b>的值算拉普拉斯，于是变成一个对称正定的稀疏线性方程组，和压力投影是同一类问题，用 PCG 求解。

- <b>无条件稳定</b>：步长再大也不会爆炸，高黏度（蜂蜜、熔岩）只能这么做。
- <b>代价</b>：一次全局求解。信息在一步之内传遍整个域，和压力一样是“全局的”。

### 对照

|  | 显式（Gas Diffuse） | 隐式（Gas Viscosity） |
| --- | --- | --- |
| 公式 | 用当前值算拉普拉斯 | 用未来值算拉普拉斯 |
| 每步做什么 | 邻居间加减一次 | 解一个全局稀疏线性方程组 |
| 稳定性 | 有条件：$\Delta t \le h^2/(6\nu)$ | 无条件稳定 |
| 大扩散率 | 子步数爆炸 | 照样一步 |
| 信息传播 | 每子步一格（局部） | 一步传遍全域（全局） |

<callout color="yellow_bg">
<b>更正</b>：旧笔记里写“Gas Diffuse 底层交给 PCG 等隐式求解器”，与官方文档不符。Gas Diffuse 是按 CFL 条件切子步的显式扩散，可选的 Relaxation Method 是松弛法。需要隐式求解的是 Gas Viscosity。
</callout>

---

# 3. 参数 ↔ 方法选项

### Gas Diffuse

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Field</b> | 要扩散的场（标量、向量、矩阵，可用通配） |
| <b>Geometry / Geometry Attribute / Attribute Type</b> | 改为扩散粒子流体的点属性（Float 或 Vector） |
| <b>Diffusion Rate</b> | 扩散率 $\nu$，乘以时间步得到每步的扩散量 |
| <b>CFL Condition</b> | 显式稳定性条件：按体素大小把时间步切成子步。越大子步越少、越容易不稳定 |
| <b>Relaxation Method</b> | 换成更简单的松弛法；它本身稳定，所以只跑 Min Iterations 次 |
| <b>Min / Max Iterations</b> | 一个时间步最少 / 最多切成几个子步 |
| <b>Use Timestep / Time Scale</b> | 真实时间步还是虚构时间 |

### Gas Viscosity

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Velocity Field</b> | 要施加黏性的速度场 |
| <b>Surface Field</b> | 只在液体内部（$\phi<0$）施加黏性，避免被外面的空气“拖住”（frame dragging） |
| <b>Surface Weights Field</b> | 体素被液体占据的比例（通常由 Gas SDF to Fog 生成），cut-cell 权重 |
| <b>Viscosity Field × Scale</b> | 空间变化的黏度；两者只需一个带单位（FLIP Solver 默认 Scale 无量纲，单位放在场里） |
| <b>Density Field</b> | 每个体素的惯性权重，应与投影节点用同一个密度场 |
| <b>Collision / Collision Velocity Field</b> | 固体边界速度固定 → 边界条件 |
| <b>Min Viscosity</b> | 低于此值直接当作 0，<b>避免病态矩阵不收敛</b>（单位是运动黏度 m²/s） |
| <b>Error Tolerance</b> | 线性求解的收敛精度 |
| <b>Max Solver Iterations</b> | 只是失败保护上限，不该拿来提速，提速应调 Tolerance |
| <b>Float Precision</b> | 32 位更快更省内存；黏度极高或黏度差异大时需要 64 位 |
| <b>Use Preconditioner</b> | MIC 预条件（单线程）；关掉改用 Jacobi（多线程友好，但迭代约 6 倍） |
| <b>Samples Per Axis</b> | 计算内部表面权重时的超采样数（2 → 2³ = 8 个样本） |
| <b>Compute Collision Weights</b> | 固体边界也用体积分数，减少碰撞处的网格瑕疵 |
| <b>Surface Extrapolation Cells</b> | 液面外推进碰撞体，曲面更稳，代价是略微粘壁 |
| <b>Use OpenCL</b> | 在 GPU 上解线性方程组，适合高分辨率、高黏度 |
| <b>Use Waterline</b> | 水线以上的封闭边界改为开放边界 |

---

# 4. 工程补丁：教科书没讲、但离不开的部分

- <b>病态矩阵</b>：黏度差异悬殊（比如蜂蜜和空气紧挨着）时，矩阵条件数很大，迭代法收敛极慢甚至失败。Min Viscosity 把太小的黏度直接置 0、Float 64 位提高精度，都是在对付这个问题。
- <b>投影前后各做一次</b>：官方建议输入的速度最好已经无散，而黏性求解后速度又可能带散度，所以典型的黏性液体流程是 <b>投影 → 黏性 → 投影</b>。
- <b>为什么不能用 Gas Blur 代替黏性</b>：官方说 Blur 在黏度小时可以凑合，但不能扩展到大黏度，而且会<b>错误地阻尼旋转运动</b>。一种可能的解释（我的推断）：真正的黏性只惩罚形变（速度梯度的对称部分），纯刚体旋转不应被削弱；逐分量模糊没有这个区分。黏性求解要处理三个速度分量之间的耦合，这也可能是它比投影复杂约三倍的原因。
- <b>显式扩散不稳定的样子</b>：Max Iterations 被卡住时 CFL 条件被违反，密度场会出现“井字格”状的花纹（hash pattern）。
- <b>点属性扩散的 NaN 陷阱</b>：扩散粒子属性依赖 SPH 密度；如果新发射的粒子还没算密度，会把 NaN 带进系统。

---

# 5. 在 Pyro 和 FLIP 里

- <b>Pyro</b>：Gas Diffuse 用来扩散 density、temperature 等标量，扩散率通常不大，显式子步就够。
- <b>FLIP</b>：黏性液体靠 Gas Viscosity（大场景用 Gas Adaptive Viscosity，自适应网格版本），因为高黏度只能隐式求解。

---

# 6. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：同一类对称正定线性系统，同样的 MIC / Jacobi / OpenCL 选项
- <mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>：平流的插值本身也是一种“数值扩散”
- <mention url="https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158">数值耗散问题</mention>：数值扩散和物理扩散的区别
- <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>：拉普拉斯矩阵的图论视角
- 速度梯度的对称 / 反对称分解见 <mention url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">PIC / FLIP / APIC</mention>
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://2143d285-4726-80ea-82e4-dc3459d515de/2143d285-4726-80ea-82e4-dc3459d515de/2563d285-4726-8359-8a41-0347aa588acf" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2153d285-4726-8089-9cf0-001d559b4808" url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de?d=2563d285472683598a410347aa588acf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-17T01:05:30.365Z" by-you="true">gas blur等价</comment>
</discussion>
</discussions>
