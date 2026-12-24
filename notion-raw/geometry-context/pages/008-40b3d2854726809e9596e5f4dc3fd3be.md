<!-- notion-backup | exported 2026-12-22T21:51:02Z | id 40b3d2854726809e9596e5f4dc3fd3be -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40b3d2854726809e9596e5f4dc3fd3be as of 2026-11-02T16:55:52.400Z:
<page url="https://app.notion.com/p/40b3d2854726809e9596e5f4dc3fd3be">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40b3d2854726809e9596e5f4dc3fd3be","分类":"原理","名称":"B-Rep<b>与</b>参数化 NURBS","来源":"","状态":"曲线"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在工业 CAD 内核中，B-Rep（边界表示法）<b>与</b>参数化 NURBS（非均匀有理 B 样条）之所以总是被捆绑在一起，是因为它们分别承担了三维实体的两个互补维度：<b>B-Rep 负责“拓扑关系（Topology）”</b>，而 <b>NURBS 负责“几何形状（Geometry）”</b>。两者结合才能在数学上完整定义一个封闭、精确的工业实体。

它们在底层架构中的耦合逻辑包含以下三个层面：

<b>1. 拓扑（B-Rep）与几何（NURBS）的职责分工</b><br />在 CAD 内核的数据结构中，一个三维模型被严格拆分为两套相互引用的数据：

- <b>B-Rep 是拓扑骨架（决定连接关系）</b>：B-Rep 本身不包含任何空间弯曲的数学方程，它只是一张逻辑图，记录“哪个面（Face）与哪个面相邻”、“哪条边（Edge）由哪两个面共享”、“边由哪两个顶点（Vertex）界定”，以及“法线朝向哪边代表实体内部”。
- <b>NURBS 是几何载体（决定空间形态）</b>：拓扑图中的每一个面（Face）和每一条边（Edge），都必须挂载具体的空间数学方程才能在三维坐标系中具象化。NURBS 提供了统一的数学公式，不仅能表达自由曲面，还能无损、精确地表达平面、圆柱面、球面、圆锥面等标准解析几何。因此，CAD 内核直接以 NURBS（配合基礎解析方程）作为 B-Rep 拓扑节点的底层几何载荷。

<b>2. 解决 NURBS 的“矩形域局限”必须依赖 B-Rep 修剪</b><br />从数学定义上看，一张标准的 NURBS 曲面由 U、V 两个方向的参数网格构成，它在拓扑上永远是一块“四边矩形面片”。

- 如果仅使用纯 NURBS，要在曲面上挖一个圆孔，或者让两个圆柱体垂直相交，单靠调整矩形网格的控制点（CV 点）是无法实现的。
- 引入 B-Rep 后，内核可以通过曲面求交计算出相交曲线，并将该曲线映射到 NURBS 的 UV 参数空间中，形成一个闭合的拓扑环（Loop）。B-Rep 的 Face 节点会记录：“仅保留该闭合环内部的 NURBS 区域，裁剪掉外部区域”。这种“被拓扑环修剪过的 NURBS（Trimmed NURBS）”正是现代 CAD 能够构造任意复杂机械零件的核心机制。

<b>3. 跨系统数据交换（STEP / IGES）的统一数学标准</b><br />在进行布尔运算或导出工业标准格式（如 STEP）时，不同类型的几何面如果采用各自的独立方程，求交算法会极其繁琐。由于 NURBS 具备数学上的超集特性（既能统一表达二次解析曲面，又能表达高阶自由曲面），工业 CAD 内核将 NURBS 设为默认的通用几何底座：当两个特殊曲面发生复杂相交、变形或跨软件转换时，内核会将它们统一转化为 NURBS 方程进行交线求解，再将求解出的边界写入 B-Rep 的拓扑树中。

简而言之，没有 NURBS，B-Rep 只是一张没有空间形状的抽象连通图；没有 B-Rep 的拓扑修剪与缝合，NURBS 只能是一堆无法拼合成闭合实体的四边矩形面片。两者在现代 CAD 内核中是不可分割的同一套数据结构。
</content>
</page>
