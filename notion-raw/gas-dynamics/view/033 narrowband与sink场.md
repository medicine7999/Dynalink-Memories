<!-- notion-backup | exported 2026-12-23T06:41:38Z | id 21a3d2854726809a943bc4aaf4623a3c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c as of 2026-01-12T18:49:01.411Z:
<page url="https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<page-discussions discussion-count="1" url="pageDiscussions://21a3d285-4726-809a-943b-c4aaf4623a3c">
<example-discussions>
<discussion id="discussion://21a3d285-4726-809a-943b-c4aaf4623a3c/21a3d285-4726-809a-943b-c4aaf4623a3c/0a43d285-4726-829f-976a-836ac4abdc8d" comment-count="1" resolved="false" type="comment" context="page">
<comment id="21b3d285-4726-80de-983d-001dd576e814" url="https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c?d=0a43d2854726829f976a836ac4abdc8d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-23T09:40:08.915Z">关键和sink场的功能重合了</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c","分类":"ocean layer","名称":"narrowband与sink场","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
## 关键区别：Ocean Source 产生的 "薄层" ≠ FLIP Solver 的 Particle Narrow Band

<table>
<tr>
<td>
<b>功能</b>
</td>
<td>
<b>Ocean Source (或 Wave/Guided/Splash Tank 预设)</b>
</td>
<td>
<b>FLIP Solver 「Enable Particle Narrow Band」</b>
</td>
</tr>
<tr>
<td>
作用时机
</td>
<td>
只负责<b>初始化</b>：在指定深度内填充一层粒子，并提供<i>surface / sink</i>字段在后续每帧删-补粒子
</td>
<td>
<b>每个子步</b>都在 Solver 内检查粒子，凡是超出<i>Bandwidth</i>的深层粒子立即移除，并让压力求解、速度外插只在窄带网格内进行
</td>
</tr>
<tr>
<td>
关注点
</td>
<td>
保证初始粒子数少、符合海面形状
</td>
<td>
持续节省内存、减小压力 Poisson 系统规模，加速 I/O
</td>
</tr>
</table>

<callout>
SideFX 文档说明：Ocean 系列 Tank 多数默认开启 Narrow Band，以进一步压缩粒子与网格规模；而 Narrow Band 的核心目标是"在每步求解时移除深层粒子，显著节省内存"。<br />
</callout>

---

### 1. 粒子内存

- 初始状态已经很轻量，因此 Narrow Band 对粒子数量的"二次削减"有限。
- 但一旦出现<b>飞溅、翻滚浪</b>或碰撞体激起的深柱流，粒子可能被带入更深处；此时 Narrow Band 会自动清理，防止粒子在水下无限积累。

### 2. 压力求解规模

- 即使粒子是薄层，FLIP 网格依旧覆盖整个域。
- 开启 Narrow Band 时，Solver 只把窄带内的 cell 标记为"液体"，其余 cell 当作空气来简化泊松方程，网格线性系统显著变小 → <b>算得更快</b>。

### 3. sink 字段是否已足够？

- Ocean Source 的 <i>sink</i> 只在预设深度以下"剪掉"粒子；若浪花被抛得很高再落回，sink 并不会每次都精确贴合浪面。

### 小结

- <b>Ocean Source 的薄层 ≠ Solver 的 Narrow Band</b>；两者层级不同、侧重点不同。
- 就算初始只有一层粒子，"Enable Particle Narrow Band" 依旧能在 <b>后续求解阶段</b> 提供网格规模减半以上的性能收益，并持续自动清理被卷入深水的多余粒子。
- 因此，在常规影视级海面场景下——即便你只导入 Ocean Source 的 vel/particles——<b>开启 Narrow Band 依然有意义，且几乎没有副作用</b>；只有在深层粒子必须保留或做守恒实验时才考虑关闭。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://21a3d285-4726-809a-943b-c4aaf4623a3c/21a3d285-4726-809a-943b-c4aaf4623a3c/0a43d285-4726-829f-976a-836ac4abdc8d" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="21b3d285-4726-80de-983d-001dd576e814" url="https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c?d=0a43d2854726829f976a836ac4abdc8d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-23T09:40:08.915Z" by-you="true">关键和sink场的功能重合了</comment>
</discussion>
</discussions>
