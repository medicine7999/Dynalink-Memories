<!-- notion-backup | exported 2026-12-22T21:58:00Z | id 29e3d285472680c283c9c2477ac9a75d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d as of 2026-11-02T13:50:58.764Z:
<page url="https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d">
<page-discussions discussion-count="1" url="pageDiscussions://29e3d285-4726-80c2-83c9-c2477ac9a75d">
<example-discussions>
<discussion id="discussion://29e3d285-4726-80c2-83c9-c2477ac9a75d/29e3d285-4726-80c2-83c9-c2477ac9a75d/8883d285-4726-823b-a109-038020f7ae6b" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2e33d285-4726-80df-9690-001db72bfe6a" url="https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d?d=8883d2854726823ba109038020f7ae6b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-01-09T00:50:49.873Z">目录变得可有可无的感觉，想一个目录扫清所有节点太不现实了</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d","分类":"原理","名称":"Geometry Nodes 目录(待删除)","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 🎛️ Attribute（属性操作类）

- <b>Attribute Promote</b>
  <p>
  每个 vertex 会指向一个 point（每个 point 可以指向多个 vertex），多个 vertex 组成 primitive。
  </p>

  <p>
  将属性从 point 层级移动到 vertex 层级时，查找每个 vertex 所关联的 point 即可。
  </p>
- <b>Attribute Blur</b>
  <p>
  对相邻点（基于拓扑或距离）进行平滑处理。
  </p>
- <b>Attribute Interpolate</b>
  <p>
  在几何体之间或拓扑变化时对属性插值。
  </p>
- <b>Attribute From Map</b>
  <p>
  从贴图读取颜色/法线等信息并保存为属性（如 <code>Cd</code>、<code>N</code>）。
  </p>
- <b>Attribute From Volume</b>
  <p>
  从体积（Volume）中导入属性值。
  </p>
- <b>Attribute Cast</b>
  <p>
  转换属性数据类型（例如 float → int），常用于压缩或兼容处理。
  </p>
- <b>Attribute Randomize</b>
  <p>
  利用哈希随机算法为属性生成随机值。
  </p>
- <b>Attribute Noise</b>
  <p>
  为属性生成噪声变化（Perlin、Simplex 等）。
  </p>
- <b>Attribute Adjust（Float / Vector / Integer / Array）</b>
  <p>
  灵活调整或随机化属性值，可指定类型（float、vector、int、array）。
  </p>
- <b>Attribute Remap</b>
  <p>
  将属性值映射到新的范围或曲线。
  </p>
- <b>Attribute Transfer</b>
  <p>
  在两个几何体间基于距离传递属性。
  </p>
- <b>Attribute Expression</b>
  <p>
  通过 VEX 表达式自定义计算逻辑。
  </p>
- <b>Attribute Create / Copy / Delete</b>
  <p>
  增加、复制或删除属性。
  </p>
- <b>Attribute Paint</b>
  <p>
  用笔刷在几何上绘制属性（常用于 mask）。
  </p>
- <b>Attribute Visibility</b>
  <p>
  视窗中是否显示几何体。
  </p>
- <b>Attribute Measure</b>
  <p>
  测量曲率、长度、面积等并生成属性。
  </p>
- <b>Attribute Cluster</b>
  <p>
  基于 k-means 聚类算法生成簇属性。
  </p>

  <p>
  🔸衍生节点：<code>Glue Cluster</code>、<code>Voronoi Fracture</code>
  </p>

---

## 📊 Analysis（分析类）

- <b>Enumerate</b>
  <p>
  生成索引或排序属性。
  </p>
- <b>Graph Color</b>
  <p>
  图论染色，用于分组或避免相邻冲突。
  </p>
- <b>Laplacian</b>
  <p>
  计算拉普拉斯平滑、曲率或网格特征。
  </p>
- <b>Linear Solver</b>
  <p>
  线性方程组求解器，常用于约束或形变。
  </p>
- <b>Mask By Feature</b>
  <p>
  根据几何特征（曲率、角度等）生成 mask。
  </p>
- <b>PolyDoctor</b>
  <p>
  多功能几何修复节点，自动修复拓扑错误。
  </p>
- <b>Winding Number</b>
  <p>
  利用半边结构判断点是否在封闭体内部。
  </p>

---

## 🧍‍♂️ Deform（形变类）

- <b>Transform / Edit / Bend / Peak</b>
  <p>
  几何体变换与局部编辑。
  </p>
- <b>Point Deform</b>
  <p>
  将点层级的形变从源几何传递到目标几何，保持目标属性不变。
  </p>
- <b>Ray</b>
  <p>
  将点投射到几何体表面。
  </p>
- <b>Smooth</b>
  <p>
  类似 Attribute Blur，但作用于位置（P）。
  </p>
- <b>Sculpt</b>
  <p>
  内置类 ZBrush 雕刻工具。
  </p>
