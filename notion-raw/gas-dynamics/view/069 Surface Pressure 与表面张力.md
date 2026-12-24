<!-- notion-backup | exported 2026-12-23T11:38:32Z | id 1e63d2854726804f8ceef9c78f58dd8f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f as of 2026-11-03T15:26:03.623Z:
<page url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<page-discussions discussion-count="3" url="pageDiscussions://1e63d285-4726-804f-8cee-f9c78f58dd8f">
<example-discussions>
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/1e63d285-4726-804f-8cee-f9c78f58dd8f/bf93d285-4726-8294-a671-837b6bf38199" comment-count="2" resolved="false" type="comment" context="page">
<comment id="3b03d285-4726-804d-bc06-001d9a5bcf80" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=bf93d28547268294a671837b6bf38199&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-08-02T10:23:08.588Z">其实就是构建了代表边界条件的矩阵呗</comment>
<comment id="40d3d285-4726-8161-8968-001d81514c5c" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=bf93d28547268294a671837b6bf38199&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:47.142Z">关联黑塞矩阵，关联曲率，关联二阶微分算子（原评论写于 <date start="2025-11-06" />，从《表面张力与曲率》页迁移过来）</comment>
</discussion>
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/c5cb84b9-8167-4b6d-9391-70ce27669fa4/40d3d285-4726-81cf-8600-001c60e40049" comment-count="1" resolved="false" type="comment" context="inline" text-context="压力跳跃（Young–Laplace）：">
<comment id="40d3d285-4726-81e0-9372-001d45ae95cc" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=40d3d285472681cf8600001c60e40049&amp;pvs=42#c5cb84b981674b6d939170ce27669fa4" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:47.668Z">表面张力其实就是两个界面差的压力（原评论写于 <date start="2026-04-19" />，经“曲率/压力计算”页、《表面张力与曲率》页迁移过来）</comment>
</discussion>
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb" comment-count="1" resolved="false" type="comment" context="inline" text-context="FLIP 用 Lev...为界面，内部为负）：">
<comment id="40d3d285-4726-8162-a41d-001d7f48f10c" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=40d3d28547268176854e001c9dcd75bb&amp;pvs=42#4bdbe92c96374f71a2a08ce0081b457c" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:48.163Z">说白了sdf也是离散状态下的sdf。建立在体积下的sdf（原评论写于 <date start="2026-04-18" />，从《表面张力与曲率》页迁移过来）</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f","分类":"压力投影去散度","名称":"Surface Pressure 与表面张力","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
Houdini FLIP 中所谓的"surface tension"本质上就是构造一个 surface pressure 场，并把它丢进 Gas Project Non Divergent。FLIP Solver 不加力项，也不直接改速度，表面张力全部通过压力解起作用。

<code>surfacepressure</code> 场用于在自由液面施加非零边界压力。Gas Project Non Divergent 等压力投影微解算器读取它，液面不再固定为 p = 0，投影时的压力梯度就把这个压差转换成速度修正，从而实现表面张力和其他边界效应。

---

## FLIP Solver 内部链路

以下按 Houdini 22.0.368 的 FLIP Solver 2.0 内部节点核对：

1. <code>match_surfacepressure</code>（Gas Match Field）：把 <code>surfacepressure</code> 对齐到 <code>surface</code>。
2. <code>init_surfacepressure</code>（Gas Linear Combination）：初始化这个场。
3. <code>compute_curvature</code>（Gas Analysis，模式 curvature）：由 <code>surface</code> 计算曲率，直接写进 <code>surfacepressure</code>。
4. <code>scale_curvature</code>（Gas Linear Combination）：乘 <code>Surface Tension</code> 参数 σ。
5. <code>surfacetension_blur</code>（Gas Blur，可选）：由 <code>Enable Surface Tension Blur</code> 控制。这条链上只有这一步有 mask。
6. <code>projectnondivergent</code>（Variational，Adaptive 版同样）：读取 <code>surfacepressure</code>。

- 第 1–5 步在 <code>reinit_fields</code> 阶段运行，由 <code>Enable Surface Tension</code> 控制；第 3–5 步还要求 <code>Surface Tension</code> 不为 0。
- 内部没有 Gas Surface Tension 节点。
- 开启粘性时，<code>surfacepressure</code> 由 <code>projectnondivergent_viscosity</code>（Adaptive 版为 <code>gasprojectnondivergentadaptive2</code>）读取，主投影的 Surface Pressure Field 为空。
- Gas Project Non Divergent Variational 的 <i>Surface Pressure Field</i> 参数默认值就是 <code>surfacepressure</code>。

