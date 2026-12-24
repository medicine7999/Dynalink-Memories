<!-- notion-backup | exported 2026-12-23T06:38:21Z | id 4013d285472681e09f0ee1a038916ab0 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0 as of 2026-11-03T16:23:27.389Z:
<page url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver","Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0","分类":"Solver Pipeline（主流程）","名称":"Gas Advect Field","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
Trace Method 的阶数取舍（Euler / RK2 / RK3 / RK4 的时间截断误差）见 <mention url="https://app.notion.com/p/4013d285472681e29c42e25906457894">Gas Integrator（粒子的时间积分：Euler / RK / 自适应 RK）</mention> 第 2 节，原「RK龙格库塔时间积分」页已并入那里。

配套交互演示（特征线法解 Burgers 方程）。特征线求解里同时包含了时间积分和空间微分方法的选项，时间积分部分见 <mention url="https://app.notion.com/p/4013d285472681e29c42e25906457894">Gas Integrator（粒子的时间积分：Euler / RK / 自适应 RK）</mention>。

<embed source="../assets/4013d285472681e09f0ee1a038916ab0/characteristics_advection_burgers.html" />

<callout color="gray_bg">
<b>一句话</b>：每个格子沿特征线“回头看”，上一时刻从哪里来，就取那里的值。<br />用特征线法解决速度的“移动”，用五点差分法解决速度的“合规”。这一页是前半句，后半句见 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>。
</callout>

---

# 1. 方程

### 平流方程 = 物质导数为零

$$
\frac{\partial q}{\partial t} + (\vec{u}\cdot\nabla)\,q = 0 \quad\Longleftrightarrow\quad \frac{Dq}{Dt} = 0
$$

左边是欧拉视角（盯着空间里一个固定点），右边是拉格朗日视角（跟着一个流体微团走）。物质导数的来历见 <mention url="https://app.notion.com/p/3453d285472680d0ae0deb66f571e535">导数、微分与积分</mention> 第 2 节。

### 特征线

$Dq/Dt=0$ 的几何含义：$q$ 沿着流体微团的轨迹保持不变。这条轨迹就是特征线，由一个 ODE 给出：

$$
\frac{d\vec{x}}{dt} = \vec{u}(\vec{x}, t)
$$

于是一个 PDE 被拆成了两件简单的事：<b>沿特征线走（解 ODE）</b> + <b>在终点取值（插值）</b>。

### 在整个解算器里的位置（算子分裂）

Navier–Stokes 的一步被拆成：<b>平流 → 外力 → 投影</b>。平流这一步只管“东西被搬到哪里”，不管守不守恒、可不可压。速度场自己也会被平流（$(\vec{u}\cdot\nabla)\vec{u}$ 这个非线性项），所以平流完的速度一般带散度，必须交给投影收拾。

---

# 2. 离散：半拉格朗日法

### 两步走

对每个格点 $\vec{x}_i$：

1. <b>回溯</b>：沿速度场往回走 $\Delta t$，找到出发点 $\vec{x}_{back} \approx \vec{x}_i - \Delta t\,\vec{u}(\vec{x}_i)$（这是最简单的 Forward Euler 回溯）。
2. <b>插值</b>：出发点一般不在格点上，用三线性插值取值：$q_i^{n+1} = q^n(\vec{x}_{back})$。

几何直觉：不是“把东西推出去”，而是每个格子“回头问：我上一刻是谁”。推出去会出现有的格子被推了好几次、有的没人推；回头看则每个格子都恰好被问一次。

### 为什么无条件稳定

插值结果是周围格点值的加权平均（凸组合），<b>新值永远不会超出旧值的范围</b>（最大值原理）。所以不管 $\Delta t$ 多大都不会爆炸。

### 代价：数值耗散

每一步插值都是一次低通滤波，细节被一点点抹平。这就是烟雾越来越糊、涡越来越弱的来源，详见 <mention url="https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158">数值耗散问题</mention>。

### 两种误差源（这页最重要的一点）

