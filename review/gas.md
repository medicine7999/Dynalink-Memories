# Gas Dynamics 分拣清单

2026-12-20 读完全部 92 篇（库里没有子页面），页面上你自己留的评论也读了（读到 24 个讨论，全部是你写的）。这份清单只是建议，Notion 里一个字都没动。每篇只出现一次。合并时主页留下，其余页面的要点并进主页，"要保留"后面写的是并过去时不能丢的东西，多半是你自己的原话、直觉和评论。

总数：丢掉 5 篇；合并 19 组（19 篇主页吸收 45 篇）；单独做成 HTML 讲解页 2 篇（另有 7 组合并后也建议做成 HTML，加力的三篇合成 1 篇讲解页）；单独重写 1 篇；原样保留 3 篇；迁到库外 13 篇；待你拍板 4 篇，另加 3 个要你定的问题。

先说一个事实：你另外记得的 “Flip & Pyro” 和 “Ocean” 两个库已经不单独存在了，Gas Dynamics 就是它们合并后改的名（库的描述写着 “Flip · Pyro · Ocean”，分类里有 ocean layer，在 Notion 里搜这两个名字只搜到本库的页面）。所以"和那两个库重叠"的问题其实都在本库内部，下面的合并已经处理了。真正的库外重叠在 Memories 仓库（几何笔记）和 Numerical Analysis 库，见各条。

## 这个库的骨架

你说过学模拟喜欢从离散的求解步骤写成函数流水线，再倒推理论。这个库正好能这样排：一个子步就是下面这串函数，每篇笔记落在其中一步。

```
state = (网格上的场, [粒子])
for 每个子步 dt:                          # TimeInc、gassubstep、DOP 框架
    fields = source(fields)                # 补源：Volume Source、flame 补充、guiding 场
    fields = react(fields, dt)             # 标量自己变：Gas Burn、Dissipate、Cooling
    vel    = vel + dt * forces(fields)     # 加力：Buoyancy、density gravity、Disturb、External Force
    fields = advect(fields, vel, dt)       # 搬运：回溯取值（网格）/ 粒子自己走
    vel    = p2g(particles)                # 仅 FLIP：粒子速度撒到网格
    vel    = diffuse(vel, dt)              # 扩散与黏性：Diffuse、Viscosity、Blur
    vel    = enforce_boundary(vel)         # 边界：Enforce Boundary、collision / surface weights
    vel    = project(vel)                  # 投影：解压力，减掉有散度的部分
    particles = g2p(vel, particles)        # 仅 FLIP：增量或整值收回粒子，外推、reseed、droplet
```

三列是三种用法：Pyro 只有网格；FLIP 是粒子加网格；Ocean 是 FLIP 再加一层每帧从外面喂进来的引导场。

| 一步 | Pyro（只有网格） | FLIP（粒子 + 网格） | Ocean（FLIP + 引导场） |
| --- | --- | --- | --- |
| 时间步与框架 | TimeInc、gassubstep、DOP 框架 | 同左，另有 CFL 自适应子步 | 同 FLIP |
| 补源 | Volume Source、实测、flame 补充 | 发射源窄带优化、变密度气泡 | Guiding Volume 每帧喂 surface / sink / vel |
| 反应 | Gas Burn、Dissipate、Cooling Rate | 无 | 无 |
| 加力 | Buoyancy、density gravity、Disturb、External Force | 重力 | guidingvel 把速度粘向频谱 |
| 搬运 | Gas Advect Field（回溯取值） | 粒子自己走，surface 用 Advect 更新 | 同 FLIP |
| 粒子与网格 | 无 | P2G / G2P、PIC / FLIP / APIC、外推、reseed、droplet | 窄带、sink |
| 扩散 | Gas Diffuse、Gas Blur | Gas Viscosity | 无 |
| 边界 | Enforce Boundary、collision weights | 加上 surface weights、Stick on Collision、粒子推出 | guidingcollision |
| 投影 | 普通版、Multigrid 当求解器 | Variational、Adaptive、表面张力 | 同 FLIP |
| 存储 | Sparse tile、COP Pyro 的 leaf | 窄带、Fluid Compress | 薄层 |
| 海面本身 | 无 | 无 | 频谱 → IFFT → 位移、局部拉伸矩阵、泡沫 |

三个判断，迁移时写在入口页：

1. Pyro 和 FLIP 的所有分歧都来自"有没有粒子和自由液面"。Extrapolate、P2G / G2P、Variational 投影、surface weights、表面张力都是因为有液面才存在，Pyro 一概不需要。表里 FLIP 那列比 Pyro 多出来的格子就是这句话。
2. 加力这一格的所有节点都是 u ← u + Δt·f，完全不管散度，统一交给后面的投影清理；而投影只删掉有散度的部分，"动能只会减少"（Gas External Force 页你的结论）。所以力场组的每篇都挂在投影前一格，耗散组讲的就是投影和搬运各自吃掉了多少能量。
3. 场运算这一族其实是 SOP 的 Volume 运算换了个名字。你自己写过：“Volume Source 实际上是打包了 merge field 和 gas calculate / gas linear combination”，“Cooling Rate 实际上是一个 binding 了 temperature 场的 gas dissipate”，"它只是一个数值衰减，完全可以用 linear combination 再加一个 Gaussian blur 解决"；Gas Dissipate 页也写着它就是 Wrangle 加 Gas Blur；Blur、Diffuse、Viscosity 都是拉普拉斯。所以这些页的理论部分迁移时链接 Memories 里的"扩散与拉普拉斯""体积的索引坐标与 VEX"，本库只留它们在子步里的位置和参数。这也正是 Dynalink 文档里"几何运算在框内框外是同一个节点"的依据。

## 先看这几条

1. 合并收益最大的三组：碰撞（7 篇并成一篇，Gas Enforce Boundary 已经是校正过的锚点页）、海面求值（7 篇，"流程图"就是现成的骨架，Jacobian矩阵 页上你那 6 条评论是这组最有价值的部分）、粒子与网格之间搬速度（5 篇，PIC / FLIP / APIC 那篇已经是你的口吻）。
2. 有 12 篇公式已经坏了，不能直接搬：Volume Loss 最严重（KaTeX 复制出来变成"LL 变大"“FrFr 变小”），其余是 Vorticity涡度旋度、Physical Parameters、Fluid Compress、Displacement&Velocity（还少了一个负号）、Jacobian矩阵 评论 5（复杂度公式丢了，应为 O(N²) 到 O(N log N)）、Adaptive 的误差指示器表（绝对值竖线被当成表格分隔，第三列丢了）、Gas Reduce、Gas Dissipate、Gas SDF to Fog（渲染文字和转义源码叠在一起）、nanovdb和cop pyro、Gas Collision Detect。另外 19 篇在用 LaTeX，迁移时统一改纯文本。
3. 页面之间有 8 处矛盾要在合并时定下来，见文末"要核实的说法"。最要紧的两处：Gas Blur 页前半说它是隐式 PCG 解拉普拉斯、后半说它是卷积滤波；Gas External Force 对 Shredding 的描述是老版，和 Gas Disturb 页用 hython 拆 H22.0.368 核对的结论相反。
4. 13 篇不属于这个库，建议迁移时直接放到别处：4 篇渲染（ocean材质编译、Karma Pyro Shader、渲染器如何渲染烟雾体积、速度场缩放后匹配运动模糊），4 篇工程或课程档案（瀑布两篇、啤酒、Bioway Cloud），2 篇粒子技巧（Rain Drops、Using Acceleration），碰撞参数 1 篇放 Constraints Dynamics，SPH 时间积分 1 篇放 Numerical Analysis，GPU 求解 1 篇放 Dynalink 调研。
5. 只有 5 篇可以直接丢：两篇只剩标题或一句话（Script Solver、Depth 白水），一篇是索引页（Sparse Pyro 引言），一篇是跳转页（Rebuild & Advect），一篇是你自己标了"存疑，和节点内部完全不一样"的 AI 推测（Gas Curve Force）。