---

## 压力方程里的位置

自由液面是 Dirichlet 边界，<code>surfacepressure</code> 把它从 p = 0 变成 p = p\_surface。

p\_surface 是已知量，所以只进右端项 b，不改矩阵 A。A 由哪些格子是液体、空气以及体积分数权重决定。也不是所有流体格的 b 都变，只有贴着液面的流体格才变。以五点差分为例，若右邻居 p\_\{i+1,j\} 是空气格，取值 p\_surface，把它移到右边：

$$
\frac{p_{i-1,j} + p_{i,j+1} + p_{i,j-1} - 4p_{i,j}}{h^2} = \frac{\rho}{\Delta t}\,\text{div}_{i,j} - \frac{p_{surface}}{h^2}
$$

Variational 版还带体积分数权重。这里是标准离散推导，Houdini 的求解代码看不到。

- <b>几何项：</b><code>κ = ∇·n</code>（来自 SDF 的 curvature）
- <b>物理量：</b>σ（界面能）
- <b>离散算子：</b>divergence / gradient / Laplacian（Pressure Poisson）
- <b>线性代数：</b>进入贴液面格子的 RHS（b 向量）
- <b>求解器：</b>Gas Project Non Divergent = solve(Ap=b)

---

## 手动控制 surfacepressure

1. <b>张力强度</b>通过 <code>Surface Tension</code> 参数 σ 控制。
2. <b>只有空间变化才起作用。</b>整个液面加同一个常数，压力解只是整体平移，梯度不变，速度也不变。实测一颗下落水球（封闭边界，10 帧）：<code>surfacepressure = 500</code> 与 0 相比，粒子位置最大只差 4.5e-6；<code>surfacepressure = 500*@P.x</code> 让质心偏向 -x 约 0.038。吸附/排斥、吸管吸水、局部张力变化这类控制，都要靠液面上的压力差。开放边界未测。
3. <b>写入位置：</b>FLIP Solver 的 <code>Volume Velocity</code> 输入，它在 <code>reinit_fields</code> 之后、<code>pressure_solve</code> 之前运行。开着张力时，SOP 里写入的值会被 <code>compute_curvature</code> 每步覆盖。只想完全手写时，打开 <code>Enable Surface Tension</code>、把 <code>Surface Tension</code> 设 0，再接 Gas Field Wrangle 写 <code>@surfacepressure</code>，已实测生效。
4. <code>surfacepressure</code> 应与 <code>surface</code> 的尺寸和采样匹配。

---

## 曲率：从 Level Set 到 Hessian

<span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/c5cb84b9-8167-4b6d-9391-70ce27669fa4/40d3d285-4726-81cf-8600-001c60e40049">压力跳跃（Young–Laplace）：</span>

$$
p_{in} - p_{out} = \sigma \kappa
$$

<span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb">FLIP 用 Level Set </span><span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb"><code>φ</code></span><span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb"> 描述液面（</span><span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb"><code>φ = 0</code></span><span discussion-urls="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb"> 为界面，内部为负）：</span>

$$
\mathbf{n} = \frac{\nabla \phi}{|\nabla \phi|}, \quad \kappa = \nabla \cdot \mathbf{n} = \nabla \cdot \left(\frac{\nabla \phi}{|\nabla \phi|}\right)
$$

曲率项可以展开为涉及<b>二阶偏导</b>的形式：

$$
\kappa = \frac{\text{trace}\left[(I - \mathbf{n}\mathbf{n}^T) H(\phi)\right]}{|\nabla \phi|}
$$

这里 <code>H(φ)</code> 是<mention url="https://app.notion.com/p/1fc3d285472680edb3a0d6ba9e58b023">黑塞矩阵：极值判定、曲率与雅可比关系</mention>，包含 <code>φ</code> 的所有二阶偏导，数值上表示界面形状的二阶变化。曲率计算是将 Hessian 投影到界面切平面后取迹：

