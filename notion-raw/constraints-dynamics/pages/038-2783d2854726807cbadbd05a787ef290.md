<!-- notion-backup | exported 2026-12-23T01:36:11Z | id 2783d2854726807cbadbd05a787ef290 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2783d2854726807cbadbd05a787ef290 as of 2026-11-15T07:42:58.994Z:
<page url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290">
<page-discussions discussion-count="2" url="pageDiscussions://2783d285-4726-807c-badb-d05a787ef290">
<example-discussions>
<discussion id="discussion://2783d285-4726-807c-badb-d05a787ef290/2783d285-4726-807c-badb-d05a787ef290/7943d285-4726-822e-bbba-03e81d6ebbfe" comment-count="1" resolved="false" type="comment" context="page">
<comment id="3aa3d285-4726-803a-9747-001dbc7c2bf2" url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290?d=7943d2854726822ebbba03e81d6ebbfe&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-07-27T22:42:31.207Z">Jacobian矩阵是对自由度的偏导数矩阵<br />它描述了约束变化率与物体位置/速度变化的关系。</comment>
</discussion>
<discussion id="discussion://2783d285-4726-807c-badb-d05a787ef290/2793d285-4726-80ad-b205-cc4168b9fc53/3aa3d285-4726-8063-b40e-001c538fe91e" comment-count="1" resolved="false" type="comment" context="inline" text-context="角速度 w。">
<comment id="3aa3d285-4726-800e-a3aa-001d29a5cf95" url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290?d=3aa3d28547268063b40e001c538fe91e&amp;pvs=42#2793d285472680adb205cc4168b9fc53" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-07-27T22:47:09.251Z">角速度就是旋转自由度在时间上的直接体现</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2783d2854726807cbadbd05a787ef290","主题分组":"Bullet约束","分类":"原理","名称":"<b>Bullet Solver 流程图</b>","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### <b>Bullet Physics SDK (C++ 库)</b> 的封装

- Houdini 的 RBD Bullet Solver 其实就是对 Bullet Physics SDK 的封装。
- Bullet 的碰撞检测与DOP所提供的工具完全不同：
  - Bullet 用 凸分解（Convex Hull）、BVH 树、GJK/EPA 算法来做刚体之间的碰撞。
  - 完全是基于 几何体/凸体 的运算，而不是基于体积场（volume/SDF）的，而hodini自带的rigidbodysolver是基于SDF体积碰撞。
- SideFX 给 Bullet 加了一层 Houdini 的接口：
  - <code>RBD Packed Object</code> 转换为 Bullet 内部的 btRigidBody。
  - <code>RBD Constraints</code> 转换为 Bullet 的 btConstraint。
  - <code>Static Object</code> 转换为 Bullet 的 collision shape。

```markdown
几何体 (Polygon/SOP)
   ↓
[RBD 前处理: Assemble / RBD Pack / RBD Configure]
   ↓
Packed Primitive (代理几何体, 带有质量/形状属性)
   ↓
进入 Bullet Solver 
   ↓
[1. 创建刚体对象]
   ↓
[2. 宽碰撞检测 (Broadphase)]
   ↓
[3. 窄碰撞检测 (Narrowphase)]
   ↓
[4. 约束求解 (Constraints Solver)]
   ↓
[5. 积分与更新 (Integration / Time Step)]
   ↓
输出更新后的 Packed Primitive (P, orient 等属性更新)
```

### 求解顺序

1. <b>收集自由度状态</b>
   - 从每个 RBD 的 transform（位置/旋转矩阵或四元数）提取当前的 6 DOF。
   - 读取线速度 <code>v</code> 和<span discussion-urls="discussion://2783d285-4726-807c-badb-d05a787ef290/2793d285-4726-80ad-b205-cc4168b9fc53/3aa3d285-4726-8063-b40e-001c538fe91e">角速度 </span><span discussion-urls="discussion://2783d285-4726-807c-badb-d05a787ef290/2793d285-4726-80ad-b205-cc4168b9fc53/3aa3d285-4726-8063-b40e-001c538fe91e"><code>w</code></span><span discussion-urls="discussion://2783d285-4726-807c-badb-d05a787ef290/2793d285-4726-80ad-b205-cc4168b9fc53/3aa3d285-4726-8063-b40e-001c538fe91e">。</span>
2. <b>施加外力与内部力</b>
   - 重力、风场、体积力等 → 改变线速度和角速度。
   - 如果有 motor/drive 类约束，会在这一阶段写入速度变化。
3. <b>建立约束方程</b>
   - 生成每个约束的 Jacobian <code>J</code>、偏移量 <code>b</code>，并且分类：
     - 硬约束（pin/hinge/slider/glue/hard）
     - 软约束（spring/conetwist 带软化）
   - 同时构建碰撞约束（contact constraints）。
4. <b>迭代求解（Sequential Impulse / PGS）</b>
   - 解 <code>J v + b = 0</code> 或 <code>C(q) = 0</code>，更新速度 <code>v</code>。
   - 可能会分成多轮：先解碰撞约束（非穿透），再解关节/连接约束。
5. <b>积分更新位置</b>
   - 用修正后的速度和角速度更新刚体的 transform（位移矩阵/旋转矩阵）。
6. <b>位置投影（Position Correction）</b>
   - 修正因数值误差造成的穿透或拉伸（Baumgarte stabilization / split impulse）。

在刚体约束求解中，我们通常需要求解以下脉冲（impulse）方程组：

$Aλ=b$

其中

- $\boldsymbol{\lambda} = [\lambda_1,\lambda_2,\dots,\lambda_n]^T$ 是待求的约束脉冲向量，
- $A = J\,M^{-1}J^T$ 是 n×n的有效质量矩阵（J 为约束雅可比矩阵，M为质量矩阵），
- $\mathbf{b} = -\,\bigl(J\,\mathbf{v} + \mathbf{b}_{\rm bias}\bigr) $汇总了约束误差和偏置量。

由于 $A$ 一般较大且稀疏，常用<b>高斯–赛德尔（Gauss–Seidel）迭代</b>配合投影（clamp）来近似求解。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://2783d285-4726-807c-badb-d05a787ef290/2783d285-4726-807c-badb-d05a787ef290/7943d285-4726-822e-bbba-03e81d6ebbfe" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="3aa3d285-4726-803a-9747-001dbc7c2bf2" url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290?d=7943d2854726822ebbba03e81d6ebbfe&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-07-27T22:42:31.207Z" by-you="true">Jacobian矩阵是对自由度的偏导数矩阵<br />它描述了约束变化率与物体位置/速度变化的关系。</comment>
</discussion>
<discussion id="discussion://2783d285-4726-807c-badb-d05a787ef290/2793d285-4726-80ad-b205-cc4168b9fc53/3aa3d285-4726-8063-b40e-001c538fe91e" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="inline" text-context="角速度 w。">
<comment id="3aa3d285-4726-800e-a3aa-001d29a5cf95" url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290?d=3aa3d28547268063b40e001c538fe91e&amp;pvs=42#2793d285472680adb205cc4168b9fc53" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-07-27T22:47:09.251Z" by-you="true">角速度就是旋转自由度在时间上的直接体现</comment>
</discussion>
</discussions>
