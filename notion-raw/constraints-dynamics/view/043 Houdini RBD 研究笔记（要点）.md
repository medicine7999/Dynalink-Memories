<!-- notion-backup | exported 2026-12-22T21:50:50Z | id 2063d285472680b3b986d96364c72938 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2063d285472680b3b986d96364c72938 as of 2026-11-10T04:21:24.664Z:
<page url="https://app.notion.com/p/2063d285472680b3b986d96364c72938">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2063d285472680b3b986d96364c72938","主题分组":"模拟案例与应用","分类":"技巧","名称":"Houdini RBD 研究笔记（要点）","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
原文：[Houdini RBD 研究笔记（cnblogs, 2016）](https://www.cnblogs.com/peng-vfx/p/5980398.html)

### 要点

- <b>Packed 变换</b>：<code>intrinsic:packedfulltransform</code>（4×4）只读；要改就改 <code>intrinsic:transform</code>（3×3，旋转/缩放/skew）或 <code>@P</code>，full transform 会跟着变。用 <code>primintrinsic()</code> 读、<code>setprimintrinsic()</code> 写。
- <b>缩放 Packed RBD 后碰撞不更新</b>：DOP 用的还是起始帧的 Guide Geometry。把该 prim 第一个点的 <code>id</code> 设为 -1，强迫 DOP 重新计算碰撞体（据 SideFX 的 Jeff，是当时唯一的办法）。
- <b>Constraint Network</b>：每两个点组成的 polygon 是一条约束，每个点是一个 Anchor。被打断的约束进 <code>broken</code> 组，之后被忽略；当时只有 Glue 约束能被 Bullet 打断。
- <b>各类约束的 prim 属性</b>：线性约束 force/distance；旋转约束 torque/angle；Glue 约束 impact。
- <b>四种 Anchor</b>（由 <code>name</code>、<code>anchor_type</code>、<code>anchor_id</code> 决定）：World Space（无有效 name）、Relative Offset（有效 name 且 anchor\_id=-1）、Point（anchor\_id 为有效点号，拓扑会变时加 <code>anchor_pid</code>/<code>anchor_vid</code>）、Agent（绑到 agent transform）。
- <b>约束自由度</b>：<code>condof</code>（0–3）；<code>condir</code> 在 1 自由度时是平面法向，在 2 自由度时是轴向。
- <b>hou.PackedPrim</b>：<code>transform()</code> 返回局部 3×3；<code>fullTransform()</code> 返回含点位移和内部变换的 4×4；<code>setTransform(m4)</code> 设置局部 3×3 和点位移。
</content>
</page>