## 合并（19 组）

1. 粒子与网格之间搬速度。主页 [PIC / FLIP / APIC](https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5)，并入 [Gas Particle to Field & Gas Field to Particle（P2G / G2P）](https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe)、[MPM物质点法](https://app.notion.com/p/4013d2854726815381fce4ebe6c0d6c5)、[Mass/Density](https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de)、[Particle Radius Scale](https://app.notion.com/p/1e63d285472680b9a9f5c5675e44371d)。主页讲理论，P2G / G2P 当"节点落地"一节。要保留：主页全部，尤其"网格一个格子只能存一个速度，三种方法的区别就是怎么对待网格装不下的差异"，“Velocity Smoothing 是 G2P 里两个候选之间的系数 s，发生在 G2P 不在 P2G”，“APIC 多存的是速度梯度不是涡度，保涡是存了完整梯度的结果”，"普通粒子是一个点，APIC 粒子是一个带局部线性场的点"；P2G 的"撒出去 / 收回来"，强度量用归一化平均、广延量用累加，G2P∘P2G ≠ I "每次都会丢信息"，参数表和工程补丁（Threshold、外推封顶、APIC 半径锁为体素大小的推断）；MPM 的"MPM 是披着粒子外衣的有限元法"和"FLIP 一阶权重够、MPM 要二阶权重"；Mass/Density 的 m = ρV 和你的经验"RBD 和 FLIP 默认密度都是 1000，RBD 设 500 会浮起"；Particle Radius Scale 一句"Particle Separation × Particle Radius Scale = 求解器用的粒子半径，影响 P2G 邻域、SDF 重建和碰撞距离"放进参数表。要改：MPM 的"高斯-泰特弱可压缩本构"应为 Tait 状态方程，"完美支持各种本构"删掉；Mass/Density 表里"Pyro 的 density 是质量密度"不准，Pyro 的 density 主要是看得见的烟量；APIC 的 C\_p 存法页里已标"未验证"，保留标注；去掉 LaTeX，泰勒展开改"一阶线性近似"。合并后建议做成 HTML 讲解页。
2. 外推。主页 [Gas Extrapolate（速度外推）](https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129)，并入 [Under-Resolved Particles](https://app.notion.com/p/1e63d285472680219517e8d4b80d73e4)。要保留：主页全部，"液体的速度只在液体内部有定义，把表面上的值沿 SDF 法线原样抄到外面几格"，旧笔记校正（FLIP Solver 碰撞页签的 Surface Extrapolation 不是这个节点），FLIP 离不开外推的 3 个原因，你的 Surface Extrapolation 调参经验表（2–3 贴墙紧、0.5–1 拉丝、高黏度两种粘叠在一起）。Under-Resolved 的 5 个模式并成一小节，挂在"Use Extrapolated Velocity 复用 Max Cells to Extrapolate"后面。要改：Hamilton–Jacobi 型、Eikonal 改成"和 |∇φ| = 1 同类的一阶方程"；去 LaTeX。
3. 自由液面与窄带。主页 [FLIP 自由液面：Surface SDF、窄带与自适应（总览）](https://app.notion.com/p/6cc3d28547268344a7a7016172283660)，并入 [Fluid Compress](https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4)、[FLIP 窄带字段的有效域](https://app.notion.com/p/b4f3d28547268365afec81d5b906a9c7)、[发射源Narrow Band优化步骤](https://app.notion.com/p/21f3d2854726807ea122c16cd1edab0f)。要保留：主页的"三种带宽"对照表和那句自问"当前讨论的是几何表示、压力边界权重、求解网格分辨率，还是缓存优化？"；有效域页的一句结论"域内只有 surface SDF 是真实的，vel、pressure、surfaceweights 只在 |φ| < bandwidth 内有效，出了带是未解算，不是物理上的零"；Fluid Compress 的两个 VOP 算法（SDF 截到 ±bandwidth 让 VDB 变常值 tile；速度沿自身逆向走一步仍在窄带外就置零，也就是"上一瞬间这个速度体素是不是从液面喷出来的"）；发射源优化的意思（在 SOP 侧只在窄带里撒粒子，避免第 0 帧填满、第 1 帧再删几百万粒子的内存峰值）。要改：Fluid Compress 删 AI 腔和 LaTeX 箭头，"体积缩减 50%\~70%"没出处删掉，Pack Points 与 VDB Points 量化那段放到合并组 13（稀疏与存储）；发射源页两段同义重复删一段，补上具体用了哪几个 VDB 节点（页里没写，要查文档那张恐龙图对应的网络）。合并后建议做成 HTML 讲解页。
4. 耗散与补偿。主页 [数值耗散问题](https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158)，并入 [Volume Loss](https://app.notion.com/p/1e43d285472680cf93c5db10f66519c7)、[Vorticity涡度旋度](https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327)、[Advection-Reflection](https://app.notion.com/p/3fb3d285472680fb9459cbefba0d1743)。要保留：主页三个来源（回溯插值、离散投影、P2G / G2P 往返）和两种补偿（Advection-Reflection、Vortex Confinement）；你在主页上那 5 条评论要写进正文，尤其"规避投影耗散的典型做法是只把投影带来的修正量应用到粒子，而不是每次都把粒子速度完全替换成网格速度"；Volume Loss 只留结论"三个办法本质都是降低速度相对网格和时间步的比值"和加子步的建议；Vorticity 页你的两条评论"旋度是数学操作、涡度是物理量名称，数值上一样"和"好像 gas confinement 也是计算涡度"（对，Vortex Confinement 就是沿 ∇|ω| 方向补力）；Advection-Reflection 页的 HTML 附件"反射三档动能衰减曲线.html"原样带走。要改：Volume Loss 的 Froude 推理删掉，"增大 Δx 减小 volume loss"和常识相反、删；Vorticity 页重复的段落、"涡度定义定理"和三本书的转述都是 AI 编的，删；"涡度的物理意义是角速度"改成"涡度是局部转速的 2 倍"；“APIC 在粒子层面提取涡度”按合并组 1 改成"APIC 存的是速度梯度，涡度是它的反对称部分"。合并后建议做成 HTML 讲解页，你的 Advection-Reflection 动画直接嵌进去。
5. 扩散家族。主页 [Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）](https://app.notion.com/p/2143d285472680ea82e4dc3459d515de)，并入 [Gas Blur/Volume Blur](https://app.notion.com/p/2143d28547268097a4c3f46a758173bc)、[Unsharp Filter](https://app.notion.com/p/4013d285472681d9ae3ccd6d433ae37e)。要保留：主页"显式切子步只问邻居、隐式一步解全局方程组"的对照表，"∇² 是我和邻居平均值的差，差越大被同化得越快"，"分辨率翻倍子步要变 4 倍"，黏度单位链 ν = μ/ρ，"为什么不能用 Gas Blur 代替黏性"（真黏性只惩罚形变，纯旋转不该被削弱）；Gas Blur 页你自己的话"laplacian 是一个数学语义；gas blur、gas diffuse 以及 volume blur 属于扩散方程的近似解或精确解，属于物理语义"，后面三种语义（算子、方程、滤波）和最后一句"三者在高斯核、无边界、常系数的条件下会合到一起"，以及等价被打破的四种情况；Unsharp 一句"锐化就是反向扩散 φ − k∇²φ"。主页评论"gas blur 等价"见"待你拍板"第 2 题。要改：Gas Blur 页前半"本质都是同一个离散拉普拉斯、构建稀疏矩阵用 PCG 解"和后半"卷积滤波、参数是半径和迭代次数"矛盾，要在 Houdini 里看一下 Gas Blur 的内部网络再定；"防止整个模拟爆炸"删；Unsharp 的中文"反锐化"会误导，它本身就是锐化；Jacobi、Navier–Stokes 换成你的叫法。理论部分迁移时链接 Memories 的"扩散与拉普拉斯"，本页只留节点、参数和 Pyro / FLIP 用法。
6. 压力投影。主页 [Gas Project Non Divergent](https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b)，并入 [MAC网格](https://app.notion.com/p/4013d28547268134a4c4c5db7b5bf766)、[Gas Project Non Divergent Multigrid](https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a)、[Gas Project Non Divergent Adaptive](https://app.notion.com/p/20a3d28547268039a561e5236a369991)。主页讲方程和参数，MAC 一节讲离散，Multigrid 和 Adaptive 各一节讲求解器。要保留：主页开头"解一个泊松方程得到压力场，再用压力梯度把速度里挤压或凭空消失的成分减掉；用特征线法解决速度的移动，用五点差分法解决速度的合规"，"压力是全局的、瞬间的，对流是局部的、历史的"，"左边就是我和每个邻居的压力差之和"，迭代数主要由网格尺寸、边界、连通结构决定，你的评论"VDB 也能做七点差分是因为 VDB 的 leafnode 也是一个均匀网格"，你的待办"去散度是彻头彻尾的体运算，绝非仅发生在面上"；MAC 的"面上存的不是完整向量，而是穿过这个面的法向速度"，"两步都只是相邻两个值相减，不用插值"，棋盘压强"求解器看不见它"，G = −Dᵀ；Multigrid 的比喻"压力最难的是信息一次只传一格，多重网格到粗网格上一步跨很远；这个节点把它当求解器用，FLIP 的 AMGPCG 把它当预处理子用，同一个工具两种用法"，你的两条评论"PCG 是外层，AMG 是里面的预条件子，每次 PCG 迭代调一次 V-cycle"和"gas non divergence multigrid 是可以进入到 GPU 运行的"，“AMG 怕拓扑变化”那段群友讨论；Adaptive 的"压力只在液面附近需要细节，深处只要大致正确"和"为什么距离准则够用"。要改：MAC 页标题里你写了"太抽象了，重写并整合，用新的图"，这次就按这个做，配图画成二维交错网格；Adaptive 的坏表格重写；Multigrid 里 PCG 硬件并行那节放到合并组 13；"这是硬下限，无法优化，只能绕开"保留但删"几步到几十步就收敛"这种无出处数字；Poisson 方程改"由散度求压力的方程"，Gauss-Seidel、Jacobi、Krylov、Cholesky 换掉或加注。主页还有一条讨论没读到（页面显示 2 条，只取到 1 条）。合并后建议做成 HTML 讲解页，这是本库的中心页。
7. 逐体素运算。主页 [Gas Linear Combination & Gas Calculate & Volume Mix](https://app.notion.com/p/1e03d2854726806896ccf261d0f80add)，并入 [Gas Reduce & Volume Reduce（归约）](https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb)、[Volume Source](https://app.notion.com/p/26c3d285472680cfad6dc62aeaebb9c3)、[Speed Field](https://app.notion.com/p/22e3d285472680b7bebefe74cac67f41)。要保留：你的几句结论原样（"线性与否只看值，不看几何结构"，"数据结构开始起作用，是在运算需要用到邻居的时候"，逐点、邻域、求逆三层，“B 会按 A 的分辨率和朝向重新采样，三线性插值是一个每行 8 个权重的稀疏矩阵”，“Pre-Add 和 Post-Add 会把结果变成仿射”），Volume Mix 各模式线性表；Gas Reduce 你的评论"attribute promote volume reduce"和"SOP 算一次，DOP 放进子步循环"；Volume Source 你的原话"实际上是打包了 sop merge field 导入的 volume，打包了 gas calculate / gas linear combination 计算"和 Copy / Add / Pull / Multiply / Min / Max 速查；Speed Field 你的话"Speed Field 本质上是个阈值，Gas Analysis 算 vel 的 length，作为 stencil field 参与后续 vel 场的激活范围"，和"Stencil Field 大于 0.5 才算"。要改：线性三层和 Volume Mix 线性表是跨结构的运算视角，迁移时放进 Memories 运算那一侧（和"体积的索引坐标与 VEX"或矩阵笔记放一起），本页链接过去；归约里"Percentile（95% 置信区间等）"混淆了百分位和置信区间，删；Gas Reduce 的 LaTeX 改纯文本；THREADED\_METHOD9、GAS\_ReduceLocal 这些源码名来自"数据栈"页，未核实，加注；Volume Source 的模式列表可能不全（有没有 Subtract、Divide 要查）。
8. 海面求值。主页 [流程图](https://app.notion.com/p/23e3d285472680c48babf5cfef293a2c)，并入 [Displacement&Velocity](https://app.notion.com/p/21b3d285472680d2be73d75409fd35b6)、[Jacobian矩阵](https://app.notion.com/p/21b3d28547268019b6bddc13671a343f)、[Volume FFT](https://app.notion.com/p/1e53d28547268123bca9d2c5d03dd66c)、[Mask Amplitude](https://app.notion.com/p/1e53d285472680a483e4f73f503ac34b)、[ocean specturm](https://app.notion.com/p/1e53d285472681148ca4cd2745538183)、[ocean.h](https://app.notion.com/p/2573d285472680dc93cdd0fa2e8cfc09)。流程图的 ASCII 流程（Ocean Spectrum → IFFT → 位移 → 局部拉伸矩阵 → 法线和泡沫 → Guiding Volume）当骨架，其余页挂到对应步骤。要保留：流程图你的结论"理论推导是从高度场到位移场到空间域，工程实现直接生成位移场，高度场在工程中是可选不是必须"；Jacobian矩阵 页那 6 条评论全部原文，这是整组最有价值的部分（"高度场的梯度就是水平运动方向，chop 的来源！"，"位移场最后再驱动网格点的 displacement"，"频谱不含时间，速度场靠对位移场做时间微分"，"色散关系在频谱阶段算好是为了查表，不改幅度和相位"，“IFFT 的意义是批量把频域变成空间域”，“cos / sin 只是 IFFT 展开的数学工具”）；Displacement&Velocity 一句"速度是位移对时间的导数"；Volume FFT 一句复杂度；Mask Amplitude 的 Contribute 和 Suppress、"两种方式都是对 Amplitude 的 Mask，若同时输入会合并"和 Wave Instancing Points；ocean specturm 的两段 VEX 和那句"Amplitude 决定波有多高、不随时间变，Frequency 加 Phase 决定波怎么动"；ocean.h 的函数目录放成附录。要改：Displacement&Velocity 的速度公式少了负号（对 −ωt 求导得 −Aω cos）；Jacobian矩阵 评论 5 丢的复杂度补成 O(N²) 到 O(N log N)；标题和正文的 Jacobian 改"局部拉伸矩阵"；Mask Amplitude 后半的 Ocean Evaluate 内部结构（用 Blast 分离 mask 体素等）是推测，核对后再放（velocityY 在 ocean.h 里确实存在）；“Compute Normals / Foam 时额外存偏导频谱”未核实；Tessendorf、Phillips、JONSWAP、TMA 这些频谱名是标识符，可以保留但加一句它们各描述什么海况。合并后建议做成 HTML 讲解页，你的海洋工程（Ocean\_SOPFLIP）可以直接链接。
9. 引导海面层。主页 [Ocean Guiding Volume（maintain输入到dop）](https://app.notion.com/p/21a3d285472680fbbd36d41e7744fc5d)，并入 [narrowband与sink场](https://app.notion.com/p/21a3d2854726809a943bc4aaf4623a3c)、[输出Surface Field（SDF）](https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14)。要保留：五个字段的口诀"surface 给海面形状，collision 拿去做碰撞墙，sink 删深层粒子，weights 调混合比例，vel 贴频谱速度"，“Ocean Source 的 surface 不是替代 P2G 每子步重建的 surface，而是外部目标场、持续喂给 DOP”；输出 Surface Field 你的口语"相当于告诉求解器这里本来就有一层 0 等位面的水，不引入粒子就会在重力下坠落；即使手动删除粒子，下一步仍会按 SDF reseed，表面被持续撑住"和评论"Gas Advect Field 就是在对 surface 场进行更新"；narrowband 页"Ocean Source 的薄层不等于 FLIP 的 Particle Narrow Band"和你的评论"关键和 sink 场的功能重合了"。对你这条评论我的看法：两者都在删深层粒子，所以结果重合，但时机和依据不同，sink 是 SOP 侧按固定深度每帧删，窄带是求解器每个子步按离当前液面的距离删，浪花抛高再落回时只有窄带跟得上。合并时我想这样写。要改：narrowband 页"其余 cell 当空气、泊松系统变小"可疑，Houdini 文档的说法是深处仍当液体处理，要核对；"网格规模减半以上""几乎没有副作用"删；外链里的 utm\_source=chatgpt.com 去掉；节点内部名（union\_guiding\_collision 等）在 Houdini 里核对。

10) 燃烧链。主页 [flame 的消耗、补充与驱动链](https://app.notion.com/p/40d3d285472681269248e643d924352f)，并入 [Gas Burn](https://app.notion.com/p/2923d285472680ca8920dad8b1466e01)、[flame作为火焰也作为发射源](https://app.notion.com/p/4013d2854726819fa9e7f65b57f62e71)。主页讲链条（你的评论"涉及到了整体，还是为解算器链条好清楚"），Gas Burn 当参数和内部实现一节，flame 作为发射源当物理对照一节。要保留：主页开头"flame 在 Gas Burn 里只会被消耗，不会膨胀；能一直存在是因为 sourcing 在持续补；能传到远处是因为被速度场平流"，"火焰高度 ≈ 上升速度 × Lifespan × 源的 flame 值"，“temperature = flame 的范围 + 一条冷却尾巴 + 一圈扩散边”，"火球变大 = divergence 让速度向外 + 速度把 flame 带出去"，"浮力推的是谁：都推"，5 步链条；Gas Burn 的"温度是数值模拟的核心"，老版 fuel 和新版 flame 的核对修正，烟 / 温度 / 膨胀三个输出和四种消耗模式表，折叠块里的内部 VEX；flame 作为发射源的真实燃烧对照全文（"真正燃烧的是这些气体，不是固体木头"，"同一种碳烟在火里发光、冷却后变成吸光的黑烟，Houdini 把发光和吸光拆成两个场是为了控制和渲染的简化"，不经过火焰的烟那几类）。要改：Gas Burn 里"后来 Bridson 和 Fedkiw 用简化的 reaction-diffusion 强化"出处存疑，那篇火焰论文是 Nguyen、Fedkiw、Jensen 2002，删掉或改正；Pull 的代码片段只写了 lerp，没体现"只加热不降温"，和正文对不上，注明是删节；三篇里默认值段重复，只留一份；mermaid 图里的 emoji 去掉。合并后建议做成 HTML 讲解页，和火盆工程（pcgfire）互相链接。
11) 衰减与冷却。主页 [Gas Dissipate](https://app.notion.com/p/3533d2854726809e9013d2228b9b9220)，并入 [Temperature Cooling Rate](https://app.notion.com/p/1e53d285472681418a4ecade1f007625)。要保留：“Gas Dissipate 是数值衰减（Wrangle）与平滑（Gas Blur）的组合”，四种 Mode 的 VEX；Cooling Rate 你的两句原话（"实际上是一个 binding 了 temperature 场的 gas dissipate"，"它只是一个数值衰减，完全可以用 linear combination 再加一个 Gaussian blur 就可以解决"）。四种模式和 Gas Burn 的四种消耗模式一一对应，两页互相链接。要改：Δt 那处转义坏掉的公式直接写成 Δt；"这正是我们上一轮提到的"这类对话残留删；`#if ch('dominlimit')` 在 VEX 里不能这样写（#if 是预处理指令），要看实际节点是怎么写的；Cooling Rate 页"temperature 经 gas advect 驱动 vel"说反了，是 temperature 经浮力给 vel 加力、vel 再平流 temperature；“Velocity Voxel Scale 不牺牲小细节”删，那条放到合并组 13。
12) 发射源实践。主页 [实测](https://app.notion.com/p/4013d285472681018f5fdc2dc7caf3e9)，并入 [观察真实的pyro燃烧](https://app.notion.com/p/4013d285472681ba8e3ceebe388763d0)。两篇几乎都是你自己的话，全部原文保留："噪声处理发射源其实就是捏造一个稀疏的发射源，但不要 animation 开得太大，否则乱糟糟一团"，"真正的做法是缓慢地随时间产生像真实燃料一样的蔓延和衰弱"，"大的噪声制造空洞，小的噪声缓慢制造边缘发射的细节"，DOP 里两种 density（发射的和燃烧产生的），"最好是根据真实场景涂抹一个 temperature 场"，"归根到底还要去观察现实中火焰的形态"，"不完全燃烧烟雾更多，gasburn 转化的烟要调多一点"。两张观察截图（文件名像从 Obsidian 粘过来）迁移时一起带走。这组和火盆工程最相关，可以放在燃烧链讲解页的最后当"实践"。
13) 稀疏与存储。主页 [从sparse pyro看数值工具的进化](https://app.notion.com/p/2953d285472680c0ababdf9c118739cb)，并入 [nanovdb和cop pyro](https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1)、[COP Network SOP 开了 Single Output](https://app.notion.com/p/4013d2854726813abd83f8d6f624f28b)。要保留：你的结论原文"dense 仅仅成为了 sparse pyro 的一个模式，只需要允许每个 leaf node 都做计算；这也是为什么切到 dense 时 SOP Pyro 内部仍然是 sparse pyro，因为整个都被塌缩进新的 pyro solver 中了，没有值得保留的独特部分"；nanovdb 页你的评论"这其实是个正确的废话，leafnode 都是 8×8×8，然后按 leafnode 搭一层 internal，再搭第二层 internal，以 leafnode 为最小单位建立三层索引查询机制"；“GPU 不怕稀疏，GPU 怕的是指针追踪”，"把改拓扑变成一等公民节点（Pyro Configure / Activate），按子步节流"，“Pyro Configure 待在 block 外面是这套架构的核心妥协，在只读的 GPU 友好结构里为动态拓扑留出一个受控出口”；COP 那一行"Single Output 只 cook 指定的输出"。另外从别组挪进来的：Fluid Compress 的 Pack Points 与 VDB Points 量化对比、Multigrid 页的 PCG 硬件并行一节、Cooling Rate 页的 Velocity Voxel Scale。要改：“512 个线程一个 wavefront”不对（wavefront 是 64、warp 是 32）；“DOP sparse 的 16³ tile 对应第二层 InternalNode”可疑（16³ 的 InternalNode 管的是 128³ 个体素），删或改；“Dense 只能 .bgeo.sc、Sparse 能直接输出 .vdb”两者都能存 vdb，删；“Houdini 18 起转向 Sparse、Houdini 20 默认”的时间线要核对；"重\_BUILD"等转义修掉；AI 对话残留（"你的直觉不算全错"）删。VDB 树结构的部分迁移时链接 Memories 里的"VDB 树结构"和"稀疏网格对比"，不在这里重写。nanovdb 页显示 4 个讨论，只读到 1 条。
14) 时间步与子步。主页 [TimeInc](https://app.notion.com/p/4013d28547268106a541e6e68a6d07b6)，并入 [gassubstep](https://app.notion.com/p/41b3d285472680f8b160f67df9f7f86a)。要保留：TimeInc 把 @TimeInc 当流水线、每一级乘除一次的数字例子，合并公式和汇总表，“Use Timestep 关时前三级全被忽略”，Scale Time 不改步长改每帧推进的仿真时间；gassubstep 的两层（外层按 CFL 切子步必须保留，内层 reflection 是给 Advection-Reflection double 模式准备的，每个子步再切 2 遍）。要改：“Scale Time 0.5 时步长不变、每帧步数减半”要核对；CONTROLS、cflcond、update\_pass 这些内部名在 Pyro Solver 网络里确认一下；$FPS 前面的转义反斜杠修掉。CFL 改"每步最多走几格"的说法加注。
15) DOP 框架。主页 [画图按照dop的节点顺序](https://app.notion.com/p/34f3d285472681569913f8476bad8361)，并入 [框架](https://app.notion.com/p/1e63d285472680cc96eafc3f58c9154b)、[SOP Solver](https://app.notion.com/p/1e53d285472681289426d33f866d73d3)。要保留：你的学习原则原文"让自己思维和 dop 统一，画图按照 dop 的节点顺序，也就是树状而非箭头直线"放在开头；框架页的两张图（pyro.png、sop\_pyro.png）；SOP Solver 的"在每个时间步提供 SOP Context，算完写回 DOP 数据"。要改：SOP Solver 页"实际上等价于仿真的动态拓扑术语"意思不清，问你还是删。这篇是本库的入口页候选：上面那张骨架表就可以放在这里。
16) 碰撞与边界。主页 [Gas Enforce Boundary（边界条件：直接改格点值）](https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2)，并入 [碰撞思路](https://app.notion.com/p/4053d28547268058bfd0dab893870cb9)、[Collision Pipleline](https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7)、[Gas Collision Detect](https://app.notion.com/p/1ff3d285472680fc9769ca9729322c4d)、[Stick on collsion（Flip）](https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5)、[Static Object](https://app.notion.com/p/1e63d28547268072a9edd56e4caa2b97)、[Gas Feedback](https://app.notion.com/p/21e3d28547268033b824c11c9673df04)。碰撞思路的"网格层和粒子层"划分当开头，主页当正文。要保留：主页"边界条件两种落地：写进方程，或直接改格点的值；本节点是后者，不解任何方程"，"法向条件管能不能穿，切向条件管粘不粘，所有碰撞参数都只是在调这两个旋钮"，"谁负责哪一条"那张表，速度条件和压力条件"是同一件事的两面"，你的两条评论（"其实就是 boundary condition"，以及那条已解决的"一次显式定值投影 + 网格域裁剪"）；碰撞思路的"FLIP 比 Pyro 多了一层粒子，网格的边界条件管不到粒子"，"漏液比漏烟更常见"的三个原因和对策，结尾那句"调 FLIP 碰撞要同时检查 SDF 够不够厚够不够准，以及粒子在子步里有没有跳过碰撞体"；Collision Pipleline 你的评论"严格的边界条件加简单的几何推回，液体既守恒体积又不穿墙；理解权值在泊松矩阵中的作用，才能理解各解算器 Collisions 页签的参数"；Collision Detect 的 d < 0 判定、梯度当法线、P − d·n 推回；Stick on Collision 你的评论"通过逐步降低切线方向的速度，使粒子速度接近表面速度"，法向和切向分解、"越贴越黏"；Static Object 的数据流（Static Object → Build Collision Mask → SDF to Fog → Enforce Boundary → Project）和"可以带任意动画，只是不受回馈"；Gas Feedback 一句"把流体投影时的压力转成力反向施加给碰撞体"。要改：Collision Pipleline 正文"实现 No-Slip / Free-Slip"和它自己顶部的校正注矛盾，以校正为准；"最终将粒子推离碰撞体"不准，投影改的是网格速度；Collision Detect 的 hit 属性清单像从 POP Collision Detect 套来的，核对；Stick on Collision 的 stickmin、tangentscale 这些参数名和"典型值 0–0.2"是 AI 推断，标待查，结尾"希望这份拆解能帮你"删；Static Object 的参数表（Sign Sweep Threshold 默认 3、Tolerance 默认 0.001、Mode 选项列表）无出处，整张删，Bullet 那几行放 Constraints Dynamics；Dirichlet、Neumann、Robin 改成"定值边界、定法向导数边界、混合边界"，Poisson 改"由散度求压力的方程"。合并后建议做成 HTML 讲解页。
17) 权重进投影矩阵。主页 [Surface Weights](https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e)，并入 [Gas SDF to Fog](https://app.notion.com/p/2123d2854726802685c7ec97ce7699b3)。要保留：两种权重对照表（surfaceweights 是液面一侧、体积分数、中心采样；collisionweights 是固体一侧、面积分数、面采样），文档原句，生成三步；你的两条评论（“Collision Weight”“surfaceweights”，就是这张对照表的起点）；SDF to Fog 的三种算法取舍（Voxel Face Area 适合斜面曲面、Supersampling 适合方块、None 要自己建）。"逐条核对你描述中的要点"那张表压成一句常见误区：surfaceweights 来自液面 SDF 不是碰撞体 SDF，0 是空气 1 是液体。要改：SDF to Fog 那行乱码公式重写成 ∇·(w u) = 0；"算法代码与 Gas SDF To Fog 完全一致"“Houdini 版的 VOF 子格模型”"会严重漏穿""自建通常更精确"都无出处，删；chatgpt 外链参数去掉。
18) 浮力与密度重力。主页 [Gas Buoyancy](https://app.notion.com/p/1e53d2854726818885f5c6e37221036a)，并入 [density gravity](https://app.notion.com/p/4013d285472681e48786f2c408e621cb)。要保留：你的三条评论提到正文开头（"说白了让烟雾有了质量，可以浮起和落地"，"浮力是加速度，不是力"，"根据这个温度差来计算一个向上的加速度"）；你的手记（环境温度和参考温度由 python 参数表达式给 lift 生成系数；gravity 实际 binding 了 gas buoyancy 的 lift 和方向）；蘑菇云那段和口语总结"Buoyancy 往上推，density\_gravity 往下拉，Turbulence 在里面乱搅和，Disturb 还在边缘撕扯"；density gravity 只留三点：按密度算局部重力、空间上有差异（只让实在的物质掉落）、终端速度限速。要改：density gravity 页几乎全是"高端影视社区认为……不可或缺的秘诀"这类 AI 吹捧，删；页里反复说"这串代码"但没有代码，要从原 hip 里找；它到底是你自己写的 wrangle 还是 Sparse Pyro 内置的（Gas Disturb 页的 hython 核对把它列在内置 Forces 顺序里），见"要核实的说法"；Buoyancy 的"几乎是逐字照抄 Fedkiw 2001""完全同构"删成"参数和那篇论文的符号一一对应"；Boussinesq 近似改"只在重力项里保留密度差的近似"；正文多处 Buoyance 拼写修正。
19) 扰动与湍流。主页 [Gas Disturb](https://app.notion.com/p/28f3d285472680c19ca6df9f445d91aa)，并入 [Gas Turbulence](https://app.notion.com/p/1e53d28547268130916dc3c0701d67d4)（只有一个指向 Curl Noise 页的链接）。要保留：主页几乎全部，这是本库实测核对最扎实的一页：尺度分工"小尺度局部形变归 Disturb，低频大尺度位移和翻滚归 Turbulence"，Disturb 2.0 不是 curl noise、不保证无散度，Block-Based 与 Continuous，Rotational Force 只转方向，hython 拆出的 Forces 顺序，老 Shredding"沿温度梯度硬推拉"和新版"只旋转"的差别与得失，用温度梯度复现老 Shredding 的节点方案和 VEX 补丁，十字形伪影。Turbulence 那个 Curl Noise 链接放进尺度分工那一句。要改：VEX 里写死的 × 24 改成用 $FPS；“H18 引入 Sparse Pyro”的版本号核对；“Strength 取老版 24 倍”补出处。合并组 18、19 和下面原样保留的 Gas External Force 三篇，迁移后建议做成一篇"加力"HTML 讲解页。

## 单独做成 HTML 讲解页（2）

- [Gas Advect Field](https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0)：本库质量最高的一页，已经合并过你原来的"流体对流与特征线法"两页，还附了你做的 Burgers 特征线交互 HTML。要保留：开头"每个格子沿特征线回头看，上一时刻从哪里来就取那里的值"，"不是把东西推出去，而是每个格子回头问我上一刻是谁"，"这页最重要的一点"——路径误差（Trace Method + CFL）和插值误差（Advection Scheme）是两个独立旋钮，"对流不等于积分器，对流是一个算子，它调用积分器寻路"，MacCormack / BFECC"把插值糊掉的边缘重新锐化回来"，Pyro 与 FLIP 的耗散差别，术语约定表。要改："五点差分"在 3D 是七点；半拉格朗日、Forward Euler、Runge-Kutta 换成描述性叫法（回溯取值、一步直走、多次采样加权）；Blend"0.05–0.1"、“OpenCL 不认 Stencil Field”补出处；去 LaTeX。
- [Surface Pressure 与表面张力](https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f)：已经合并过《表面张力与曲率》《曲率/压力计算》，有 H22.0.368 内部节点核对和你自己的实测数字。要保留：开头"FLIP 的 surface tension 本质上就是构造一个 surface pressure 场丢进投影，不加力项也不直接改速度"，内部链路，“p\_surface 只进右端项 b，不改矩阵 A”，五层对应表，实测（500 常数与 0 只差 4.5e-6，500 × P.x 让质心偏移 0.038），你的 4 条评论（"其实就是构建了代表边界条件的矩阵呗"，"关联局部曲率矩阵、关联曲率、关联二阶微分算子"，"表面张力其实就是两个界面差的压力"，"说白了 SDF 也是离散状态下的 SDF，建立在体积下的 SDF"）。要改：黑塞矩阵改"局部曲率矩阵"，Young–Laplace 改"界面两侧压力差等于张力乘曲率"，Dirichlet 改"定值边界"；下标里的转义反斜杠修掉；去 LaTeX。和合并组 6 互相链接。

## 单独重写（1）

- [Gas Particle Count & Gas Seed Fluid Particles](https://app.notion.com/p/1e53d28547268079bc16e9747ba1aad9)：拼贴痕迹重，同一件事讲了好几遍，正文里还留着"需要的话，我可以打开 FLIP Solver 帮你确认"。重写成一篇短的"reseed 与 droplet"。要保留：“reseeding 和 droplet 都读同一个密度场，是平行的两个用户，不是上下游”，"密度场是尺子，droplet 用它给粒子贴标签，reseed 用它给格子调粒子数"，“reseed 不会给 droplet 补粒子，否则飞溅的水滴会凭空长胖”，Seed Fluid Particles 参数，Narrowband 强制打开 reseeding。啤酒页那句"属于 reseeding 的逻辑"也放这里。要改：一处说"同一个密度场"、另一处说 reseed 是硬计数不用核函数而 droplet 是核密度估计，两句有张力，Droplet 用哪个 microsolver 页里自己写了待查；PointIndexGrid、HDK 点邻域结构对照、Green 2008 那一大段迁到你的空间数据结构笔记（Memories 的"空间哈希""点云半径查询"旁边），这里只留一句链接。

## 原样保留（3）

- [Gas External Force](https://app.notion.com/p/1e53d285472681a8817ff7970f010c4b)：只留"Forces 端口与散度"那节当加力的总论（开头节点说明压成一句）。你的结论"投影保证的是不可压缩，并不守恒能量，动能只会减少"和散度表、遮罩乘积公式 ∇·(W v) = W ∇·v + v·∇W 都保留。只需改两处：Shredding 那行是老版描述，按 Gas Disturb 的核对改成"新版只旋转方向"；"插在 Pre-Solve 链"对 Sparse Pyro 不成立（只有 Objects、Advection、Sourcing、Forces 四个输入）。去 LaTeX。
- [FLIP 粒子预览着色：速度 + 涡度 → 深蓝/白色带](https://app.notion.com/p/41b3d285472681c89bfde487e220af16)：从 beachz 的 hip 逆向出来的拍屏着色，完整可用。小结"两项相加再 clamp，速度快或旋转强任意一项够大就变白"原样保留。建议在你 Notion 里那篇拍屏设置笔记里链接过来，stone\_gate 瀑布的速度范围那段也可以在瀑布工程档案里链接。
- [变密度 FLIP 气泡](https://app.notion.com/p/4303d2854726817f8f9ac0003f84f16f)：原理、最小练习和踩坑表都完整，留在本库当 FLIP 技巧（分类从"燃烧与发射源"改到技巧）。写死的节点路径 /obj/chain\_preview/tablet/... 和那段工程 VEX 在化学仪器子弹时间工程档案里也放一份链接。

## 迁到库外（13）

- [Physical Parameters](https://app.notion.com/p/1f03d2854726805c8eddc557cc7d3b3d)：Bounce、Friction 这些是 POP、RBD、Vellum 共用的碰撞参数，放 Constraints Dynamics 的碰撞那一行。公式坏了要重写，"与 RBD、Vellum 用同一个库"没出处，删；库仑摩擦改"摩擦上限与法向冲量成正比"。
- [Rain Drops](https://app.notion.com/p/1f23d285472680ab98dac0de7b3e9d99)：玻璃上雨滴流动的 POP 技巧，和 Gas 无关，放 Constraints Dynamics 的 POP 那一列或技巧目录。代码里 len 为 0 时会先除零，搬的时候顺手修。
- [Using Acceleration For Smoother Particle Simulations](https://app.notion.com/p/1e53d285472681bea6cdcff054d6fb35)：教程配套的点云速度平滑 VEX，放 POP 技巧，和 Memories 的"点云半径查询"互链。要重写排版，按你的习惯拆成几个 wrangle，配一句说明"速率和方向分开向邻域加权靠拢，加速和减速各给权重"；函数定义夹在语句中间可能编译不过，要实测。
- [Gas Integrator（粒子的时间积分）](https://app.notion.com/p/4013d285472681e29c42e25906457894)：页里自己说"它是 SPH 粒子流体的积分器，不属于 FLIP 或 Pyro 的主流程"。放 Numerical Analysis 的时间积分笔记，和 Gas Advect Field 的 Trace Method 互链。"嵌入式 RK 自己给自己打分"那段保留；Euler、Runge-Kutta、RKF45 换成描述性叫法；“SPH 往往要 7 到 20 步”核对 FLIP 文档原文。
- [GPU求解nanovdb](https://app.notion.com/p/4013d2854726815a9334c4ca0a8e6bcf)：讲 GPU 压力求解为什么在边界、预条件子、精度、拓扑变化上不如 CPU。标题说 nanovdb，正文几乎没讲。AI 长文，"如 Axiom 改用 Jacobi"“FP16 用于压力求解”都没出处，"非对称矩阵"说法可疑（压力矩阵是对称的），"完全不精确 Cholesky"应为不完全 Cholesky。放 Dynalink 的 GPU Gas 调研，整篇标"未核实"，正好对着你现在 C3 那一步核对。
- [ocean材质编译](https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a)：XPU 渲不了老 ocean 材质、烘焙置换、Ocean Procedural，属于渲染。你的评论"复杂材质的编译和计算还得靠 CPU"和那句类比"贴图像录好的视频，波谱像公式，代入时间就能算出任意一帧"保留。cusp 那节链接到合并组 8 的局部拉伸矩阵。
- [Karma Pyro Shader 的曲线映射](https://app.notion.com/p/40c3d285472681a08948d180b41dc8c4)：渲染，带你做的 Source Range 交互 HTML。你的口语那段可以改成一句"Source Range 把一段温度映射到曲线横轴，超出最大值的部分映射不到"。和火盆工程互链。
- [渲染器如何渲染烟雾体积](https://app.notion.com/p/4073d28547268082a8a2cafa7286748f)：渲染。核心句"渲染器把网格当成连续函数来采样，格子只是存储方式不是显示方式"保留。
- [速度场缩放后如何匹配运动模糊](https://app.notion.com/p/4013d2854726815bbdd9fe83aab23792)：渲染。结论"vel 和几何按同一比例缩放"保留，你的提问原文也保留（"渲染时缩放回来，运动模糊怎么还匹配原来的运动"）。
- [(Trick)waterfall Gas Field to Particle](https://app.notion.com/p/1e63d2854726807d92a1c9cc0bdbd3cf)：瀑布工程（air field flip）档案，高度 130–250 是这个工程的值。你追加的两句原文保留（"与之前的不同，这步的 G2P 是 density 场的值，density 高则速度高，之前的是计算距离表面的"，"这个属性和 droplet 有啥区别呢"）。通用的一段"用 Gas Field to Particle 把 surface 采到粒子上当深度系数"放进合并组 1 的 G2P 节。“lerp 得到标量系数”不对，Cd 是向量，改。
- [Waterfall视觉构图](https://app.notion.com/p/1ef3d28547268058a5c9ebd95dba89ac)：瀑布工程档案（和上一篇共用同一张参考图）。"黄金三层次"“1:√2:2”是 AI 规则，保留但标成参考，不当结论。
- [啤酒beer模拟，结合灯光文件](https://app.notion.com/p/2663d28547268094908be1463d82ea7f)：只有两张截图、lighting.hip 和一句"属于 reseeding 的逻辑"。hip 放你的 houdini-projects 仓库，那句并到 reseed 页。
- [Bioway Cloud](https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21)：积云课程笔记，带 billowy\_cloud\_sim.hip 和 4 张截图，放课程或工程档案，标题改成 Billowy。你的两条评论都保留，尤其"我反思了下积雨云的做法，根本还是缺少参考，导致一开始的大体动态全凭想象在做"。“Gas Configurement”不是已知节点名，大概是 Vortex Confinement，问一下或改。

## 丢掉（5）

- [Gas Curve Force](https://app.notion.com/p/1e53d28547268159a133c68149438a71)：整页是 AI 推测的节点内部实现，你自己评论"存疑，和节点内部完全不一样"。如果想留，只留一句"可以用 xyzdist 加 primuv 自己做曲线力场"放进加力那篇。
- [Rebuild（Gas Particle to SDF）& Advect（Gas Advect Field）](https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3)：内容已拆到 Gas Advect Field 和"VDB From Particles & Gas Particle to SDF"，只剩一张截图和两个链接。截图挪到合并组 3，有几篇页面链接到它，迁移时改链接。
- [Depth（白水）](https://app.notion.com/p/1e63d28547268032ad02cbb6fdb70b1c)：四句泛泛的介绍，没有节点和参数。
- [Script Solver](https://app.notion.com/p/1e53d285472681f9b65dc0538da2eda3)：一句没写完的话。
- [Sparse Pyro 相关笔记整理引言](https://app.notion.com/p/f333d285472683bab7fb01fbf169d1f6)：AI 回答的相关页索引，已经用作合并组 13 的清单。

## 待你拍板

这 4 篇主要内容在图片或附件里，我没法判断：

- [缓存导图](https://app.notion.com/p/3593d2854726806b85aac76976ca009b)：只有一张 champagne.png。如果是香槟效果的缓存流程，放工程档案；不然丢。
- [VDB优化Ocean Layer的Velocity Field](https://app.notion.com/p/1e53d2854726803cb5cbddd8cfd49960)：只有两张截图。如果截图里有你自己的网络，补一句说明并到合并组 9；不然丢。
- [叠加泡沫贴图法（待整理和Claude整理重合）](https://app.notion.com/p/2603d285472680e3b4edcf3064074711)：两句话、两张截图和 ocean\_custom\_foam.hiplc、sipi\_foam\_pattern.hda 两个附件。你的判断"梯度力场法应该只适合翻涌的感觉"保留。标题说和一篇 Claude 整理的页面重合，我在库里没找到是哪篇（最接近的是 ocean材质编译 的泡沫部分）。附件我建议放 houdini-projects 仓库，文字并到合并组 8 的泡沫一步。
- [Ramp以增强区域的粒子属性rebelway沙滩（claude在做）](https://app.notion.com/p/1e63d2854726804d8088f64aa2a05ada)：两张截图加两句："用对 x 轴坐标 ramp，提高 airresist 属性以增强浪花效果"，“colormix 是不是可以换掉，这个节点有点罕见”。属于 Rebelway 沙滩课程，课程档案还在的话放过去；不然把第一句并到技巧目录。

另外 3 个问题需要你定：

1. 渲染那 5 篇（ocean材质编译、Karma Pyro Shader、渲染器如何渲染烟雾体积、速度场缩放后匹配运动模糊，加上原样保留的 FLIP 粒子预览着色）放哪里？我倾向在 Memories 里单开一个"渲染与观察"目录，不放回 Gas，因为它们都不碰求解，只管怎么看。你也可以选择在 Gas 里留一列"看"。
2. Gas Blur 能不能代替黏性。Gas Viscosity 页你评论"gas blur 等价"，正文说不能代替。我的看法是两者都对：对密度、温度这些标量，在高斯核、无边界、常系数时 Blur 和扩散数值上等价（Gas Blur 页自己的结论）；但用在速度上，Blur 会把纯旋转也抹平，真正的黏性只惩罚形变，所以官方说小黏度能凑合、会错误地阻尼旋转。合并时我想这样写，你同意吗？另外 Gas Blur 内部到底是卷积还是隐式解方程，我想在 Houdini 里看一下节点网络再写。
3. 粒子技巧放哪里。Rain Drops、Using Acceleration 这类 POP 技巧，加上 Gas Integrator 的 SPH 积分，我建议跟 Constraints Dynamics 的 POP 那一列走（那边已经有 POP Solver 流程、Collision Behavior），不在 Gas 里。如果你打算以后单开一个"粒子"目录，就放那里。

## 读取情况

92 篇全部读到，没有截断，没有子页面。28 个讨论里读到 24 个，全部是你自己写的，已经写进上面对应的条目；Gas Project Non Divergent 有 1 个、nanovdb和cop pyro 有 3 个讨论显示存在但读不到内容（可能是空线程或已删除）。没看的有：图片（缓存导图、VDB优化Ocean Layer、框架、观察真实的pyro燃烧、Gas Feedback、Rebuild & Advect、Mask Amplitude 4 张、叠加泡沫贴图法、Ramp 沙滩、啤酒、Bioway Cloud 4 张、Waterfall 两篇、Gas Burn、Gas Dissipate、Cooling Rate、Multigrid、Ocean Guiding Volume、Gas Particle Count、画图按照dop的节点顺序）；附件（Gas Advect Field、Advection-Reflection、Karma Pyro Shader 里嵌的 HTML 只看了页面文字；Adaptive 附的八叉树论文 PDF；lighting.hip、billowy\_cloud\_sim.hip、ocean\_custom\_foam.hiplc、sipi\_foam\_pattern.hda）。页面 mention 到的库外页（Curl Noise、傅里叶展开与球谐函数、黑塞矩阵、拉普拉斯算子、泊松方程、VDB From Particles & Gas Particle to SDF、数据栈、SPGrid与openVDB、VDB Data Structure、阶数与 Big-O）没有展开读。

## 要核实的说法（合并时一起查）

页面之间的矛盾：

- Gas Blur 是卷积滤波还是隐式扩散（同一页前后矛盾）。
- Gas External Force 的 Shredding 描述和 Pre-Solve 说法，以 Gas Disturb 的 hython 核对为准。
- density gravity 是自写 wrangle 还是 Sparse Pyro 内置。
- Vorticity 页"APIC 在粒子层面提取涡度"，以 PIC / FLIP / APIC 页为准。
- Collision Pipleline 正文和它自己的校正注。
- Temperature Cooling Rate"temperature 经 gas advect 驱动 vel"说反了。
- narrowband 页"窄带外的格子当空气"。
- Gas Particle Count 页"同一个密度场"与"reseed 硬计数、droplet 核密度估计"。

单页里没有出处的说法：

- Gas Burn 的"Bridson 和 Fedkiw"出处（应是 Nguyen、Fedkiw、Jensen 2002）。
- MPM 的"高斯-泰特本构"。
- Stick on Collision 的参数名和典型值，Static Object 的参数表，Collision Detect 的 hit 属性清单。
- Bioway Cloud 的"Gas Configurement"。
- Gas Dissipate 的 #if ch() 写法。
- Fluid Compress 的"体积缩减 50%\~70%"。
- GPU求解nanovdb 整篇（Axiom、FP16、非对称矩阵）。
- nanovdb 页的 wavefront 和 16³ 对应 InternalNode。
- Sparse Pyro 的版本时间线（H18 / H18.5 / H20）。
- Gas Advect Field 的 Blend 0.05–0.1、OpenCL 不认 Stencil Field。
- Gas Viscosity 的"Jacobi 约 6 倍迭代""复杂约三倍"。
- Gas Integrator 的"SPH 要 7 到 20 步"。
- Gas Disturb 的"Strength 取老版 24 倍"。
- TimeInc 的 Scale Time 与步数关系。
