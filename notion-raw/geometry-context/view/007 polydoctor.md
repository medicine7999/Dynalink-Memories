<!-- notion-backup | exported 2026-12-22T21:50:45Z | id 40b3d285472680388c6ef6c269aece16 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40b3d285472680388c6ef6c269aece16 as of 2026-11-01T17:04:26.262Z:
<page url="https://app.notion.com/p/40b3d285472680388c6ef6c269aece16">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40b3d285472680388c6ef6c269aece16","分类":"原理","名称":"polydoctor","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Houdini 中的 <b>PolyDoctor</b>（SOP）本质上是一个<b>基于图论（Graph Theory）与边界表示（B-Rep）约束的网格拓扑规则校验与重构器</b>。

它的任务是<b>检测并消除违反 2-流形（2-Manifold）流形网格数学定义的几何缺陷</b>，使网格在底层数据结构上满足渲染器、细分算法（Catmull-Clark）以及物理碰撞计算的收敛要求。

其底层工作流程可分为两个阶段：<b>拓扑与几何退化检测（Detection）</b> 以及 <b>确定性修复策略（Repair Strategies）</b>。

### 一、 核心检测原理（Detection）

PolyDoctor 会遍历几何体的拓扑关联表（点-半边-面拓扑图），检查以下维度的合法性：

#### 1. 非流形拓扑检测（Non-Manifold Geometry）

在标准的 2-流形多边形网格中，任何一点的邻域在拓扑上都必须同胚于一个二维开圆盘（或边界上的半圆盘）。PolyDoctor 会寻找破坏该条件的拓扑结构：

- <b>非流形边（Non-manifold Edges）</b>：一条拓扑边（Edge）被 3 个或 3 个以上的多边形共享（例如“T”形相交面、内部隔面）。
- <b>非流形点（Non-manifold Points / Bowtie）</b>：两个或多个独立的面仅通过一个孤立的顶点相连（俗称领结面，Bowtie / Hourglass 结构）。此时该顶点的环绕面集合在拓扑上不连续。

#### 2. 退化图元检测（Degenerate Primitives）

- <b>拓扑退化</b>：面的顶点数小于 3；或者一个面的多个顶点索引（Vertex Index）引用了同一个几何点（Point ID），形成自相交或折叠边。
- <b>几何零面积/近零面积（Zero / Sliver Area）</b>：面的三个或多个顶点在空间几何坐标上重合，或共线导致计算所得的截面面积 \$A \< \\epsilon\$（\$\\epsilon\$ 为用户设置的容差阈值）。此类面会导致面法线（Normal）无法通过叉积有效计算（产生 NaN 或零向量）。

#### 3. 几何自穿透与折叠（Fold-overs）

- <b>重叠与翻转面</b>：共用同一条边的相邻面，其法线夹角接近 \$180\^\\circ\$ 且几何位置极度重叠（面朝反方向折回贴合）。

### 二、 修复与重构策略（Repair Strategies）

检测到异常后，PolyDoctor 提供不同优先级的解算策略，主要操作包括：

#### 1. 拓扑分离与断开（Splitting / Disconnect）

针对非流形结构，最基础的修复方式是<b>拆分拓扑连接</b>：

- <b>拆分领结面（Split Bowties）</b>：对于共享单一顶点的多个面，PolyDoctor 会在几何点位置进行复制，使每个连续的面片组各自拥有独立的几何点（Point），将非流形接触面物理断开为独立连续的曲面块。
- <b>拆分非流形边</b>：对共享同一条边的多余面进行点复制，切断多余面的拓扑缝合关系。

#### 2. 元素剔除（Delete Primitives / Points）

当异常图元无法合理分离时，执行剪除：

- 剔除退化的零面积三角形、共线面和无效图元。
- 剔除所有引发非流形边或自相交的面（Delete Non-Manifold Prims）。
- 清理无面引用的孤立点（Unused Points）。

#### 3. 缝合与重焊（Weld / Snap）

在公差范围内，将距离小于阈值的断开边缘点重新合并，消除由于浮点精度丢失造成的裂缝，但内部会施加约束：<b>合并后不得生成新的非流形边</b>。

#### 4. 面重建与三角化（Triangulate / Quadrangulate）

对于存在内凹、退化或平面度极差的多边形（N-gon），节点内部会调用多边形剖分算法（如 Ear Clipping 耳切法或 Delaunay 约束剖分），将其拆解为合法的基本凸多边形或三角形，以重新建立稳定的拓扑连接。

### 三、 算法运行流程

```txt
输入网格 (GA_Detail)
  │
  ├── 1. 建立拓扑邻接关系缓存（点-半边-面索引）
  │
  ├── 2. 几何公差过滤（计算图元面积、边长、法线有效性）
  │
  ├── 3. 拓扑合法性检验（标记非流形边、非流形点、自引用）
  │
  ├── 4. 执行修复规则（分级执行：忽略 -> 修复/拆分 -> 剔除）
  │
  └── 5. 重构输出几何数据结构（更新点/面表，重建有效属性）
```

PolyDoctor 的设计逻辑以<b>严格的图扑数学有效性</b>为先，因此当遇到极度破碎的拓扑错误时，它的修复策略往往是“切开”或“删除”病态几何，以保证剩余网格的数据结构绝对合规。
</content>
</page>