| 操作 | 数学含义 | 线代意义 |
| --- | --- | --- |
| nnᵀ | 法向外积 | 投影矩阵 |
| I - nnᵀ | 投影到切平面 | 减去法向分量 |
| H | 二阶导矩阵 | 对称矩阵 |
| trace() | 主曲率求和 | Hessian 的迹 |

SDF 满足 <code>|∇φ| = 1</code>，于是 <code>Hn = 0</code>，切平面投影这步自动消失：

$$
\kappa = \text{trace}(H) = \nabla^2 \phi
$$

球形水滴 <code>κ = 2/R</code>，所以内部压力高于外部。

Houdini 这边能从 HDK 头文件 <code>SIM_RawField.h</code> 确认的是：曲率用中心差分，基于 3³ 体素探针，并按场的分辨率钳制，防止噪声数据出现异常大的值。内部是否真的构造 Hessian 再做投影，看不到。

---

## 另一条路线：力项（FLIP Solver 未使用）

N-S 方程里把表面张力写成界面上的体积力（CSF）：

$$
\rho \frac{D\mathbf{u}}{Dt} = -\nabla p + \mu \nabla^2 \mathbf{u} + \mathbf{f}_{\text{ext}} + \mathbf{f}_{\text{st}}
$$

$$
\mathbf{f}_{\text{st}} = -\sigma \kappa \mathbf{n} \, \delta_s = \sigma \kappa \nabla C
$$

- <code>σ</code>：表面张力系数
- <code>κ</code>：曲率
- <code>n</code>：界面外法向
- <code>δₛ</code>：界面 δ 函数（仅在液体表面起作用）
- <code>C</code>：液体体积分数（0–1），其梯度在界面处指向液体内部

对球形水滴，<code>n</code> 朝外、<code>κ > 0</code>，力朝内，所以前面是负号。

Houdini 里对应独立节点 <b>Gas Surface Tension</b>：由 <code>surface</code> SDF 算出与曲率成正比的力，加到速度场上，带 Mask Field。它推平凸起、填平凹陷。这是手动搭建微解算器时的选项，FLIP Solver 没有用它。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="3" shown-count="3">
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/1e63d285-4726-804f-8cee-f9c78f58dd8f/bf93d285-4726-8294-a671-837b6bf38199" comment-count="2" total-comment-count="2" resolved="false" type="comment" context="page">
<comment id="3b03d285-4726-804d-bc06-001d9a5bcf80" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=bf93d28547268294a671837b6bf38199&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-08-02T10:23:08.588Z" by-you="true">其实就是构建了代表边界条件的矩阵呗</comment>
<comment id="40d3d285-4726-8161-8968-001d81514c5c" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=bf93d28547268294a671837b6bf38199&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:47.142Z" by-you="true">关联黑塞矩阵，关联曲率，关联二阶微分算子（原评论写于 <date start="2025-11-06" />，从《表面张力与曲率》页迁移过来）</comment>
</discussion>
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/c5cb84b9-8167-4b6d-9391-70ce27669fa4/40d3d285-4726-81cf-8600-001c60e40049" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="inline" text-context="压力跳跃（Young–Laplace）：">
<comment id="40d3d285-4726-81e0-9372-001d45ae95cc" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=40d3d285472681cf8600001c60e40049&amp;pvs=42#c5cb84b981674b6d939170ce27669fa4" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:47.668Z" by-you="true">表面张力其实就是两个界面差的压力（原评论写于 <date start="2026-04-19" />，经“曲率/压力计算”页、《表面张力与曲率》页迁移过来）</comment>
</discussion>
<discussion id="discussion://1e63d285-4726-804f-8cee-f9c78f58dd8f/4bdbe92c-9637-4f71-a2a0-8ce0081b457c/40d3d285-4726-8176-854e-001c9dcd75bb" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="inline" text-context="FLIP 用 Lev...为界面，内部为负）：">
<comment id="40d3d285-4726-8162-a41d-001d7f48f10c" url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f?d=40d3d28547268176854e001c9dcd75bb&amp;pvs=42#4bdbe92c96374f71a2a08ce0081b457c" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T15:23:48.163Z" by-you="true">说白了sdf也是离散状态下的sdf。建立在体积下的sdf（原评论写于 <date start="2026-04-18" />，从《表面张力与曲率》页迁移过来）</comment>
</discussion>
</discussions>
