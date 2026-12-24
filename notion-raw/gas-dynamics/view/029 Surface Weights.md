<!-- notion-backup | exported 2026-12-23T06:39:45Z | id 21f3d2854726804f9aa4d46670ff9d6e -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e as of 2026-10-22T13:47:16.233Z:
<page url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<page-discussions discussion-count="1" url="pageDiscussions://21f3d285-4726-804f-9aa4-d46670ff9d6e">
<example-discussions>
<discussion id="discussion://21f3d285-4726-804f-9aa4-d46670ff9d6e/21f3d285-4726-804f-9aa4-d46670ff9d6e/bdb3d285-4726-83be-bf5e-8319157cf55b" comment-count="2" resolved="false" type="comment" context="page">
<comment id="23f3d285-4726-80fd-95e2-001d43f52f90" url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e?d=bdb3d285472683bebf5e8319157cf55b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-07-29T01:45:06.315Z">Collision Weight</comment>
<comment id="23f3d285-4726-804f-8a65-001d0f7f49ef" url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e?d=bdb3d285472683bebf5e8319157cf55b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-07-29T01:45:13.106Z">surfaceweights</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e","分类":"边界与碰撞约束","名称":"Surface Weights","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
所属锚点：<mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention>（surfaceweights 管自由面一侧的 p = 0 条件，collisionweights 管固体一侧的不穿透条件）

表面权重（surfaceweights）来自 <b>流体自由面 SDF</b>，而碰撞权重（collisionweights）才来自 <b>碰撞体 SDF</b>。两者在来源、采样维度与求解器中的角色都不同。

---

## 精确区分两种权重

<table>
<tr>
<td>
名称
</td>
<td>
来源 SDF
</td>
<td>
存储类型
</td>
<td>
物理意义
</td>
<td>
主要用在
</td>
</tr>
<tr>
<td>
<b>Surface Weight</b><code>surfaceweights</code>
</td>
<td>
<b>Surface SDF</b>（流体 ⇔ 空气）
</td>
<td>
标量雾体（体积分数）中心采样
</td>
<td>
一个体素里有多少体积是“流体”
</td>
<td>
Poisson 压力投影、粘度、窄带自适应
</td>
</tr>
<tr>
<td>
<b>Collision Weight</b><code>collisionweights</code>
</td>
<td>
<b>Collision SDF</b>（流体 ⇔ 固体）
</td>
<td>
向量雾体（面积分数）面向量采样
</td>
<td>
一个体素六个面各有多少面积被固体遮挡
</td>
<td>
Poisson 压力投影、粘度、固体–流体耦合
</td>
</tr>
</table>

Surface Weights Field – “stores the percentage of fluid between pressure samples…通常用 Gas SDF To Fog 计算” (sidefx.com)

<i>Collision Weights Field</i> – “stores the <b>percentage that a face of a voxel is inside a collision object</b>…通常也用 <b>Gas SDF To Fog</b> 计算” ([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gasprojectnondivergentadaptive.html))

---

## 逐条核对你描述中的要点

<table>
<tr>
<td>
你写的内容
</td>
<td>
是否适用于 Surface Weight？
</td>
<td>
说明
</td>
</tr>
<tr>
<td>
“根据<b>碰撞体 SDF</b>生成”
</td>
<td>
❌
</td>
<td>
这描述的是 <i>collisionweights</i>；surfaceweights 应当取 <b>自由面 SDF</b>。
</td>
</tr>
<tr>
<td>
“0 = 完全固体，1 = 完全流体”
</td>
<td>
❌
</td>
<td>
对 surfaceweights 而言 0 = 空气，1 = 流体；“固体”并不参与。
</td>
</tr>
<tr>
<td>
“在压力求解时让流体更真实地附着/滑动物体表面”
</td>
<td>
⬆️部分适用
</td>
<td>
流体附着/滑动主要靠 collisionweights + collisionvel；surfaceweights 负责自由面隐式单元的准确性。
</td>
</tr>
<tr>
<td>
“写入 <code>surface_weight</code> 体积通道”
</td>
<td>
✔️格式正确
</td>
<td>
Houdini 默认字段名是 <code>surfaceweights</code>（复数）；放在 Volume Motion ▸ <i>Surface Weight</i> 端口。
</td>
</tr>
<tr>
<td>
“采样体素中心到几何表面的最短距离并归一化”
</td>
<td>
⬆️概念对但对象应改
</td>
<td>
这步针对 <b>Surface SDF</b>（流体表面），而非碰撞体 SDF。
</td>
</tr>
</table>

---

## 正确生成 Surface Weight 的三步

1. <b>Surface SDF</b>
   - 粒子 ↦ <code>Particle Fluid Surface</code>，或 <code>VDB from Particles</code> 得到 signed distance。
2. <b>Gas SDF To Fog</b>
   - <b>SDF Field</b> = <code>surface</code>
   - <b>Destination Field</b> = <code>surfaceweights</code>
   - 采样方法选 <i>Volume Fraction</i> 或 <i>Supersampling</i> 以获得 0–1 体积分数。 ([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gassdftofog.html))
3. <b>接线到求解器</b>
   - 在 <code>FLIP Solver ▸ Volume Motion</code> 面板的 <b>Surface Weight</b> 字段里填 <code>surfaceweights</code>；同时仍需传入 <code>surface</code> SDF。

这样 Poisson-solver 在被自由面“斜切”的单元里会按体积分数缩放对角系数，避免阶梯伪影和体积抖动。

---

### 提醒：何时需要 Collision Weight

- <b>固体几何体</b> 参与流体时（船体、杯壁等）
  <p>
  → 将碰撞体 SDF 转换成 <code>collisionweights</code>（向量雾体）并连到 <code>Collision Weights</code> 端口。
  </p>
- 如果留空，FLIP Solver 会根据 <i>Volume Fraction Method</i> 参数现场自动生成，但自建体积分数通常更精确。

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://21f3d285-4726-804f-9aa4-d46670ff9d6e/21f3d285-4726-804f-9aa4-d46670ff9d6e/bdb3d285-4726-83be-bf5e-8319157cf55b" comment-count="2" total-comment-count="2" resolved="false" type="comment" context="page">
<comment id="23f3d285-4726-80fd-95e2-001d43f52f90" url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e?d=bdb3d285472683bebf5e8319157cf55b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-07-29T01:45:06.315Z" by-you="true">Collision Weight</comment>
<comment id="23f3d285-4726-804f-8a65-001d0f7f49ef" url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e?d=bdb3d285472683bebf5e8319157cf55b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-07-29T01:45:13.106Z" by-you="true">surfaceweights</comment>
</discussion>
</discussions>