- <b>Soft Transform</b>
  <p>
  平滑过渡的局部变换。
  </p>
- <b>Trail</b>
  <p>
  计算速度（<code>v</code>）或加速度（<code>accel</code>）属性。
  </p>

---

## 🪡 Curve / Edge / NURBS（曲线类）

- <b>Curve（Bezier / Polygon / Spline / NURBS）</b>
  <p>
  绘制不同类型的曲线。
  </p>
- <b>Resample</b>
  <p>
  重新采样曲线点，可指定沿 xyz 轴的采样密度。
  </p>
- <b>End / PolySplit</b>
  - <code>End</code>: 闭合曲线 → 1
  - <code>PolySplit</code>: 打断曲线 → 0
- <b>Convert Line</b>
  <p>
  转换曲线类型。
  </p>
- <b>Find Shortest Path</b>
  <p>
  在几何上寻找最短路径。
  </p>
- <b>Detangle</b>
  <p>
  避免线缠绕（常用于 Vellum 模拟）。
  </p>
- <b>Orientation Along Curve</b>
  <p>
  计算切线、法线等方向属性。
  </p>
- <b>Copy to Curves</b>
  <p>
  相当于 <code>Copy to Points</code> + <code>Orient Along Curve</code>。
  </p>
- <b>Skin</b>
  <p>
  将封闭的线转为网格（surface）。
  </p>
- <b>Carve</b>
  <p>
  沿曲线提取部分段落。
  </p>

---

## 🧱 Polygon（多边形操作类）

- <b>Add / Blast / Fuse / Clip / Mirror / Split</b>
  <p>
  增删改分与裁切。
  </p>
- <b>Subdivide / Remesh / Poly Reduce</b>
  <p>
  拓扑细分与重构。
  </p>
- <b>Poly Fill</b>
  <p>
  填补未封闭区域。
  </p>
- <b>Poly Frame</b>
  <p>
  计算切线（<code>tangentuv</code>）。
  </p>
- <b>Rest / ExtractCentroid</b>
  <p>
  生成或提取静态姿态（rest）及中心点属性。
  </p>
- <b>ShrinkWrap</b>
  <p>
  收缩几何体使其贴合目标表面。
  </p>
- <b>Connective Adjust Piece</b>
  <p>
  在 primitive 层级基于 <code>pcfind</code> 和 <code>addprim</code> 创建线约束（常用于动力学约束）。
  </p>
- <b>Connectivity / Partition / Assemble</b>
  <p>
  基于连接性生成 class 属性，用于分组。
  </p>
- <b>Primitive Properties</b>
  <p>
  调整 primitive 局部坐标的缩放旋转平移，或调整 volume 边界。
  </p>
- <b>Facet</b>
  <p>
  多功能节点（如 unique points，为每个 primitive 创建独立点）。
  </p>
- <b>Sort</b>
  <p>
  对 pointnum、primnum 等排序。
  </p>

---

## 🔸 Point（点操作类）

- <b>Point Jitter</b>
  <p>
  基于局部坐标随机偏移点位置。
  </p>
- <b>Point Replicate</b>
  <p>
  生成点的复制体（如粒子分裂效果）。
  </p>

\# Polygon节点目录

<br />- add 增加 支持程序化批量构面，常结合 Attribute Wrangle

\- blast 删除

\- fuse 焊接 依据 Snap Distance 合并同域或邻域点

\- clip 裁切 基于标记属性裁切

\- subdivide 细分

\- mirror 对称复制，自动焊接中线

\- remesh 拓扑等边三角形

\- rest P/N属性生成rest数组

\- split 两个blast分流

\- poly frame 计算切线(tangentuv)

\- poly fill 填补未封闭的polygon

\- poly reduce

\- shrinkwrap 凹面体，将输入表面收缩到目标碰撞表，本质最近点投射

\- connective adjust piece 在primitive层级创建一个restlength的polyline链接两点，一般作为动力学约束\_//主要基于pcfind函数和addprim函数\_

\- Connectivity  根据物体的连接性给属性class

\- extractcentroid提取中心点 常在刚体碎块提取中心点用到/提取物体的动画信息并通过copytopoint传递

\- primitive properties 对primitive进行局部坐标的缩放旋转平移/对volume的border边界框调节

\- facet  unique point为每一个primitive创建单独的point作为顶点- sort
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://29e3d285-4726-80c2-83c9-c2477ac9a75d/29e3d285-4726-80c2-83c9-c2477ac9a75d/8883d285-4726-823b-a109-038020f7ae6b" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2e33d285-4726-80df-9690-001db72bfe6a" url="https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d?d=8883d2854726823ba109038020f7ae6b&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-01-09T00:50:49.873Z" by-you="true">目录变得可有可无的感觉，想一个目录扫清所有节点太不现实了</comment>
</discussion>
</discussions>
