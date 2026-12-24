<!-- notion-backup | exported 2026-12-23T06:37:31Z | id 1e63d28547268011a4eaeb5ac7c06129 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129 as of 2026-10-23T13:17:27.837Z:
<page url="https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129","分类":"Solver Pipeline（主流程）","名称":"Gas Extrapolate（速度外推：沿法线的常值延拓）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
<callout color="gray_bg">
<b>一句话</b>：液体的速度只在液体内部有定义。Gas Extrapolate 把表面上的值沿着 SDF 法线方向原样“抄”到外面几格，这样插值和平流跑到液面外时才有数可用。
</callout>

<callout color="red_bg">
<b>旧笔记校正</b>：旧版把 FLIP Solver 碰撞页签上的 <b>Surface Extrapolation</b> 当成了本节点的封装，这不对，它们是两件事。

- <b>Surface Extrapolation</b>（Collisions 页签）：液面离碰撞体在这个体素距离以内时，求解器把它当作碰撞体的一部分。它处理的是<b>液面与碰撞体之间的缝隙</b>，对应的是压力投影节点里的同名选项，见 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention> 的工程补丁。
- <b>Gas Extrapolate</b>：对应 Solver 页签的 <b>Max Cells to Extrapolate / Extrapolation Mode / Automatic Extrapolation By Speed</b>。它处理的是<b>把速度延拓到液体外面</b>。

旧笔记里“用 Gas Extrapolate 把 surface 沿 collision 扩张、Distance 引用 extrapdist”的搭法没有文档依据，已删除。关于 Surface Extrapolation 的调参经验仍然成立，放在第 5 节。
</callout>

---

# 1. 方程

设 $\phi$ 是液体的 SDF（内部为负），法线 $\mathbf n = \nabla\phi / |\nabla\phi|$。外推就是在伪时间 $\tau$ 里解一个沿法线的输运方程：

$$
\frac{\partial q}{\partial \tau} + \mathbf n \cdot \nabla q = 0
$$

它的稳态是：

$$
\mathbf n \cdot \nabla q = 0
$$

<b>几何含义</b>：$q$ 沿每一条法线保持不变。所以液面外某一点的值，就等于它在液面上<b>最近点</b>的值：

$$
q(\mathbf x) = q\big(\mathbf x - \phi(\mathbf x)\,\nabla\phi(\mathbf x)\big)
$$

这是一个 Hamilton–Jacobi 型的一阶方程，和 SDF 本身满足的 $|\nabla\phi| = 1$ 是同一家族（水平集、SDF 与 Eikonal 方程的理论见 <mention url="https://app.notion.com/p/1fe3d2854726802a823ff2a1f11584ca">Eikonal Equation&SDF</mention>）。它不是物理方程，没有对应的真实过程，纯粹是为了数值方法而造的“延拓”。

---

# 2. 离散化：同一个方程，两种算法

文档描述了两条路径，结果在理想情况下相同。

|  | 沿 SDF 传播 | 最近点查询 |
| --- | --- | --- |
| 触发条件 | 默认 | 提供了 <b>Surface Index</b> 和 <b>Geometry</b> |
| 做法 | 从起始等值面开始，沿 SDF 增大方向一层层把值往外推 | 每个外部体素查索引场里记录的最近粒子，在该粒子位置对 Field 插值 |
| 对应上面哪个式子 | 解 $\mathbf n\cdot\nabla q=0$ | 直接用最近点公式 |
| 额外能力 | — | 可配 Valid 场只用有效样本；可先把最近点推出碰撞体 |

具体用的是 fast marching 还是 fast sweeping，文档没有写。

### 为什么 FLIP 离不开它

1. <b>插值模板会越界</b>：G2P 和半拉格朗日回溯都要用周围 8 个格点做插值。粒子在液面附近时，有几个格点在空气里，空气里的速度没有定义。
2. <b>粒子一个子步会跑出液面</b>：走 $v\,\Delta t$ 那么远，沿途都需要速度。外推带宽必须盖住这段距离。这就是 <b>Use Max Speed</b> 按最大速度加宽带宽的原因，和 <mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention> 里 CFL 控制路径误差是同一回事。
3. <b>投影只保证液体内部无散</b>：液体外的速度是外推出来的，不受压力约束，所以外推必须在投影之后做。

---

