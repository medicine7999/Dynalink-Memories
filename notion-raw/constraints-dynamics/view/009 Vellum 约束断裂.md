<!-- notion-backup | exported 2026-12-22T21:51:50Z | id 74dc8e05e09c4ca9826f0c506f8d8c70 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70 as of 2026-11-10T05:56:13.880Z:
<page url="https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70","主题分组":"Vellum约束","分类":"约束","名称":"Vellum 约束断裂","求解器":"Vellum","约束层级":"位置"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Vellum 引擎基于扩展基于位置的动力学（Extended Position-Based Dynamics, XPBD）架构。

其约束断裂判定同样遵循 <mention url="https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33">Threshold</mention> 的判定结构（测量量越过阈值 → 移除约束），但测量的物理量由速度层的冲量（<mention url="https://app.notion.com/p/4013d285472681e9acceefde8742bdd8">Bullet Glue</mention>）变为了位置层的形变或等效力。

## 约束定义（位置层）

Vellum 的 Glue 约束直接作用于粒子的位置：每个点搜索邻近的、不属于同一 piece 的点，建一条距离约束把两点拉住，$C(\mathbf{x}) = \lVert \mathbf{x}_i - \mathbf{x}_j \rVert - \ell_0$。

## 位置层形变怎么换算成判据

- Stretch Distance：当前位置与目标位置的总距离（即 $\ell$ 与 $\ell_0$ 之差）超过阈值。
- Stretch Ratio：当前距离与静止距离之比超过阈值（具体是 $\ell/\ell_0$ 还是伸长率 $r=(\ell-\ell_0)/\ell_0$：待核实）。
- Stretch Stress：约束的 stress 属性超过阈值（XPBD 理论上约束力 ≈ $\lambda/\Delta t^2$；Vellum 中 stress 的具体计算：待核实）。
- Bend Angle：当前角度与静止角度之差超过阈值，单位为度。
- Bend Stress：弯曲应力超过阈值。

## breakthreshold / breaktype

- 在约束图元上维护 <code>@breakthreshold</code>（float）与 <code>@breaktype</code>（string）。
- breaktype 取值：<code>stretchstress</code>、<code>bendstress</code>、<code>stretchdistance</code>、<code>stretchratio</code>、<code>bendangle</code>；SOP 界面另有 None（不做自动检测）。
- breakthreshold \< 0 时不会断裂。
- 点上也有同名属性，用于 weld 和 branch weld 的断裂。
- 在解算前或每轮迭代后检测阈值并更新 <code>@type</code> 或移除相应约束图元（Vellum 具体在每个子步还是每帧检测：待核实）。
- 也可以在解算过程中手动删除约束图元，完全控制断裂时机。
- 对软化而非断裂的情形，可按阈值分段降低 <code>@stiffness</code> 或提高 <code>@dampingratio</code>。官方做法之一：Stretch 的 Dropoff 设为 Decreasing，使刚度随拉伸降到 0；再在同一距离设 Stretch Distance 断裂，两者同时发生。
- 塑性：Plasticity 有自己的 Threshold，越过后静止状态向当前形态更新（见 Threshold 的“塑性”）。

## 适用范围

断裂作用于所有 Vellum 约束图元，glue 只是其中一种：

- distance、stretch、pin、stitch、glue：本质都是距离型约束，可用 Stretch 类判据（pin 是长度为 0 的距离约束）。
- bend：可用 Bend 类判据。
- weld、hair：五种判据都可用。
- pressure、tet volume 等其他类型能否断裂、用哪种判据：待核实。

相关：<mention url="https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33">Threshold</mention>、<mention url="https://app.notion.com/p/4013d285472681e9acceefde8742bdd8">Bullet Glue</mention>
</content>
</page>