| 误差来源 | 原因 | 对应的旋钮 |
| --- | --- | --- |
| <b>路径误差</b> | 回溯的轨迹走歪了（ODE 积分不准） | Trace Method + CFL |
| <b>插值误差</b> | 终点取值被平均抹平（耗散） | Advection Scheme（误差补偿） |

这两个旋钮互相独立：路径再准，插值照样耗散；插值补偿得再好，路径歪了照样取错点。

### 误差补偿方案

记 $A$ 为一次正向半拉格朗日平流，$A^R$ 为反向（速度取反）平流。

<b>Modified MacCormack</b>（2 次追踪）

$$
\hat{q}^{n+1} = A(q^n),\qquad \hat{q}^{n} = A^R(\hat{q}^{n+1})
$$

$$
q^{n+1} = \hat{q}^{n+1} + \tfrac{1}{2}\big(q^n - \hat{q}^{n}\big)
$$

思路：走过去再走回来，如果平流没有误差应该回到原样；回不去的差值就是误差的估计，补一半回去。

<b>BFECC</b>（3 次追踪）

$$
\bar{q} = q^n + \tfrac{1}{2}\big(q^n - A^R(A(q^n))\big),\qquad q^{n+1} = A(\bar{q})
$$

思路：先修正起点的值，再用修正后的场重新正向平流一次。比 MacCormack 多一次追踪，结果最好。

<b>副作用</b>：补偿后不再是凸组合，会过冲（负密度、异常大的速度），所以必须配限制器（limiter）。

---

# 3. 参数 ↔ 方法选项（Gas Advect Field 2.0）

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Field</b> | 要平流的场列表（标量、向量、矩阵都可以），可以包括速度场自己 → 自平流 $(\vec{u}\cdot\nabla)\vec{u}$ |
| <b>Stencil Field</b> | 只在 stencil > 0.5 的体素上计算，其余不动 |
| <b>Velocity Field</b> | 定义特征线的速度场 |
| <b>Advection Scheme</b> | 插值误差的补偿：Semi-Lagrangian（1 次追踪）/ Modified MacCormack（2 次）/ BFECC（3 次） |
| <b>Clamp Values</b> | 限制器：None 不处理；Clamp 夹到半拉格朗日会看到的范围；Revert 直接退回半拉格朗日的结果 |
| <b>Blend</b> | 在未夹值和夹值之间平滑过渡；配合 Revert 用 0.05–0.1 能减少网格状瑕疵 |
| <b>Trace Method</b> | 回溯 ODE 的积分器阶数，从 Forward Euler 往上，精度和开销递增 |
| <b>Use CFL / CFL Condition</b> | 把回溯路径切成小步，每步最多走 CFL 个体素。这里的 CFL 是<b>为了路径精度</b>，不是为了稳定性（半拉格朗日本身无条件稳定） |
| <b>Limit Steps / Max Steps</b> | 速度很大时限制回溯步数，防止 cook 极慢 |
| <b>Limit Batch Size / Max Batch Size</b> | 多个场按采样方式分批一起平流，一批越大越快但越吃内存 |
| <b>Use OpenCL</b> | GPU 加速，但不分批，也<b>不认 Stencil Field</b> |
| <b>Use Timestep / Time Scale</b> | 用真实时间步还是虚构时间；Time Scale 可以让局部“快进”或“慢放” |

官方提示：CFL 设得合适时，Forward Euler 就够用；只有想用更大的 CFL 或关掉 CFL 时才需要更高阶的 Trace Method。

---

# 4. 工程补丁：教科书没讲、但离不开的部分

- <b>限制器的三种退路</b>：教科书讲 MacCormack 时常一笔带过“需要 clamp”，节点把它做成了 None / Clamp / Revert 三选一，外加 Blend 平滑过渡。
- <b>NaN 死循环</b>：关掉 Limit Steps 时，速度场里只要有 NaN，回溯就永远走不完，cook 会卡死。
- <b>分批平流</b>：density、temperature、vel 等多个场共享同一条回溯轨迹，只追踪一次、插值多次，用内存换时间。
- <b>OpenCL 的取舍</b>：GPU 版不分批、不认 stencil，稀疏场景下可能反而不划算。
- <b>虚构时间</b>：关掉 Use Timestep 后可以在一个“假的时间”里平流，比如让某个场单独多走几步。