# 3. 参数 ↔ 方法选项

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Field</b> | 要外推的场，标量 / 向量 / 矩阵都可以，可以一次给多个 |
| <b>Surface Field</b> | 决定从哪里开始、沿哪个方向传播的 SDF，即上式的 $\phi$ |
| <b>Starting Value</b> | 起始等值面，一般就是 0（液面） |
| <b>Extrapolate in Positive Direction</b> | 往 SDF 增大方向推（向外）还是减小方向推（向内） |
| <b>Surface Index Field</b> | 每个体素最近有效粒子的点号，由 Gas Particle to SDF 生成；给了它就切换到最近点算法 |
| <b>Geometry</b> | Surface Index 引用的粒子；它们的 <code>v</code> 也用于 Use Max Speed |
| <b>Valid Field</b> | 0–1 标记哪些样本可信，可由 Variational 投影写出；必须和 Field 对齐 |
| <b>Collision Field</b> | 最近点先被推出这个碰撞 SDF 再采样，避免取到碰撞体内部的无效值 |
| <b>Tolerance</b> | 上面那一步推出碰撞体时的容差 |
| <b>Use Max Distance / Max Distance</b> | 按世界距离限制外推带宽 |
| <b>Use Max Cells / Max Cells</b> | 按体素格数限制外推带宽 |
| <b>Use Max Speed / Source / Scale</b> | 按最大速度加宽带宽，盖住一个子步的移动距离 |
| <b>Clamp Out of Bounds / Clamp Value</b> | 带宽以外的体素统一设成一个值 |

### 在 FLIP Solver 上对应哪几个参数

| FLIP Solver 参数 | 对应本节点 |
| --- | --- |
| Max Cells to Extrapolate | Max Cells |
| Automatic Extrapolation By Speed | Use Max Speed（最终带宽取两者较大值） |
| Extrapolation Mode：Normal / Fast-moving Colliders | 两种外推策略；具体对应上表哪一列，文档没写 |

同一个 Max Cells to Extrapolate 还被另外两处复用：<b>Dynamically Resize Fields</b> 按它给场加边距；<b>Under-Resolved Particles → Use Extrapolated Velocity</b> 用它判断粒子是否还在有效外推范围内。

---

# 4. 工程补丁

- <b>Valid 场防止外推垃圾</b>：投影只更新了真正属于液体的面。如果把没被更新的旧值也当种子，会把错误速度扩散出去。所以 Variational 投影写出 Valid 场，外推只从有效样本出发。
- <b>最近点先推出碰撞体</b>：贴着碰撞体的粒子，最近点可能落在碰撞体内部，那里的速度是碰撞速度而非流体速度。先投影到碰撞体外再采样。
- <b>带宽按速度自适应</b>：快速流体一个子步跑得远，固定格数不够；按速度加宽可以免去手调 Max Cells。
- <b>Clamp 换内存</b>：带宽外设成常数，稀疏场的 tile 就能压缩成常值 tile。这是纯性能考虑。
- <b>外推太窄的症状</b>：飞溅粒子突然减速或拉丝。Under-Resolved 里的 Use Extrapolated Velocity 正是为减少拉丝而设计的，它依赖外推带宽足够。

---

# 5. 附：Surface Extrapolation 参数的调参经验（原笔记保留，已校正含义）

按文档，它的含义是：液面离碰撞体在这个体素距离以内时，当作碰撞体的一部分。这能让流体沿曲面流得更顺，代价是轻微的“粘墙”。

| 取值 | 现象 |
| --- | --- |
| 较大（2–3） | 贴墙更紧、更稳、不容易漏；飞溅被压制，看起来粘 |
| 较小（0.5–1） | 拉丝、薄膜、飞溅更自由；斜面和复杂曲面上容易抖动或轻微渗漏 |
| 0 | 官方不推荐 |

<b>和黏度叠加时</b>：高黏度再加大 Surface Extrapolation，两种“粘”叠在一起，流体几乎不在墙上滑动。可以调小它，或开 Viscosity 里的 <b>Slip on Collision</b> 让切向速度保留下来。

---

# 6. 在 Pyro 和 FLIP 里

- <b>FLIP</b>：有自由液面，速度只在液体里有意义，必须外推。
- <b>Pyro</b>：烟在整个域里都有速度，没有“液体外面”，主流程不需要外推。

这和 P2G / G2P、Variational 投影一样，都是“有没有自由表面”带来的分歧。

---

# 7. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：投影之后才外推；Valid 场和 Surface Extrapolation 选项都在这里
- <mention url="https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe">Gas Particle to Field & Gas Field to Particle（P2G / G2P）</mention>：G2P 插值越界的问题；P2G 的 Extrapolated 是“从粒子外推”，本节点是“沿 SDF 外推”
- <mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>：回溯路径需要外部速度
- <mention url="https://app.notion.com/p/1e63d285472680219517e8d4b80d73e4">Under-Resolved Particles</mention>：Use Extrapolated Velocity
- <mention url="https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3">Rebuild （Gas Particle to SDF）& Advect （Gas Advect Field）</mention>：Surface Index 来自 Gas Particle to SDF
</content>
</page>
