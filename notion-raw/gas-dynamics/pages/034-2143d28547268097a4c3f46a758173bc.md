<!-- notion-backup | exported 2026-12-23T06:42:06Z | id 2143d28547268097a4c3f46a758173bc -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2143d28547268097a4c3f46a758173bc as of 2026-11-02T19:04:29.618Z:
<page url="https://app.notion.com/p/2143d28547268097a4c3f46a758173bc" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2143d28547268097a4c3f46a758173bc","分类":"场运算与滤波","名称":"Gas Blur/<b>Volume Blur </b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
Gas Blur 采用高斯模糊的方式，对流体模拟中的密度场和速度场执行卷积操作。

通过计算每个体素与其邻近体素的加权平均值来平滑数据，实现对物理扩散和粘滞性现象的简化模拟，说到底是一种trick，以更低算力使烟雾、火焰等流体呈现更自然、平滑的视觉效果。

基于Navier-Stokes去计算流体的扩散和粘滞性是非常消耗 CPU资源的。Gas Blur 仅通过简单的空间域卷积（相邻体素加权平均）就能在视觉上欺骗眼睛。

特效艺术家可以通过直接控制模糊半径（Blur Radius）、作用强度甚至配合遮罩（Masking），精确地决定烟雾边缘消散的区域。

在复杂的流体解算中（比如注入了大量高频的扰动场或湍流），速度场（Velocity Field）很容易产生极端的尖锐数值突变。Gas Blur 此时可以充当一个低通滤波器，抹平这些毛刺数据，防止整个模拟发生爆炸。

FLIP 和 Pyro 中的 Gas Blur 没有任何差别。<br />无论是在宏观上被称为“热扩散”、“流体黏度”，还是单纯的“模糊”，到 Houdini 的底层 DOP，Gas Blur 的本质全都是同一个离散拉普拉斯算子<br />在三维体素网格运算中，它就是一个经典的七点差分模板，构建并求解一个稀疏矩阵，计算当前空间点的值与其周围局部邻域平均值的差量，从而抹平空间的高频差异

### 应用场景 三种类型的场

<b>制作粘稠的流体：</b> 对速度场应用适当的 Gas Blur，会抹平流体内部的速度差异，使其运动显得更加整体、粘稠和缓慢。

<b>平滑燃烧与温度扩散：</b> 对温度场（temperature）或燃烧场（burn）进行模糊处理，可以有效避免火焰边缘出现明显的体素网格感，让火焰边缘看起来更柔和自然。

<b>优化密度消散（Dissipation）：</b> 在密度场（density）消散之前先进行轻微的模糊，可以让烟雾的消失过程如云雾般散开，而不是凭空生硬地变淡。

- <b>Gas Blur (DOP)</b>
  - <b>算子类型:</b> 差分算子 (Finite Difference Stencil)
  - <b>3D形式:</b> 7点中心差分算子 (7-point stencil: 6个相邻面 + 1个中心点)
  - <b>数学方程:</b> <code>dq/dt = α * ∇²q</code>
  - <b>计算模式:</b> 隐式时间积分，构建稀疏矩阵后通过 PCG 求解。支持物理边界条件遮罩。
- <b>Volume Blur (SOP)</b>
  - <b>算子类型:</b> 卷积核算子 (Convolution Kernel)
  - <b>3D形式:</b> <code>N³</code> 三维权重矩阵 (例如 3x3x3, 5x5x5)
  - <b>数学方程:</b> <code>q_new = q_old * W</code> (加权求和)
  - <b>计算模式:</b> 显式遍历计算，纯代数乘加，依赖 OpenVDB Filter API 与 CPU 多线程/SIMD 加速。无时间概念。

laplacian是一个数学语义

gas blur gas diffuse以及volume blur这些属于扩散方程的一个近似求解或者精确解，这些属于物理语义

大体对，不过可以再细分一层。其实涉及三种语义，而不是两种：

<b>1. 数学语义：Laplacian ∇²</b>

它只是一个算子，衡量一点的值和邻域平均值的差。它本身不带时间，也不带物理含义，可以出现在很多方程里：

- 扩散方程：∂φ/∂t = D∇²φ
- 压力投影的泊松方程：∇²p = ∇·u（Houdini 里 Gas Project Non Divergent 求解的就是它）
- 波动方程：∂²φ/∂t² = c²∇²φ
- 锐化：φ − k∇²φ，相当于反向扩散

所以 Laplacian 比“扩散”更底层，也更通用。

<b>2. 物理语义：扩散（Gas Diffuse）</b>

Gas Diffuse 的参数是扩散率，并且和 timestep 挂钩，描述的是“单位时间内物质怎么扩散”，这才是严格意义上的物理语义。

<b>3. 信号处理语义：滤波（Gas Blur、Volume Blur）</b>

这两个节点的参数是半径和迭代次数，描述的是<b>几何尺度上的平滑</b>，本质上是卷积核，并不关心时间和物理量纲。严格来说它们属于滤波器语义，只是在某些条件下恰好等价于扩散。

<b>三者如何连起来</b>

- 高斯核是无界、常系数扩散方程的精确解（格林函数），对应关系是 σ² = 2Dt。所以高斯模糊等于在无界域里精确地扩散了时间 t。
- 显式欧拉走一步扩散，φ ← φ + DΔt·∇²φ，展开后就是一个 3×3×3 小卷积核的模糊，这就是一步 Laplacian 平滑。
- 多次盒式模糊（box blur）按中心极限定理逼近高斯，所以迭代的 Volume Blur 是在近似扩散。

<b>等价关系会被打破的情况</b>（这也是区分两种语义的实际意义）

- <b>边界</b>：真实扩散在 Neumann 边界下总量守恒；模糊如果边界补零，边缘的密度会“漏掉”。
- <b>变系数</b>：物理上是 ∇·(D∇φ)，D 随空间变化时不等于 D∇²φ，普通模糊做不到这一点。
- <b>各向异性或非高斯核</b>：这类模糊不再对应各向同性的扩散。
- <b>时间一致性</b>：扩散率绑定 dt，改变 substep 结果基本不变；而模糊半径是按帧（或按步）给的，改变 substep 后强度会跟着变。

一句话概括：Laplacian 是算子，扩散是用这个算子构成的演化方程，Blur 是卷积滤波。三者在“高斯核、无边界、常系数”的条件下会合到一起。
</content>
</page>