---

# 5. 同一条特征线的两种走法：Pyro vs FLIP

|  | Pyro（欧拉） | FLIP（混合） |
| --- | --- | --- |
| 速度怎么移动 | 网格上用 Gas Advect Field <b>向后</b>回溯 | 粒子自己沿速度<b>向前</b>积分（粒子平流） |
| 是否经过插值 | 每步都插值 → 耗散 | 速度存在粒子上，平流不插值 → 耗散小 |
| Gas Advect Field 的角色 | 主力：平流 vel、density、temperature 等 | 配角：平流附加的网格场 |

两者解的是同一条特征线 $d\vec{x}/dt=\vec{u}$，区别只在<b>往前追还是往回找</b>。这也是 Pyro 需要 vortex confinement 补涡、而 FLIP 不太需要的原因。

说明：H22 里看不到 solver 的内部网络，上表 FLIP 一栏是按 solver 的工作原理和早期版本结构整理的。

---

# 6. 数学补充

平流能用特征线，而压力只能解全局线性系统，原因见 <mention url="https://app.notion.com/p/2283d2854726803b83a2fd022759e8ed">PDE分类（阶数、线性和双曲/抛物/椭圆）</mention> 的特征线一节。

### 为什么对流不用有限差分（原「流体对流与特征线法」「特征线法 gas advect field」）

对流方程 $\frac{\partial \phi}{\partial t} + \vec{u} \cdot \nabla \phi = 0$ 里的 $\nabla \phi$ 是彻头彻尾的空间微分。按传统数值分析在网格上硬解（纯欧拉法），就必须算空间差分（右边格子减左边格子，除以距离）。

但顺着特征线物质属性不变，干嘛还要算空间差分？顺着特征线往回走，把源头的数值“搬”过来就行了。所以在对流这一步里，有限差分被特征线法（加插值）完全取代：

- <b>CFL 限制</b>：直接对空间微分做差分，流速过快导致一步跨越多个网格时会数值爆炸。
- <b>工程稳定性</b>：“倒退寻路”而非“原地求导”，大步长也不炸。
- <b>对流 ≠ 积分器</b>：对流是一个算子，它调用积分器（Euler/RK3/RK4）寻路，再配合插值搬运数据。
- 有限差分在对流环节被取代，但在<b>压力投影</b>（解泊松方程/算散度）环节依然是核心。

换个说法记上面「两种误差源」那张表：Trace 是寻路引擎，管“找得准不准”；Advection Scheme 管“拿得糊不糊”，MacCormack/BFECC 本质上是把插值糊掉的边缘重新锐化回来的权重调整策略。

---

# 7. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：平流之后必须投影，“对流是局部的，压力是全局的”
- <mention url="https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158">数值耗散问题</mention>：插值耗散的来源和补偿
- <mention url="https://app.notion.com/p/3453d285472680d0ae0deb66f571e535">导数、微分与积分</mention>：物质导数
- <mention url="https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3">Rebuild （Gas Particle to SDF）& Advect （Gas Advect Field）</mention>：FLIP 里 SDF 的重建
- 纯 level set 用 Gas Advect Field 平流 SDF 时，$|\nabla\phi|$ 会逐渐偏离 1，需要 Gas Reinitialize SDF 重新“熨平”

<p />

---

# 8. 术语约定

| 层级 | 推荐术语 | 常用说法 | 用法规则 |
| --- | --- | --- | --- |
| <b>数学层</b> | <b>特征线（Characteristics）</b> | 流线、特征线、特征轨迹 | 放在“<b>数学层 + PDE 理论</b>”，它是“解的轨迹”的连续概念。对流方程的特征线对应迹线（粒子轨迹），只有定常流时才和流线重合。 |
| <b>数值方法层</b> | <b>特征线法 / Semi-Lagrangian 对流</b> | 搬运厂、沿流线积分、特征线积分 | 归入 <b>对流离散/时间积分方法</b>，属于“数值方法设计”。 |
</content>
</page>
