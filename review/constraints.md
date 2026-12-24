2026-12-19 读完全部 57 篇（库里没有子页面），页面上你自己留的 8 条评论也读了。这份清单只是建议，Notion 里一个字都没动。每篇只出现一次。合并时主页留下，其余页面的要点并进主页，"要保留"后面写的是并过去时不能丢的东西，多半是你自己的原话、直觉和评论。

总数：丢掉 0 篇；合并 14 组（14 篇主页吸收 25 篇）；单独做成 HTML 讲解页 2 篇（另有 4 组合并后也建议做成 HTML）；单独重写 3 篇；原样保留 5 篇；迁到库外 6 篇；待你拍板 2 篇，另加 3 个要你定的问题。

## 这个库的骨架

Geometry Context 那次你说过，整理是为了看清结构，不是去重。这个库你自己已经写出了骨架，散在三篇里："位置约束与速度约束"说两个求解器都是约束图加迭代，区别只在约束写在哪一层；“Wire vs Vellum Hair”说一个解力、一个解约束；"即时回写 vs 冻结旧态"说所有迭代变体的差别只在修正什么时候写回。库的"约束层级"属性（位置 / 速度 / 无约束）其实就是这条线。

所以我建议迁移后按"求解在哪一层"分三列，按"一步里的环节"分行，每篇笔记落在一个格子里：

| 环节 | 解力（POP、Wire） | 位置层（Vellum / XPBD） | 速度层（Bullet） |
| --- | --- | --- | --- |
| 状态与积分 | POP Solver 流程 | 预测位置，速度由位移反推 | 线量与角量 |
| 约束方程 | 无约束，弹簧力 | C(x) = 0，柔度 α | Jv + b = 0，CFM / ERP |
| 迭代写回 | 无迭代 | 即时回写，图着色并行 | 即时回写，岛和图着色 |
| 碰撞 | Stop / Stick / Slide | 每步动态生成的位置约束 | 宽相、窄相、接触约束 |
| 断裂与阈值 | 无 | 形变或应力，瞬时值 | 冲量，累积、衰减、传播 |
| 约束图怎么建、存在哪 | 无 | Glue 搜索、cluster | 拓扑边界、cluster、DOP 数据树 |

两个判断，迁移时写在入口页：一是约束矩阵在两层里是同一个结构 J M⁻¹ Jᵀ，Bullet 的 CFM 和 XPBD 的柔度 α̃ 加在同一个位置（对角线上），只是一个解速度、一个解位置。二是"断裂"在两层里也是同一个模板（测什么量、越界后做什么、什么时候判），这正是 Threshold 页的写法。这张表对 Bullet 4 也直接有用：速度层那一列就是你要重写的东西。

## 先看这几条

1. 合并收益最大的是两组。Bullet 约束种类散在 5 篇里（约束总览、bullet constraint properties、Degrees of Freedom、Slider 与 Motor、Houdini RBD 研究笔记），约束总览已经修正过其余几篇的错，并进去就行。约束的矩阵形式散在 3 篇里（将约束条件写成矩阵形式、物理引擎底层约束解析、CFM 与 ERP），合起来正好讲清"速度层和位置层是同一个结构"。
2. 有 6 篇的公式已经坏了，不能直接搬：Vellum属性、Vellum碰撞约束、预测（Predict Positions）、POP 节点目录（大面积）、POP Drag 的线性阻力那行、POP Solver 流程的 integrate\_torques 那行。另外 8 篇还在用 LaTeX，迁移时统一改成纯文本。
3. 页面之间有 5 处矛盾要在合并时定下来：Glue 走不走约束方程（Bullet Solver 流程图说是硬约束，Bullet Glue 和约束总览说不走，后者对）；6DOF 万向节死锁影响哪些约束（以约束总览的修正版为准）；Slider 锁不锁绕轴旋转、带不带 Motor（要查文档）；Cone Twist 会不会断（约束总览写"不会"，你评论"其实可以断裂的"，见"待你拍板"）；POP Drag 能不能直接用在 Bullet 上（两页说法相反）。
4. 6 篇不属于约束动力学，建议迁移时直接放到别处：bullet GPU化、PhysX 5 GPU、刚体破碎管线选型（放 Bullet 4 调研）；Voronoi 2.0（Dynalink / Topolink 开发笔记）；计算碰撞速度（Flip & Pyro）；地震破坏（工程档案，先把约束那一节拆出来）。
5. 没有一篇可以直接丢。最薄的几篇（Degrees of Freedom、Vellum碰撞约束、DOP Import Records）也各有一两句要并走，所以都放在合并里。

