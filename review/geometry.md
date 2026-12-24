# Geometry Context 分拣清单

2026-12-18 读完全部 72 篇（库里没有子页面）。这份清单只是建议，Notion 里一个字都没动。每篇只出现一次。合并时主页留下，其余页面的要点并进主页，"要保留"后面写的是并过去时不能丢的东西，多半是你自己的原话和直觉。

## 两个视角

数据结构视角回答"东西怎么存、谁是谁的邻居"，运算视角回答"在这些东西上做什么数学"。你在数据结构与运算里定下了四种结构：点云、网格、体积、变换单元；按你说的把曲线单列，结构这条轴就是五种。运算这条轴我分成七类：邻域查询、扩散与拉普拉斯、梯度与法线、距离与内外、连通与路径、结构之间的转换、形变与插值权重。

两条轴咬合的地方是"邻居"。一个跨结构的运算，写法几乎都是"对每个元素取它的邻居，按权重加起来，再和自己比"；数据结构只负责回答邻居是谁、权重怎么来。拉普拉斯最清楚：Lap(f) = Σ wᵢ (fᵢ − f)。网格上邻居是共享边的点，权重是余切权重；体积上邻居是索引差 1 的 6 个体素，权重是 1/h²；点云上邻居是半径内的点，权重是按距离衰减的核；曲线上邻居就是前后两个 vertex。同一个式子，每种结构各给一套"邻居 + 权重"。

所以扩散、平滑、平均曲率流、热方法测地线，在你的库里散在网格页和体积页，其实是同一个运算换了数据结构。黎曼积分页开头的树状图（Volume 走差分，Geometry 走泛函最小化）和 cellular automaton 页的"局部规则到全局秩序"说的都是这件事，适合当运算这条轴的总纲；语境分析里的线代、图论、离散微分几何三种语境，对应的是这些运算用哪套数学来写。

## 运算 × 数据结构

72 篇里有近 40 篇能落进这张表，同一行就是同一个运算在不同结构上的样子；括号里是合并进来的页。

| 运算 | 点云 | 网格 | 曲线 | 体积 |
| --- | --- | --- | --- | --- |
| 邻域查询 | pcfind&pcopen；哈希表（含 Hash Grid）；加速结构 | neighbor（半边）；Ray/Intersect；Group 的端点判断 | PolyFrame 的前后 vertex | 体素的位置坐标@P（含 Volume Fuction）；VDB Data Structure（含 leaf node） |
| 扩散与拉普拉斯 | 空 | 几何体中的扩散项（含 Laplace-Beltrami）；黎曼积分的 Smooth、Relax | 空 | Volume Convolve；VDB 一览的核函数表 |
| 梯度与法线 | 空 | 法线与梯度（含从 DDG 看法线、reserve和winding、Cusp） | PolyFrame 的切线；Trail 的差分 | SDF Gradient；外微分代数（含 Curl Noise） |
| 距离与内外 | VDB From Particles（存距离） | reserve和winding 的 winding number；Laplace-Beltrami 的热方法 | 空 | VDB格式的SDF；vdb combine；volume break |
| 连通与路径 | 空 | Connectivity与BFS并查集分岛（含 Connectivity）；Dijkstra；黎曼积分的最短路径 | 空 | 空 |
| 结构之间的转换 | 点云→体积：VDB From Particles、Volume Rasterization | 网格→体积：VDB 一览的 Polygon 转 SDF；网格→平面：UV Project；网格重采样：remesh | 曲线→网格：Curve曲面建模、Polybridge | 体积→网格：空 |
| 形变与插值权重 | 空 | Deform 的 Point Deform；黎曼积分的形变表 | Ramp（一维插值） | Deform 的 FFD 格子（三线性权重） |

变换单元这一列只有 Instance&Copy to Points 一篇，它的运算就是"基乘系数矩阵"，不单列。跨所有格子的总纲是黎曼积分、cellular automaton 和数据结构及其算法（图论那一套就是"邻居"的通用写法）。

空格子是你还没写到的地方，也正好是讲解页最该补的：点云上的扩散和法线（半径内的 attribute blur、用邻域协方差估法线）、体积上的连通（VDB Segment by Connectivity）、体积转网格（Convert VDB）、曲线上的平滑。补齐之后，每一行读下来就是"同一个运算，换了邻居和权重"。

