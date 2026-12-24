<!-- notion-backup | exported 2026-12-22T21:51:40Z | id 1ff3d285472680d7a02ad21ce1be2b0f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f as of 2026-11-10T04:21:26.370Z:
<page url="https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f">
<page-discussions discussion-count="1" url="pageDiscussions://1ff3d285-4726-80d7-a02a-d21ce1be2b0f">
<example-discussions>
<discussion id="discussion://1ff3d285-4726-80d7-a02a-d21ce1be2b0f/2373d285-4726-8077-b567-d4c68285340b/2d53d285-4726-80a7-890a-001ce5e0b5a4" comment-count="1" resolved="false" type="comment" context="block">
<comment id="2d53d285-4726-804d-9af6-001d75bb5129" url="https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f?d=2d53d285472680a7890a001ce5e0b5a4&amp;pvs=42#2373d28547268077b567d4c68285340b" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-12-26T03:58:21.263Z">也就是scatter集成了泊松disk分布</comment>
</discussion>
<discussion id="discussion://1ff3d285-4726-80d7-a02a-d21ce1be2b0f/1ff3d285-4726-80d7-a02a-d21ce1be2b0f/94e3d285-4726-82f9-a28b-03cde444b2ce" comment-count="1" resolved="true" type="comment" context="page">
<comment id="2493d285-4726-8035-b1ba-001def23a07d" url="https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f?d=94e3d285472682f9a28b03cde444b2ce&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-08T05:31:40.238Z">一个复合节点，可以拆开看看</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f","主题分组":"POP与粒子","分类":"粒子","名称":"POP Source","求解器":"POP","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 1 节点定位

| 作用 | 典型场景 |
| --- | --- |
| <b>从几何体（SOP Geometry）向粒子系统注入新粒子</b> | 烟花/尘土等持续发射，沙堆边缘补粒，FLIP 二次飞溅 |
| <b>在每个子步（sub‑step）执行</b>：按设定规则采样几何 → 生成 point → 初始化属性 → 并入 POP Solver | 与 <i>POP Location</i>（仅固定点）或 <i>POP Replicate</i>（对已有粒子复制）作区分 |

## 2 内部评估顺序

1. <b>读取 Geometry Source</b>
   - 可直接引用 SOP 路径，也可接收 DOP 对象或四路 Context 输入。
2. <b>根据 </b><i><b>Emission Type</b></i><b> 采样</b>
   - <i>All Points / All Geometry / Points / Scatter onto Surfaces</i> 四种模式。
3. <b>执行 </b><i><b>Birth</b></i><b> 逻辑</b>
   - <i>Impulse</i>（一次性）与 <i>Constant</i>（逐秒）两条管线，可叠加概率化开关。
4. <b>初始化属性</b>（Velocity/Life/ID 等）并打入 <code>stream_*</code> 组。
5. <b>输出到 Solver 链</b>（通常接 <i>POP Solver</i> 第一路紫口）。

---

## 3 参数面板逐项要点

### 3.1 Source 选项

| 关键参数 | 说明与技巧 |
| --- | --- |
| <b>Emission Type</b> | <i>All Points</i> = 全部原点同步发射；<i>Scatter onto Surfaces</i> 会内部调用 Scatter 并可 <i>Relax Iterations</i> 做 Poisson‑disk 分布，适合沙面均匀补粒。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html), [SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |
| <b>Geometry Source</b> | <i>Use Parameter Values</i> → 直接填 SOP 路径；<i>Use DOP Object</i> 只写对象名即可（常用于移动碰撞体尾焰）。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |
| <b>Emission Attribute</b> | 仅在 <i>Scatter</i> 模式生效，控制“多大概率让多边形被选中”，而<b>不是</b>缩放最终粒子数；0 = 绝不产生，1 = 必产。 ([SideFX](https://www.sidefx.com/forum/topic/43467/?utm_source=chatgpt.com)) |
| <b>Relax Iterations / Scale Radii By / Max Relax Radius</b> | 控制散点均匀度与计算开销；值越大越平滑但更慢。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |
| <b>Remove Overlapping</b> | 检测新粒子 <code>pscale</code> 是否与已存在粒子重叠，常用于沙体持续补粒避免“爆粒”。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |

### 3.2 Birth（发射）设置

| 关键控件 | 典型用途 |
| --- | --- |
| <b>Impulse Count / Activation</b> | 爆炸、火花等一次性脉冲；可配合动画或表达式。 |
| <b>Const. Birth Rate</b> | 连续喷射；打开 <i>Probabilistic Emission</i> 可随机分布子步，防止固定位 clump。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |
| <b>Max Sim Points / Max Points per Frame</b> | 设置粒子上限，防止参数失控。 |
| <b>Jitter Birth Time + Interpolate Source</b> | 处理高速发射体：在正/负 Birth Time 与 Forward/Backwards Source 组合下，实现“半帧插值”防止拉丝。 ([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/popsource.html)) |
| <b>Life Expectancy / Variance</b> | 直接写秒数；Variance ≠ 随机百分比而是绝对秒偏差。 |

### 3.3 Attributes（初值）

| 选项 | 说明 |
| --- | --- |
| <b>Inherit Attributes</b> | 默认会复制 <code>v</code>, <code>N</code>, <code>pscale</code> 等；在 SOP 侧准备好自定义属性（如 <code>Cd</code>, <code>p@guid</code>) 可随发射继承。 |
| <b>Velocity / Variance</b> | 若未输入 <code>v</code>，可手动指定初速度；配合 <i>Variance</i>（盒 or 椭球分布）给随机射线效果。 |
| <b>Add ID Attributes</b> | 打开后会生成唯一 <code>i@id</code> 和 <code>i@parentid</code>，方便后续 POP Replicate 或 SOP 处理。 |

<image source="../assets/1ff3d285472680d7a02ad21ce1be2b0f/image.png" />

<image source="../assets/1ff3d285472680d7a02ad21ce1be2b0f/2-image.png" />

其实就是scatter在撒点

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://1ff3d285-4726-80d7-a02a-d21ce1be2b0f/2373d285-4726-8077-b567-d4c68285340b/2d53d285-4726-80a7-890a-001ce5e0b5a4" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="block">
<comment id="2d53d285-4726-804d-9af6-001d75bb5129" url="https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f?d=2d53d285472680a7890a001ce5e0b5a4&amp;pvs=42#2373d28547268077b567d4c68285340b" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-12-26T03:58:21.263Z" by-you="true">也就是scatter集成了泊松disk分布</comment>
</discussion>
<discussion id="discussion://1ff3d285-4726-80d7-a02a-d21ce1be2b0f/1ff3d285-4726-80d7-a02a-d21ce1be2b0f/94e3d285-4726-82f9-a28b-03cde444b2ce" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="2493d285-4726-8035-b1ba-001def23a07d" url="https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f?d=94e3d285472682f9a28b03cde444b2ce&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-08T05:31:40.238Z" by-you="true">一个复合节点，可以拆开看看</comment>
</discussion>
</discussions>