## 合并（14 组）

1. Bullet 约束种类与参数。主页 [约束总览](https://app.notion.com/p/3ed3d285472681dcb4a2ecbf6827aabb)，并入 [bullet constraint properties](https://app.notion.com/p/4013d28547268134b4b1dc3c0b61bede)、[Degrees of Freedom](https://app.notion.com/p/4013d285472681af9867e63a5467f546)、[Slider 约束与 Motor 约束的结构关系](https://app.notion.com/p/4013d28547268122966ec77b67b5b111)、[Houdini RBD 研究笔记（要点）](https://app.notion.com/p/2063d285472680b3b986d96364c72938)。要保留：约束总览的全部内容和勘误表，“name 选种类，type 选自由度”，车轮例子（约束管能不能转、绕哪根轴转，马达管转多快）；Slider 与 Motor 的结构直觉"基础约束锁住的方向 λ 不设上限，马达那一行的 λ 每次迭代截断到 Max Impulse"，放进 Motor 一节；Degrees of Freedom 只留"每个自由度三种状态：锁死、自由、限位"一句；bullet constraint properties 只留"Soft 底层对应 btGeneric6DofSpring2，Stiffness 默认 10、阻尼比默认 1"，核实后再放；RBD 研究笔记里 Packed 的 intrinsic:transform 可写、packedfulltransform 只读，以及 hou.PackedPrim 三个方法，放成一小节，标明原文是 2016 年的，"只有 Glue 能被打断"“id 设 −1 强制重算碰撞体”两条可能已过时。物理引擎底层约束解析的前半（Cone Twist 用摆动加扭转分解、基于四元数、适合布娃娃）也并到这里，见第 2 组。要改：Slider"锁 3 个旋转"和"Slider 带 Motor"两处要查文档；“5×5 降秩矩阵”"对缓存命中率作用巨大"删掉。
2. 约束的矩阵形式。主页 [将约束条件写成矩阵形式](https://app.notion.com/p/29b3d285472680929310c6b6799cd107)，并入 [物理引擎底层约束解析](https://app.notion.com/p/4013d285472681588f03d683936041c0)（后半；前半去第 1 组）、[CFM 与 ERP](https://app.notion.com/p/4013d285472681f1919df1a8c055e9cd)。要保留：你在物理引擎底层约束解析里问的那个问题和它的答案"J 是方向，λ 是大小，Jᵀλ 是最后施加的冲量"；你在 Bullet Solver 流程图上的评论"J 是对自由度的偏导数矩阵，描述约束变化率和物体位置、速度变化的关系"；结论"Bullet 和 XPBD 都是 J M⁻¹ Jᵀ 这个结构，一个在速度层，一个在位置层"；CFM 的综合方程 (J M⁻¹ Jᵀ + CFM·I) λ = −ERP·C(x)/Δt − J v，和 XPBD 的 (J M⁻¹ Jᵀ + α̃) Δλ = −C(x) − α̃λ 并排放，说明 CFM 和 α̃ 加在同一个位置。要改：全部 LaTeX 改纯文本；“CFM 与 ERP 是两个系数矩阵”和正文矛盾（CFM 是标量乘单位阵，ERP 是标量），删掉；"严格正定"改成"CFM 大于 0 时可逆"；鞍点系统里 M 乘 Δv 和力 f 量纲不一致，要乘 Δt；末尾孤立的"Adjoint Method"那一行删掉。名词按你的习惯换掉：雅可比矩阵改成"约束方向矩阵 J"，拉格朗日乘子改成"约束强度 λ"（你自己的问题里就是这么叫的），Gauss-Seidel 改成即时回写，Tikhonov 正则化改成"对角线上加一点柔度"。合并后建议做成 HTML 讲解页。
3. Bullet 一步的流程。主页 [Bullet 碰撞流程：宽相 → 窄相 → 求解](https://app.notion.com/p/41d3d28547268125903cf5a8bc7e95fa)，并入 [Bullet Solver 流程图](https://app.notion.com/p/2783d2854726807cbadbd05a787ef290)。主页是这个库质量最高的一篇，"我原来以为 → 实际上"那张表和鱼群工程的对照原样保留（鱼群那节在鱼群工程笔记里放个链接）。从流程图并过来：SideFX 的封装对应关系（RBD Packed Object 对应 btRigidBody，约束对应 btConstraint）；Bullet 用凸体做几何碰撞、老 RBD Solver 用 SDF 体积碰撞这个对比；你在"角速度 w"上的评论"角速度就是旋转自由度在时间上的直接体现"放到线量与角量。要改：流程图把 glue 列为硬约束、在速度层求解，是错的，不要搬；Baumgarte 改成"把位置误差折回速度（就是 ERP）"。主页已经嵌了你自制的宽相动画，合并后建议做成 HTML 讲解页。
4. 带朝向的杆。主页 [Wire vs Vellum Hair：解力 vs 解约束](https://app.notion.com/p/41d3d28547268130819bf08fdc1066b5)，并入 [Wire Solver 原理：带朝向杆](https://app.notion.com/p/41d3d285472681109ec3c5ea153a1c2d)。两篇都是你整理过的好页，合起来是一篇完整的"杆"。要保留：couple 的直觉"线段方向和点朝向不一致时互相拉回，力矩才能变成位置移动"；Angular spring constant 为 0 时必须给 Angular damping，否则朝向没有约束、wire 会发疯；Vellum String 不处理扭转；选型建议（默认 Vellum，Wire 适合要速度的弯曲弹性、可断的梁、大片草）；Wire 内部算法是推断的这句声明。“Blender 的 XPBD Solver 就是这样实现的”那条外链没核实，标待查。合并后建议做成 HTML 讲解页。
5. 位置层与速度层（库的总纲）。主页 [位置约束与速度约束 Vellum 与 Bullet](https://app.notion.com/p/4023d285472681049a0ac73c1802fbe7)，并入 [预测（Predict Positions）求解的核心](https://app.notion.com/p/2123d285472680b1a83fc43be9b1fc6f)、[Vellum碰撞约束](https://app.notion.com/p/1fc3d285472680989b33ec268d50b40d)。主页就是上面骨架的文字版，对比表原样保留。Predict 并进来当"XPBD 一步"那一节，要补上漏掉的外力项（先 v += Δt·f/m，再 x\* = x + Δt·v），坏掉的公式重写。Vellum碰撞约束只留一句"碰撞是每步动态生成的位置约束，和其他约束在同一轮里投影"，其余是 AI 泛论，Δx = −(λ/w)∇C 这个式子是错的，不要搬。要改：主页末尾"怎么用这个库"是数据库说明，挪到仓库的 README；“compliance 和子步、迭代次数解耦”说得太绝对，Wire vs Vellum Hair 和雪地页都说迭代不够材料会变软，改成"设计目标是解耦，迭代不够时仍会变软"；Gauss-Seidel 改成即时回写；去掉 LaTeX。合并后建议做成 HTML 讲解页，当这个库的入口。
6. POP 碰撞后的行为。主页 [Collision Behavior](https://app.notion.com/p/1ff3d285472680c4957bd5a5770b77df)，并入 [Sticking](https://app.notion.com/p/1f03d285472680d29a44cc86e5a0e6ef)、[Stick-on-Collision / Sliding（Vellum）](https://app.notion.com/p/1f03d285472680e083c8c4fc846b8459)。要保留：你的原话"Stop 因为碰撞检测精度，停的位置不一定在面上"；Sticking 的 VEX 和"点用 ptransform、向量用 vtransform，漏了 vtransform 在有缩放、旋转、嵌套时速度会错"；Sliding 的三态状态机、脱离判定、沿法线反向射线再投影。要改：Stick-on-Collision 标题和属性写的是 Vellum，实际代码跑在 POP Wrangle 里，改标 POP；代码缺 iprim 声明、没写哪里置 sliding = 1，注释前后矛盾，并的时候补齐。
7. POP 一步的流程。主页 [POP Solver 流程](https://app.notion.com/p/2b43d285472680dba449cbcf12b40be0)，并入 [Reap Particle](https://app.notion.com/p/1f03d285472680739bf5cb7311374166)、[POP Spin（角速度）](https://app.notion.com/p/1ff3d285472680359615f7d11dab7755)。主页六段流程是 POP 这一列的骨架，Drag、Spin、Sticking、Reap 都挂到对应阶段下。要保留：Reap 里"POP Solver 已经自动累加 age，再手动加一次会加两遍"；Spin 的 VEX 片段。要改：Reap 的代码块和解释表对不上（一个用 @life.x/@life.y，一个用 @age > @life），只留后一种；Spin 的逐节点解释前后不自洽（前面在改朝向，后面在算 w），只留 VEX，解释标待查；integrate\_torques 那行坏掉的公式重写；“do\_sticking 对子弹/布料维持粘附”里的"子弹"应该是 Bullet。
8. 群体行为。主页 [POP Steer](https://app.notion.com/p/2c53d2854726800e9861cbc8bf95a4af)，并入 [POP Flock](https://app.notion.com/p/1e43d2854726806d858dfdfc3467c640)、[pop attract](https://app.notion.com/p/2c53d285472680ae9c07cc15ac96c94b)。要保留：POP Steer 的框架"写运动意图而不是写力，多条规则按权重仲裁"；你在 POP Flock 里的提纲"群集 = 吸引加排斥，排斥用 pcopen 找邻居"。要改：POP Steer 里的节点名有几个可能是编的（例如"POP Steer Crowd"大概不存在），参数名也要对着 SideFX 节点列表核对；pop attract 的 Cluster 模式"内部三步"没有出处，只留"多个局部吸引中心而不是一个全局目标"这个效果描述。这组离鱼群工程很近，放哪里见"待你拍板"。
9. 约束线怎么生成。主页 [约束线生成 拓扑边界](https://app.notion.com/p/4013d2854726815b81acebebbb9dd611)，并入 [约束线生成 点云搜索](https://app.notion.com/p/2f43d2854726804fb5ded6e343a9ef7d)（只有一张截图）。合并后是一篇"按距离连 vs 按拓扑连"的对比：pcfind 的痛点（长条碎片质心远但边缘贴着，半径小连不上；近但不挨着的又被连上）和共享切割面的解法。要保留：findattribval / findattribvalcount 的完整 VEX，"只在 piece\_pt > @ptnum 时连线保证 A、B 之间只有一根"。要改：删掉"100% 物理精确""速度极快"，"物理上绝对挨着"改成"拓扑上相邻"；代码块前孤立的"C"删掉。
10. Cluster 与簇间约束。主页 [Cluster（约束线分组）](https://app.notion.com/p/1e43d285472680d698f5e48686cf6070)，并入 [删除cluster之间的约束线](https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb)。要保留：主页的"只分两类：块内部高强度、块边界低强度，要梯度再叠 Strength Noise"；你在删除页的判断"新节点没发明新东西，选中和删除这些 operation 完全一样，都是按点上的分类属性判断约束线"；两种老做法的 VEX；你的两条评论。评论"primpoint → vertex？？"可以直接答在页里：primpoint 的第三个参数是图元内的顶点序号，返回的是点号。评论"和 voronoifracture 又有什么关系"还没有答案，见"待你拍板"。要改：connectadjustpiece 应为 Connect Adjacent Pieces；"已被新节点取代"没写是哪个节点，待查。
11. DOP 数据树。主页 [DOP 的 record 与 Impacts 数据](https://app.notion.com/p/41d3d28547268140ac15dde8a9c62dfd)，并入 [DOP Import Records & Impulse](https://app.notion.com/p/1e43d285472680c3b01fccb41b45dd64)、[DOP Details View](https://app.notion.com/p/4013d285472681eeb7c2e5448b0eefed)、[对rbd packed object使用pop wrangle/pop wind等](https://app.notion.com/p/2db3d2854726802aaceceb2d6ed7aae9)。主页已经纠正了 DOP Import Records 的说法，你在那页的评论"temp 临时数据？"也由它回答了（record 是通用存储格式，不是临时数据，也不只是事件）。要保留：主页全部内容，包括"主要用于读 Bullet 的 Impacts，不要写成只用于 Bullet"和 dopfield 与 DOP Import Records 寻址方式相同；Details View 的"Object 是树节点、Data 挂在下面、Solver 遍历 Object 改自己的 Data"；packed 那页你的判断"Bullet 解算的对象本身就是带点的对象，所以 POP 节点都能用，用 Multiple Solver 串起来"。要改：impactpos 还是 position 要对一下 Details View 的列名；Details View 里的代码块误标为 javascript。
12. 约束挂到对象上。主页 [constraint network两种模式](https://app.notion.com/p/4013d2854726812fa2dcf648f13fc7f3)，并入 [关于constraints attach](https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3)。两篇讲同一件事：约束从独立的 Relationship 改成作为 ConstraintGeometry 挂到对象的数据树上。要保留：attach 页你的两条直觉"一份 sim data 可被多个 sim object 引用，为了复用数据"和"这等于建了一张存约束属性的邻接结构"。我的一点意见：约束线是一条条两点 polyline，更像邻接表（边表），不是邻接矩阵，合并时可以这样写，你不同意就保留原话。要改："效率通常更高"没有依据，删掉；未闭合的加粗符号清掉。这组和第 11 组挨着放。
13. 雪地簇块。主页 [雪地簇块约束与升起效果项目](https://app.notion.com/p/8063d2854726839d9a398168bea4b103)，并入 [雪地升起（cluster）](https://app.notion.com/p/1fd3d285472680f6aafff6166a6c60c8)、[雪地模拟（cluster）](https://app.notion.com/p/20a3d2854726807a98add80173a83583)。两篇小页的内容已经被主页转写，截图当原始素材放进主页。要保留：你的两层 Glue 设计原话（第一层把簇钉成硬砖，第二层用弱胶把砖拼成整体；只用一层各会出什么问题）；1000:1 的强弱比；约束图验证方法和 VEX；v002 的实测和调参结论（v001 边缘一粒粒剥落，v002 沿簇边界成块断开）。要改：第 3 到第 11 节的计划在 v002 跑通后可以压成结论和验证方法；渲染、TOPs 那部分和工程目录属于工程档案。
14. 破碎预处理。主页 [Voronoi fracture & Boolean fracture（可以重写了）](https://app.notion.com/p/3543d28547268060bf03c5dc623d1f2c)，并入 [interior内部](https://app.notion.com/p/3543d285472680f5bdc7cf2618edf845)（只有一张图）。标题里你已经写了可以重写。要保留：connectivity 分组、pack 计算质心、Assemble 合并这两步；两个节点在内外面标记和分组上是一样的；pack 之后内存下降；你那条已解决的评论"其实没写清楚这是打包成点属性（位移变换）和凹面体"，重写时把这句写清楚。“Voronoi 和 Delaunay 互为对偶”这条是几何内容，挪到 Memories 里的几何笔记。

## 单独做成 HTML 讲解页（2）

- [即时回写 vs 冻结旧态：约束迭代的两种写回时机](https://app.notion.com/p/41b3d28547268146974ffd21143408df)：你自己的核心概念页，一句都不用改。很适合做一个小动画：一条约束链，即时回写一轮就把修正传到底，冻结旧态每轮只传一格；再加上"归并要除以关联约束数，否则过冲"。末尾"检索用旧称"那行是你有意留的，保留。
- [线量与角量：P / orient、v / w](https://app.notion.com/p/40d3d285472681278651d3d2c1e36858)：平移和旋转一一对应的那张表是这篇的核心，你的直觉"旋转量是轴乘角合成的一个向量，不是轴加角"要放在显眼处。把你在流程图上的评论"角速度就是旋转自由度在时间上的直接体现"加进来。反推 w 的公式你已经自己标了未核实，保持标注。

## 单独重写（3）

- [Vellum属性](https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3)：AI 生成的属性清单，公式坏了（E = ½k(ℓ−ℓ0)² 被转义成乱码），好几个属性名像编的（@pintype、@pinattrs、@gluetoanimation、单独的 @stretchstiffness / @twiststiffness、"@dampingratio 早期写作 @damping"），@breaktype 的取值和 Vellum 约束断裂对不上（以断裂页为准：stretchstress、bendstress、stretchdistance、stretchratio、bendangle）。值得留一张属性索引，但要对着官方文档逐项重写。
- [POP Drag阻尼项](https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f)：值得留的是 POP Drag 内部的三种速度缩放（二次 1/(1 + airresist·tinc·|v|)、线性 exp(−airresist·tinc)、混合），以及你在 Bullet 上踩的坑"POP Wrangle 里写 force += −airresist·v 在 Bullet 里没用，POP Drag 却能用"。页里对这个坑的解释（Bullet 会再乘除一次质量）没有依据，同页还给了第二个互相矛盾的公式，POP 节点目录又说 POP Drag 直接套到 Bullet 会失效。建议重写成：公式一份、你的问题原样、解释标待验证。开头带阻尼的波动方程那段属于数值分析，可删或挪走。
- [POP 节点目录](https://app.notion.com/p/2a83d285472680289fe3c7de0fc90840)：五个数学分类（速度积分、约束与接触投影、源与生命周期、场采样与检测、群体统计）是好的入口，但公式基本全坏了，要按纯文本重写。"与 XPBD 等价""拉普拉斯平滑的变体"这类类比没有核实，删掉或标待查；POP Drag 那一行和 Drag 页矛盾，等上面那篇定了再写。库仑摩擦改成"摩擦锥"。

## 原样保留（5）

- [Bullet Glue](https://app.notion.com/p/4013d285472681e9acceefde8742bdd8)：Glue 的权威页，累积、半衰期、传播、strength = −1 永不断都写清楚了。"只有碰撞冲击能打断，重力和拉扯不会"值得对一下文档。
- [Vellum 约束断裂](https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70)：你自己标了"待核实"的几处保持原样，只把 LaTeX 改成纯文本。
- [Threshold](https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33)：断裂这一行的入口，你的归纳"前三种量在位置层，冲量在速度层，测哪层取决于约束写在哪层"是整个库骨架的一部分。LaTeX 改纯文本；"待补：塑性"可以补上；再把地震破坏里的例子（Hard 和 Cone Twist 在 SOP Solver 里按 breakAngle / breakTorque 用 removeprim 删）加进"使用它的笔记"，正好说明 Bullet 只自动断 Glue，别的约束要自己删。
- [POP Source](https://app.notion.com/p/1ff3d285472680d7a02ad21ce1be2b0f)：参数手册，有文档出处。把你那句"其实就是 scatter 在撒点"挪到开头；外链里的 chatgpt 跟踪参数去掉；“p@guid”写法可疑，核对一下。
- [刚体抖动修正](https://app.notion.com/p/2233d285472680e78d41e39f9972ce8d)：你自己的工程代码，附了 fixJittering.hiplc。只需统一前后不一致的属性名（v\_sign 与 v@sign，f@\_jitter\_count 与 i@\_jitter\_count），开头补一句原理（低速时速度方向来回翻转，就是求解器没收敛的抖动）。

## 迁到库外（6）

- [bullet GPU化](https://app.notion.com/p/40e3d285472680d69183cc192a650547)：观点页，质量好，但讲的是怎么把 Bullet 搬上 GPU，放 Bullet 4 调研。写回时机那段和即时回写页重复，改成链接；Gauss-Seidel、Jacobi 换成你的叫法。
- [PhysX 5 GPU 开源架构与 Warp 负载均衡机制](https://app.notion.com/p/9663d285472683a7831181f6944bf8ee)：引擎实现调研，放 Bullet 4 调研。页里自己标了的待核实数字（开源时间、许可、64 顶点上限、4 锚点）保持标注。
- [刚体破碎管线选型：PhysX GPU vs. Bullet CPU](https://app.notion.com/p/2223d285472682abbf15015912ace2bb)：同上，放 Bullet 4 调研。表里所有规模数字都是未验证的假设，最后那句"在目标硬件上做端到端基准"是真正的结论。
- [Voronoi 2.0](https://app.notion.com/p/4013d285472681969da8fa4b3ec92aef)：你自研 Voronoi 切割的开发记录（单独的内存容器算完再写进 GA\_Detail，切割边上的点和被切几何的顶点合并），属于 Dynalink / Topolink 的几何开发笔记。嵌的交互 HTML 一起带走。
- [计算碰撞速度](https://app.notion.com/p/2e13d285472680e29fa0d3cf89f78a00)：用 Trail 算点速度，再 VDB from Polygons 溅射到 Volume，是给 Pyro / FLIP 准备碰撞速度场，放 Flip & Pyro。
- [地震破坏](https://app.notion.com/p/4013d285472681e4a358da4876f80c11)：AI 解析一个别人 hip 工程（Village House Destruction）的报告，整篇放工程档案。迁走之前把第 5 节拆出来：Glue、Hard、Cone Twist 三类约束各有自己的强度和 breakAngle / breakTorque，在 SOP Solver 里删 prim 断开，这条进 Threshold（见上）。

## 待你拍板

这 2 篇主要内容在附件或图片里，我没法判断：

- [自定义约束](https://app.notion.com/p/2063d285472680fd94f5eabb3b5a0c46)：只有一个 H\_S\_001\_vellum\_custom\_constraint.hipnc，没有文字。我建议文件放进你的 houdini-projects 仓库，页面不迁。
- [crowd solver](https://app.notion.com/p/3593d285472680958620c463219e7c91)：只有一张 crowd.png。如果是 crowd 的节点网络，和群体那组一起走；没用就不迁。

另外 3 个问题需要你定：

1. 群体那组（第 8 组）留在这个库的 POP 那一列，还是跟鱼群工程放一起？我倾向放鱼群那边，因为它们讲的是方向和意图，不是约束或积分。
2. Cone Twist 会不会断。约束总览写"不会"，你评论"其实可以断裂的"。我的看法是两者都对：Bullet 只会自动打断 Glue，Cone Twist 不会自己断，但可以像地震破坏那样在 SOP Solver 里按角度或力矩删掉。合并时我想这样写，你同意吗？
3. 约束总览里"两点 polygon 就是约束本身，删了约束就没了"，你评论"存疑"。我认为这句是对的（约束网络里每个两点图元就是一条约束，断开就是把它删掉或放进 broken 组），可以在 Houdini 里删一个 prim 看下一帧那两块是否分开来确认。另外删除 cluster 页你问"和 voronoifracture 又有什么关系"，我在库里没找到答案，需要你记得当时是想问什么。

## 读取情况

57 篇全部读到，没有截断。8 条评论都是你自己留的，全部读了，已经写进上面对应的条目。没看的有：crowd solver、interior内部、约束线生成 点云搜索各 1 张图（这三篇只有图）；雪地升起 5 张、雪地模拟 3 张、Voronoi fracture 3 张、计算碰撞速度 2 张、POP Source 2 张、POP Spin 1 张、constraint network 1 张截图；自定义约束的 hipnc 和刚体抖动修正的 hiplc；Bullet 碰撞流程和 Voronoi 2.0 里嵌的 HTML 只看了页面上的文字说明。几篇 mention 到库外的页面（旋转的导数：李群与李代数、局部迭代、FLIP 的 Stick on collision、Geometry Nodes 目录）没有展开读。

## 要核实的说法（合并时一起查）

- Slider 是否允许绕轴旋转、是否带 Motor（Slider 与 Motor、Degrees of Freedom 都说锁死 3 个旋转）。
- Soft 约束是否对应 btGeneric6DofSpring2，默认值 Stiffness 10、阻尼比 1。
- Glue 是否只被碰撞冲击打断。
- Impacts 的位置字段是 impactpos 还是 position。
- ERP"推荐 0.1 到 0.8"的出处。
- POP Steer 的节点名和参数名，pop attract 的 Cluster 模式。
- Vellum属性里那几个可疑属性名。
- Blender XPBD Solver 那条外链。
- POP Drag 能否直接作用于 Bullet，最好在 Houdini 里试一次。