## 曲线一体

曲线在存储上和网格一样是点、顶点、图元三层，但它的运算全都围绕一个参数 u 展开，所以结构和运算放在一起写成一块。把 u 换成时间就是 channel，换成 0 到 1 的输入就是 Ramp，换成两个参数 (u,v) 就是 NURBS 曲面，这几篇因此都归到曲线下面，CHOP 两篇不必另开目录。

- 结构：数据结构与运算里关于 NURBS 的那段（控制点不在曲线上；primuv、primuvconvert、vertexcurveparam；直接读 @P 算出来的是控制点折线这个坑），B-Rep与参数化 NURBS（含 claude对比、解析几何与插值几何）。
- 沿 u 求值与重采样：数据结构与运算的 VEX 对照表，Curve曲面建模里的 Resample。
- 切线与标架：PolyFrame（中心差分切线、closed 属性），Trail（前向、中心、后向差分）。
- 曲线之间插值建面：Curve曲面建模的 Loft、Sweep、Skin，Polybridge。你那句"本质是曲线间插值加空间定位映射"当这一节的开头。
- 截取与重映射：Curve曲面建模里你对 Carve（参数区间截取）和 Creep（坐标重映射）的理解。
- 一维映射：Ramp（各插值类型对应的基函数）。
- 时间曲线：channel原理 + channel的替代实现（clip、look at 的两版代码、四种替代模式和节点对照表）。

合起来是一篇"曲线：参数 u 上的结构与运算"讲解页，Curve曲面建模当主页。

## 结构定义页与迁出的页

不属于某个运算、只回答"这种结构怎么存"的页，按结构归位：

- 总纲：数据结构与运算（四种结构的定义，加上曲线是五种）、引言、语境分析、数据结构及其算法（含图结构、正则图、数组）。
- 网格：neighbor（半边，点、顶点、图元三层）、拓扑（含 polydoctor，网格合法性）、Blast/Delete（网格怎么删元素）。
- 体积：VDB Data Structure（含 leaf node）、SPGrid与openVDB、VDB 一览（节点索引）、体素的位置坐标@P（含 Volume Fuction）。
- 点云：没有单独的结构页，它的结构就是"点 + 属性 + 外挂的空间索引"，所以加速结构、哈希表、pcfind&pcopen 既是它的结构页，也是邻域查询这一行。
- 变换单元：Instance&Copy to Points。
- 属性层（五种结构共用）：Attribute Cast（存储精度）、Attribute Randomize（含 For each随机变量）、Group（组就是属性）、Geometry Nodes 目录里 Attribute Promote 那一条，以及待定的 Metadata & Attributes。

不在这两个视角里、建议迁出几何库的：交错之地和 Detangle 去约束动力学或 Bullet 4；自相似性的树部分去 Treefold，河曲侵蚀和岩石建模放一起；Snippet 里的 Suction Force 去 FLIP；Viewport&Interface、rebelway、互斥锁各自去界面速查、课程记录、计算机基础（后两篇仍等你定去留）。VEX 与 VOP：按语义查找是工具索引，留着当 VEX 入口，不归轴。

## 对迁移的意思

讲解页按运算做，一行一页：同一个运算在每种结构上的"邻居 + 权重"并排放。结构页做成短的定义卡，讲解页引用它们，不重复写。目录就是两条轴：

- 总纲：数据结构与运算、引言、语境分析、黎曼积分、数据结构及其算法、cellular automaton。
- 结构：点云、网格、曲线、体积、变换单元、属性层。
- 运算：邻域查询、扩散与拉普拉斯、梯度与法线、距离与内外、连通与路径、结构转换、形变与插值权重。

我建议先做扩散与拉普拉斯这一页，因为网格和体积两格的材料已经齐了，只缺点云和曲线两格，做完就能验证这个视角站不站得住。其次是梯度与法线和距离与内外。

按这个视角，下面逐篇建议里有几处要改：SDF Gradient 归梯度与法线的体积格，不再并进 vdb combine；Volume Convolve 归扩散的体积格；法线组和扩散组不再是两篇网格专题，而是运算讲解页的网格部分；外微分代数（含 Curl Noise）留在几何库，不迁去流体；CHOP 两篇归曲线，不另开目录。下面对应的条目已按此改好，其余逐篇建议不变。

