# VDB 节点一览

这是 Houdini 里 VDB 节点的索引，按用途分组；后半是一张"每个节点背后是哪种核或算子"的对照表，帮你从运算的角度认节点：生成、平滑、求导、形态学、重采样各是一类运算。

## 按用途分组

生成（Create / Generate）：VDB from Polygons、VDB from Particle Fluid、VDB from Particles、VDB to Spheres、VDB Rasterize Frustum。mesh 转 SDF 的步骤见 [SDF 与布尔](sdf-boolean.md)，粒子转 Volume 见 [粒子转 Volume](particles-to-volume.md)。原笔记在 VDB to Spheres 后面写了"空外接圆三角剖分"，没说明关系；这个节点做的是用大小不一的球填满 SDF 内部，两者的联系待查。

合并与布尔（Combine / Boolean），对多个 Volume 做并、交、差、morph 等融合：VDB Combine、VDB Morph SDF、VDB Merge、VDB Fracture。

重采样与修整（Resample / Refine）：VDB Resample、VDB Renormalize SDF、VDB Reshape SDF、VDB LOD。Resample 的目的是精度一致：变形、融合或从其他软件导入 VDB 时，不同区域的体素分辨率或细节层次可能不一样，resample 把一个 VDB 的数据转移到另一个变换或体素大小不同的新 mesh 上。两个 VDB 做 Combine 之前体素对不齐，也要先过这一步。

平滑与滤波（Smoothing / Filtering），Volume 的模糊、光滑、保边处理：VDB Smooth、VDB Smooth SDF。

模拟场（Simulation Fields），用于流体和速度场：VDB Advect、VDB Advect Points、VDB Potential Flow、VDB Project Non-Divergent、VDB Occlusion Mask。

激活、裁剪、分割（Clip / Activate / Segment），管理哪些体素有效：VDB Activate、VDB Activate SDF、VDB Clip、VDB Convex Clip SDF、VDB Segment by Connectivity、VDB Collider。

分析与调试（Analysis / Debugging）：VDB Analysis、VDB Diagnostics、VDB Visualize Tree。原笔记给 VDB Analysis 留了一个标题"Nabla (∇) 算子计算梯度、散度和旋度"，正文是空的；这个节点就是在 mesh 上用差分算 Gradient、Divergence、Curl、Laplacian、Mean Curvature 等，SDF 的梯度就是法线，见 [梯度与法线](gradient-normal.md)。

向量处理（Vector Handling）：VDB Vector from Scalar、VDB Vector Split。

VDB 点（VDB Points），操作 VDB Point Cloud 数据结构：VDB Points Group、VDB Points Delete。

## 各节点背后的核函数与算子

| 功能节点 | 核函数 / 结构元 | 语义 | 数学类型 | 典型用途 |
| --- | --- | --- | --- | --- |
| VDB From Particles | 顶帽核（单位球内为 1，外为 0） | 生成型核 | 积分算子（在支持域上卷积） | Point Cloud → Volume（Fog 或 SDF） |
| VDB Smooth（Mean / Gaussian） | 方盒 / 钟形 | 平滑核（低通卷积） | 线性卷积算子 | 去噪、模糊、预滤波 |
| VDB Smooth SDF | 均值、钟形、曲率流、拉普拉斯流 | 曲率流（几何扩散） | 非线性偏微分算子 | SDF 重建、表面张力感、保形 |
| VDB Analysis（Laplacian） | 二阶导数核 | 高通 / 边缘算子（微分卷积） | 拉普拉斯算子 | 特征提取、锐化、形态约束 |
| VDB Reshape SDF（Dilate / Erode） | 结构元（6 / 18 / 26 邻域） | 形态学（邻域取 max / min） | 非线性算子 | 壳层、厚度、补洞 |
| VDB Resample | 无（最近邻 / 线性插值） | 采样算子 | 插值映射 | 改分辨率、跨 mesh 对齐 |

（原表把拉普拉斯一行写作 VDB Filter (Laplacian / LoG)，把 Dilate / Erode 写成独立节点；Houdini 里没有叫 VDB Filter 的节点，单独输出拉普拉斯的是 VDB Analysis，Dilate / Erode 是 VDB Reshape SDF 的模式，这里改正。另外 VDB Smooth SDF 的 Laplacian Flow 模式是把拉普拉斯当扩散用，效果是平滑，属于低通；同一个算子当输出看是高通，当速度用就是扩散。）

平滑核、拉普拉斯、曲率流为什么是同一件事的不同用法，扩散与拉普拉斯那篇有完整解释，见 [扩散与拉普拉斯](diffusion.md)。原页末尾有一张图，在原笔记里。

> 原笔记：VDB 一览、vdb combine （SDF boolean）
