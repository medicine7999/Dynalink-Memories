# 粒子转 Volume

粒子到 Volume 有两条主线：一条是体素里存到粒子的距离，用它定义表面（距离场）；另一条是体素里存属性值或总量（密度、速度、温度等属性场）。两条线都是"对每一个体素中心，看周围的粒子"，区别只在体素里记的是距离，还是粒子属性按权重的累计。

## 主线一：转成距离场

基于 φ(x) = minᵢ (|x − pᵢ| − rᵢ)，用最近点距离和粒子半径核构造一个 SDF：|x − pᵢ| 是体素中心到粒子中心的距离，减去半径 rᵢ 就是到这颗"球"表面的距离。

每个粒子会根据它的半径生成一个局部距离场，离粒子中心越近，SDF 值越小。VDB 体素的值由周围粒子的距离场合并决定，比如取最小值或加权平均。所有粒子的局部场合并成全局场，最后按阈值提取表面。取最小值就是把所有小球做并集，和 [SDF 与布尔](sdf-boolean.md) 里的 min 并集是同一件事。

经验不等式：

粒子半径 + (bandwidth × 体素尺寸) ≥ ½ × 体素尺寸

意思是球加上外扩的那几层，至少要盖住半个体素，否则粒子会落在体素中心之间被漏掉。

原笔记里对参数的直觉：

Point Radius Scale：把粒子画成多大的球，也就是球的真正半径 r。
Interior / Exterior Bandwidth：给这颗球再套几层，决定算法往外多扩几格体素。
Weight Factor：只影响每格体素的权重，不扩大搜索半径。

文档核对（H21）：外扩格数的参数叫 Half-Band Voxels，没见到 Interior / Exterior Bandwidth 和 Weight Factor。上面那几行是原笔记，具体以当前版本的节点为准。

VDB From Particles 的输出。Distance VDB：每个体素记录到最近粒子的距离，可以是有符号（SDF）或无符号。Fog VDB：以 pscale 为半径的球内为 1、球外为 0，不是权重累加。Mask VDB：最大半径和最小半径两个 level set 表面做 CSG 差得到的 fog，用来约束后续平滑，防止表面细节被抹掉。Point Attributes：另外生成属性 VDB，只写粒子附近的体素。Minimum Radius in Voxels：小于这个半径的粒子被忽略，文档建议不要低于 1.5，否则容易锯齿。

DOP 里对应的是 Gas Particle to SDF：

| Method | 体素的值 |
| --- | --- |
| Average Position | 半径覆盖到该位置的所有粒子的加权平均距离 |
| Closest Particle | 到最近粒子的距离 |
| Closest Particle Uniform Radius | 同上，但假设半径一致，换用更快的空间查询，能扩展到数百万点 |

Surface Index：Closest 两种模式下，记录每个体素用的是哪个点的点号，Gas Particle to Field 的 Extrapolation Index 可以直接用它。Rebuild SDF：默认输出是到最近点的距离，开启后重建成有效 SDF，只在 Closest Particle Uniform Radius 下有效。

所以这条线的共同点是存距离，不全是取 min：Average Position 是加权平均距离。"找半径内的粒子"这一步本身就是邻域查询，见 [Point Cloud 半径查询](pc-query.md)；半径一致时可以用固定格子的哈希，见 [空间哈希](spatial-hash.md)。Rebuild 这一步在 FLIP 流程中的位置，见另一页《Rebuild（Gas Particle to SDF）& Advect（Gas Advect Field）》，不在本库。

## 主线二：转成密度和属性场

对每一个体素中心，累加周围粒子对它的贡献。Volume Rasterization 和 Gas Particle to Field 本质上都是：插值函数 + 权重累计，把粒子上的离散属性映射到体素网格（field / volume / VDB）上。

两种写法，wᵢₚ 是粒子 p 对体素 i 的权重：

| 写法 | 计算 | 用在 |
| --- | --- | --- |
| 累加 | qᵢ = Σₚ wᵢₚ qₚ | 广延量（质量、体积）：粒子变密时总量应该变大 |
| 归一化平均 | qᵢ = Σₚ wᵢₚ qₚ / Σₚ wᵢₚ | 强度量（速度、温度）：粒子变密时值不应变大 |

节点对照：

|  | Volume Rasterize Attributes | Gas Particle to Field |
| --- | --- | --- |
| 用途 | 把 Point Cloud 的 float / vector 属性烘焙成 VDB，内部用 Volume Rasterize Particles | 每个子步把粒子转到网格上 |
| 输出 | 稀疏 OpenVDB | DOP 场；FLIP 速度场为稠密 MAC 格 |
| 邻域与权重 | Filter 选 Gaussian 或 Box。Gaussian 边缘平滑，粒子大时有用；粒子小于体素时 Box 更快，结果相近 | 默认按粒子半径取邻域；Accumulated 只写最近 8 个体素，权重是三线性 |
| 写法 | Weighted Average / Covered Average / Accumulated / Stochastic | 默认归一化平均；Accumulated 配 Add 累加 |
| 总量 | Accumulated 是简单相加；Coverage Attribute 总是用 Accumulated 写入 | Accumulated + Add 保住总和；默认的归一化平均不保总和 |

VDB From Particles 的 Fog 输出虽然也是"密度"，但它是球内 1、球外 0 的顶帽核，不做权重累加；要按粒子多少出密度，走这条线。Gas Particle to Field 的完整参数和 PIC / FLIP / APIC 见另一页《Gas Particle to Field & Gas Field to Particle（P2G / G2P）》，不在本库。各节点背后是哪种核，见 [VDB 节点一览](vdb-nodes.md)。

> 原笔记：VDB From Particles & Gas Particle to SDF（距离场）、Volume Rasterization & Particle to Field（权重插值）（溅射）