## 逐篇处理建议

下面按处理方式列出每一篇的建议；归到哪一格，以上面的表为准。

总数：丢掉 2 篇；合并 17 组（17 篇主页吸收 25 篇，另有 1 篇并到库外）；单独重写 5 篇；单独做成 HTML 讲解页 4 篇（另有 5 组合并后也建议做成 HTML）；原样保留 14 篇；待你拍板 4 篇，另加 3 个要你定的问题。

## 先看这几条

1. Geometry Nodes 目录（待删除）可以删，但页尾那段旧笔记里有 5 条单节点页没有的细节，删之前要先迁走，见"丢掉"。
2. 法线有 4 篇、拉普拉斯和扩散有 2 篇，余切公式和 Δx = −2Hn 在几篇里重复出现。合并成两篇讲解页收益最大。
3. vdb combine 里的 smooth min 公式已经坏了，pcfind&pcopen 并入段的公式被转义成乱码，迁移时要重写，不能直接搬。
4. 大约 20 篇还在用 LaTeX，迁移时统一改成纯文本公式。黎曼积分、Laplace-Beltrami 算子两个标题建议改成描述性名字。
5. 6 篇内容不属于几何，建议迁移时直接放到别的目录：交错之地、Detangle（约束动力学）、Snippet 里的 Suction Force（FLIP）、自相似性里讲树的部分（Treefold）、岩石建模（建模/look-dev）、Viewport&Interface（界面速查）。

## 丢掉（2）

