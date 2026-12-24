<!-- notion-backup | exported 2026-12-22T22:04:00Z | id 2c53d285472680ae9c07cc15ac96c94b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2c53d285472680ae9c07cc15ac96c94b as of 2026-11-10T04:21:25.545Z:
<page url="https://app.notion.com/p/2c53d285472680ae9c07cc15ac96c94b">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2c53d285472680ae9c07cc15ac96c94b","主题分组":"POP与粒子","分类":"粒子","名称":"pop attract","求解器":"POP","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### Cluster 模式下，POP Attract 会额外执行步骤：

- <b>基于空间划分寻找邻域粒子</b>
- <b>按最邻近 attractor 或 group id 分配 cluster</b>
- <b>为每 cluster 单独计算吸引向量与力场平衡</b>

POP Attract 之所以有 Cluster 功能，是为了在粒子吸引过程中构造局部吸引中心，而不是让所有粒子共享同一个全局目标点，从而实现多中心收缩、分组聚合、结构化吸附等更复杂的动力学行为。

下面是核心机制说明（基于 Houdini 官方文档与实际节点实现原理）：

---

### <b>POP Attract 的本质</b>

POP Attract 的核心是为每个粒子施加一条速度修正，使其趋近某个目标（点、位置、SDF、粒子集合）。一般来说，没有 Cluster 时：

- 所有粒子对同一个 attractor 求偏移（吸引力方向是一致的）
- 动画会呈现整体性收缩、坍缩或聚焦

---

### <b>Cluster 的必要性</b>

引入 Cluster 后，吸引逻辑发生根本变化：

### <b>多吸引源分配机制</b>

开启 Cluster 后，POP Attract 会根据粒子的空间分布或自定义属性，将粒子划分成多个 cluster，每个 cluster 会绑定不同 attract target，形成<b>多重局部吸引中心</b>。

简单理解：节点内部自动构建多个 Attractor Group，每组粒子对应独立吸引点

这使得以下行为：

- 粒子向不同中心聚合，而不是全体集中到一个点
- 自组织结构形成（分群、岛状结构、蜂巢状聚类）
- 模仿生物群体、尘埃聚块、风沙堆积等自然系统

这避免了全局吸力造成：

- 粒子运动轨迹过于线性
- 团簇结构直接塌缩
- 难以形成可控的多焦点聚集

<p />
</content>
</page>