- [Geometry Nodes 目录(待删除)](https://app.notion.com/p/29e3d285472680c283c9c2477ac9a75d)：你自己标了待删除，上半部分是 AI 整理的节点目录，和单节点页全部重复。删之前把页尾旧笔记的 5 条迁走：shrinkwrap 本质是最近点投射；split 等于两个 blast 分流；extractcentroid 给刚体碎块提中心、配合 copytopoints 传动画；Attribute Promote 里"每个 vertex 指向一个 point，提升时查 vertex 关联的 point"；Connective Adjust Piece 是 pcfind + addprim 建带 restlength 的线约束。Attribute Promote 那条放进数据结构与运算，extractcentroid 和 Connective Adjust Piece 放进交错之地（都是刚体碎块的做法），shrinkwrap 和 split 两条放进 Snippet 拆出来的 VEX 片段页。
- [pointdeform和bend等怎么原理化思考](https://app.notion.com/p/4103d28547268011be74cbd1d31194ad)：空页，只有标题。黎曼积分末尾那张表已经回答了它（Point Deform 是能量最小化，Bend、Twist 是显式坐标变换），把这个问题作为一句话写进 Deform 页即可。

## 合并（17 组）

1. 连通性。主页 [Connectivity与BFS并查集分岛](https://app.notion.com/p/4013d2854726817cb873ccef9d0b2940)，并入 [Connectivity](https://app.notion.com/p/24a3d2854726804d827ceb0bba405066)。要保留：Point 连通（共享点即相邻）和 Primitive 连通（共享整条边才相邻）的区分，这是主页没有的。合并后主页要重写：去掉 LaTeX，"雅可比矩阵"改成描述性说法（那里其实指的是整体系统矩阵的块对角结构）。
2. 随机。主页 [Attribute Randomize 统计分布](https://app.notion.com/p/4013d2854726819a9459dfe60110845e)，并入 [For each随机变量](https://app.notion.com/p/1e43d285472680499bf8ef02635ec4a6)。要保留：Metadata 节点读 iteration、用 iter 和 ptnum 组合做种子的那段 VEX。
3. 网格上的拉普拉斯与扩散。主页 [几何体中的 扩散项](https://app.notion.com/p/4013d2854726812c8163c5aad68f5501)，并入 [Laplace-Beltrami 算子](https://app.notion.com/p/4013d2854726812bb2b2c01b0b03f2b1)。要保留：你的首句"雕刻笔刷划一下就是算了一次扩散"；表面拓扑像渔网、体拓扑像脚手架的比喻；"怪不得 attribute blur 有 volume 和 surface 选项"；蒙皮权重、热方法、四面体软体三个例子；伞形算子和余切算子的区别、平滑就是平均曲率流。去掉 AI 拟人口吻。这组是扩散讲解页的网格部分。
4. 法线。主页 [法线与梯度](https://app.notion.com/p/4013d2854726817182c5db858fa8bf56)，并入 [从离散微分几何的角度看法线的操作](https://app.notion.com/p/4013d285472681db994ce55027030497)、[reserve和winding number](https://app.notion.com/p/4013d2854726818dace8e366c2c34e0c)、[Cusp polygon（normal）](https://app.notion.com/p/2223d285472680cc947dc92c0bec28fb)。要保留：你的问题"polygon 是否也是在算梯度"；“Winding 决定输入向量的顺序，叉乘输出法线”和"Houdini 把法线功能零碎地分散在各个节点当中"两句原话；Reverse 是执行者、Winding Number 是探测器；Cusp 是"过时的概念"这个判断和那张节点表；硬边、软边的定义。余切公式只留一份，放在第 3 组，这里链过去。reserve 页说 PolyDoctor 底层用 winding number，没核实，合并时标成待查。这组是梯度与法线讲解页的网格部分。
5. 拓扑质量。主页 [拓扑](https://app.notion.com/p/40a3d2854726806ba19ce3c468ea00cb)，并入 [polydoctor](https://app.notion.com/p/40b3d285472680388c6ef6c269aece16)。两篇都是 AI 长文，2-流形、非流形边、退化面重复。polydoctor 的检测和修复流程作为一节并进来。两篇的公式都被转义成乱码，要重写。
6. 曲线建面。主页 [Curve曲面建模](https://app.notion.com/p/1fd3d2854726809f9fb1d5cacfb9a381)，并入 [Polybridge](https://app.notion.com/p/23f3d2854726806db28fde9eb46b0895)。要保留：你的"Loft/Sweep 本质是曲线间插值加空间定位映射"，以及对 Creep（坐标重映射，不是射线投射）和 Carve（参数区间截取）的理解。主页要清理：外链里带 chatgpt 跟踪参数；“Skin 依赖 Delaunay”是推测，删掉或标待查。
7. CAD 与网格。主页 [B-Rep与参数化 NURBS](https://app.notion.com/p/40b3d2854726809e9596e5f4dc3fd3be)，并入 [claude对比](https://app.notion.com/p/40d3d285472680c7a4e0e9f2459f0f9c)（其实是 Rhino 与 Houdini 对比）和 [解析几何与插值几何](https://app.notion.com/p/40b3d285472680949a7cc660b990b981)（一张对比表）。三篇都是 AI 回答，讲的是同一件事，合起来一篇就够。
8. CHOP。主页 [channel的替代实现](https://app.notion.com/p/40c3d2854726804a8e10c5de2ea5ca35)，并入 [channel原理 时间信号/动画曲线的计算](https://app.notion.com/p/40c3d285472680aea89dc44277b42609)。两篇是同一次对话的前后两段。要保留：clip 的定义和四种 clip 含义；look at 的 CHOP 与 VEX 两版代码和对照表；四种替代模式和全部节点对照表。这组归曲线一体那一节。
9. VDB 树结构。主页 [VDB Data Structure（配图重写）](https://app.notion.com/p/2553d2854726807d8ea7e90f50ca6577)，并入 [leaf node](https://app.notion.com/p/4013d28547268122aef4f6cb52ee0840)。主页本身内容泛，leaf node 补上了精确的 (5,4,3) 配置、两套掩码和 tile 的定义。标题本来就写着要配图重写，合并后建议做成 HTML 讲解页。
10. SDF。主页 [vdb combine （SDF boolean）](https://app.notion.com/p/2553d2854726803887fbf1e5b55657ed)，并入 [VDB格式的SDF其实是SDF的离散的网格表达](https://app.notion.com/p/3403d28547268037af82c7f9ac90af0e)、[SDF Gradient](https://app.notion.com/p/2553d28547268054b2baf0d5ea90e288)、[volume break](https://app.notion.com/p/2553d285472680138a7fea534227250e)，再从 VDB 一览挪来开头那段"Polygon 转 SDF 三步"。要保留：你的直觉"离散 SDF 就是一组集合，所以能做交并差"，放在开头原样用；水杯加流体的 min 并集例子。要修：smooth min 公式已经坏成"21(a+b−(a−b)2+k2)"，要重写；Resample 那段挪去 VDB 一览。SDF Gradient 改归梯度与法线讲解页的体积部分。合并后建议做成 HTML 讲解页。
11. 体积滤波核。主页 [VDB 一览](https://app.notion.com/p/2553d285472680098d5ccf1f08f7232f)，并入 [Volume Convolve](https://app.notion.com/p/2553d285472680e79a28e48c2b08f857)。这两篇的卷积公式和核函数表一起进扩散讲解页的体积部分，VDB 一览本身仍留作节点索引。Volume Convolve 的参数名像 AI 编的，要对一下文档。VDB 一览里两个只有标题的空小节删掉，“VDB to Spheres 后写的德劳内三角剖分”来路不明，标待查。
12. Volume 的索引、坐标与 VEX。主页 [体素的位置坐标@P与向量计算](https://app.notion.com/p/1e43d28547268071af70fe8b001a6367)，并入 [Volume Fuction](https://app.notion.com/p/2553d28547268069bd63e09e44e536da)。速查代码有几处签名可能不对（vector3、volumeres 用 int\[\] 接、volumeindex 的用法），并之前逐行对文档。
13. 空间哈希。主页 [哈希表（散列表 / 空间哈希 / 无锁）](https://app.notion.com/p/2e63d28547268030a909f3f185a900f8)，并入 [Hash Grid](https://app.notion.com/p/2553d285472680c59d67cf6f081521e8)。要保留：UT\_HashGrid 的 fullinit 取舍（插入写 27 格还是查询扫 27 格）、findCloseElements 只给候选要自己二次判距离、"名字里的 Hash 不代表复杂，只是三个整数打包成键"。通用哈希表部分可以压缩，MD5/SHA 那个例子和空间哈希无关，可删。
14. 空间查询索引。主页 [加速结构](https://app.notion.com/p/4013d285472681c69c73fd9a215b724d)，并入 [Ray/Intersect](https://app.notion.com/p/1e43d285472680508fbbc2c33e71f880)。要保留：BVH 在第一次射线查询时才建、之后缓存到拓扑变化为止。加速结构是"VEX 函数对应哪种底层结构"的速查表，适合当这一块的入口，pcfind&pcopen 和哈希表都从这里链出去。
15. 图论。主页 [数据结构及其算法](https://app.notion.com/p/1df3d285472681f8a289dfe66f77dae3)，并入 [图结构](https://app.notion.com/p/2e63d285472680109bcbebec8ec4ce10)（两张残表）、[正则图](https://app.notion.com/p/1df3d28547268038a7d8faa89b615368)（一个定义，可补一句"规则四边形网格和体素邻接的度固定，所以能查表"）、[数组](https://app.notion.com/p/2e63d2854726801a8358eea203bf2c04)、[Dijkstra](https://app.notion.com/p/30c3d28547268001bafaca5fae966de7)。要保留：Dijkstra 页里你的写法批评，把知乎血管文章倒推式的结构重排成"节点 → 边 → 图 → 最短路径"。数组页和主页有矛盾，见"待你拍板"。
16. 几何体数据结构。主页 [数据结构与运算](https://app.notion.com/p/4013d28547268176be8cd76047118d32)，并入 [Blast/Delete](https://app.notion.com/p/2243d28547268070ae89e4feea1a1fc3)。Blast 那两句（整块复制要保留的数组再替换，对比 removepoint 逐个标记删除）作为"网格怎么删元素"一小节。主页是四种结构（点云、网格、体积、变换单元）的定义页，合并后建议做成 HTML 讲解页，标题按你在页里说的改成"几何体数据结构"。结尾那行孤立的"划重点"删掉。
17. 梯度、旋度、散度。主页 [外微分代数](https://app.notion.com/p/4013d28547268100b106ed63585c4129)，并入 [Curl Noise](https://app.notion.com/p/1fc3d285472680baa964d49114206261)，Curl Noise 正好是旋度的一个例子。要保留：“MAC 交错网格本质上就是规则体素上的外微分离散化”这个洞见。要改：页面里"动能和涡度 100% 守恒"是 AI 夸张，删掉；开头说明你当时的问题已经丢了。这组留在几何库，是梯度与法线那一行的体积格。
18. 另有一篇外库合并：[Trail](https://app.notion.com/p/1e13d2854726814eac37d16cb3ee1677) 只列了前向、中心、后向三种差分的名字，并进你数值分析笔记里讲有限差分的那页即可（这页不算进 17 组）。

## 单独重写（5）

- [Snippet（打散）](https://app.notion.com/p/1e13d2854726815ab356f88c77347184)：你自己标了打散。Suction Force 移到 FLIP 笔记（代码挤成一行，要重新排版）；Fuse 端点吸附那段放进 neighbor；Camera NDC 裁剪、字符串 split、零中心噪声和几行零散 VEX 留成一页 VEX 片段。
- [remesh](https://app.notion.com/p/4013d285472681ae8c31f8f139b47e77)：内容精炼（拆边、折叠、翻边、重定位四步循环），但整页被塞进了一个代码块，只需要把正文拿出来。
- [UV Project](https://app.notion.com/p/1e43d28547268097b6cde04a2ffab075)：Plastic Wrap 一条只有标题，补完或删掉这一条；公式改成纯文本。
- [pcfind&pcopen点云查询](https://app.notion.com/p/2553d285472680b480e9c29b65daf165)：高价值页，有 HDK 源码考证。并入段里球与 AABB 最短距离的公式被转义成乱码，要重写；其余原样保留。
- [自相似性&河曲侵蚀算法](https://app.notion.com/p/2863d285472680ab8301e3aa61e40773)：两篇拼在一起，拆开。树为什么好看那部分（分枝角 25°～45° 近似正态、长度缩放约 0.6～0.7、受约束的随机）对 Treefold 有用，移到植物生长笔记；河曲侵蚀和岩石建模放一起。保留你的开头判断"自相似是能量耗散曲线涌现出来的"。去掉 LaTeX。

## 单独做成 HTML 讲解页（4）

- [Attribute Cast](https://app.notion.com/p/41d3d285472681ce85bbeec359935569)：已经是成形的讲解，还嵌了一个交互 HTML（fp16 与 fp32 对比），直接做成讲解页最省事。正文几次说"原图"，但页面里没有图，可能指的就是那个 HTML。分类标的是硬件，迁移时放硬件目录也可以。
- [黎曼积分](https://app.notion.com/p/4013d285472681728ea4ff5cbfd1d96f)：其实讲的是"几何节点背后都在做能量最小化"，开头那张两分支图（Volume 走差分，Geometry 走泛函最小化）是很好的框架。标题改成描述性的，例如"几何节点背后的能量最小化"，去掉 LaTeX。
- [VDB From Particles & Gas Particle to SDF（距离场）](https://app.notion.com/p/2553d285472680d5a43af4acd67f04af) 和 [Volume Rasterization & Particle to Field（权重插值）（溅射）](https://app.notion.com/p/2553d28547268030a9b5fa6fff62ae78)：这两篇已经是你整理过的一对，"粒子转体积两条主线：一条存距离，一条存值或总量"。适合做成一页讲解，两篇的参数直觉（"把粒子画成多大的球""给球再套几层"）、H21 文档核对结论、累加与归一化平均的区别都要原样保留。

## 原样保留（14）

- [cellular automaton](https://app.notion.com/p/2503d285472680fabe3adc4db0653ff0)：短，但"局部规则到全局秩序"是你自己的统一视角，还附了 hip 文件。
- [Deform](https://app.notion.com/p/1f03d285472680fea7cfc36072604b8c)：FFD 与 Point Deform 的对照表信息密度高，把空页 pointdeform 那个问题写进来。
- [Detangle](https://app.notion.com/p/2133d285472680e2b112cbebc9661c58)：有你的判断"没有时间状态、相当于 foreach 迭代的约束求解器"。分类本来就是 Vellum，迁到约束动力学目录。
- [Group](https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584)：你自己的实用笔记，“group 本质就是属性”和两行判断端点的 VEX。
- [Instance&Copy to Points](https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06)：你的"独立复制是显式表达，instance 是基乘系数矩阵的隐式表达"是独有观点。只需清掉粘贴留下的转义星号。
- [neighbor（半边）](https://app.notion.com/p/4013d28547268148b86ac99effccb944)：拓扑邻接对比空间查询的主页，末尾你写的"volume vop 也能缝合高度场，体素之间也有拓扑关系"要留着。
- [PolyFrame](https://app.notion.com/p/1e13d2854726819ca8bdd252ce46d3ef)：短而准，closed 内在属性和中心差分切线。
- [VEX 与 VOP：按语义查找](https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4)：本月刚整理过的索引页，当 VEX 类页面的入口。
- [语境分析](https://app.notion.com/p/3073d28547268038b7d3efbdea237947)：线性代数、图论、离散微分几何三种语境的划分是这个库的总纲，库名也来自这里。
- [SPGrid与openVDB](https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2)：完整的对比，结论是 Houdini 不用 SPGrid。末尾那一行"术语约定"挪到你的术语索引。
- [Ramp](https://app.notion.com/p/1e13d285472681ea87fec9eac88d2f3a)：各插值类型对应哪种基函数的小卡片，准确。
- [交错之地](https://app.notion.com/p/40c3d2854726801a9e6bf43b55f06c47)：用 SOP 概念拆 Vellum 和 Bullet 的完整对照，对 Bullet 4 有直接参考价值。迁到约束动力学或 Bullet 4 目录。
- [岩石建模](https://app.notion.com/p/24f3d285472680a8a41ceeb0087cc03e)：大形、中频、细节三个尺度的观察方法，完整，但属于建模/look-dev，不属于几何原理。
- [引言](https://app.notion.com/p/4013d285472681ceb8eedbedb9fcfffd)：博客纲领，几乎全是你的立场（拿回推导权、四个真正有用的解算器、对 COP Pyro 压力解的判断），一句都不能动。唯一要处理的是下面第 1 个问题。

## 待你拍板

这 4 篇我只能猜你是否已经不需要：

- [Metadata & Attributes](https://app.notion.com/p/32d3d2854726805381a4c5ede78fd67a)：元数据就是描述数据的属性、底层多为键值对。通用编程概念，和几何关系弱。我倾向丢掉。
- [互斥锁](https://app.notion.com/p/2a73d28547268098b9cfeb48086e8645)：并发与并行、临界区的基础定义。我倾向丢掉，或者一句话并进哈希表的无锁那一节。
- [rebelway房屋建模笔记](https://app.notion.com/p/2de3d285472680acb1a0ca4150419708)：主要内容在 4 张课程截图里，我没看图。文字只有"channel 本质是引用""先大型后细节"。课程做完了就可以丢；它的"channel"指参数引用，别和 CHOP 两篇混。
- [Viewport&Interface](https://app.notion.com/p/1fd3d285472680938d8bf53d409f289a)：快捷键、z-fighting、Hscript 表达式函数、Cache Manager 的速记。这些你可能早已熟练；如果还要，迁到界面速查类的工程记录。

另外 3 个问题需要你定：

1. 几何体数据结构的分法。引言写的是 polygon、volume、point 三类（文中说"两类"），数据结构与运算最后定成四种：点云、网格、体积、变换单元。我建议以四种为准，引言改成引用它；引言是你的文章，改不改由你。
2. 数组算不算图。数组页说"没有天然的边，所以不是图"，数据结构及其算法的表里把数组建模成路径图或网格图。两者其实不冲突（存储上不是图，访问模式可以看成图），合并时可以这样写，但措辞要你定。
3. 正则图要不要留。它只有一个定义，我放进了第 15 组；你觉得没用也可以直接丢。

## 读取情况

72 篇全部读到，没有截断。没看图片的有：rebelway 4 张截图、数据结构与运算 3 张、neighbor 4 张、vdb combine、VDB 一览、pcfind&pcopen、自相似性、Viewport&Interface 各 1 张，以及 Attribute Cast 里嵌的交互 HTML。几篇页面里 mention 到库外的页面（Gas Linear Combination、Rebuild & Advect、P2G/G2P、向量的积、矩阵），没有展开读。
