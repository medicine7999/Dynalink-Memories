<!-- notion-backup | exported 2026-12-23T11:35:43Z | id 3523d2854726808bbfaec78c3fc642e4 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4 as of 2026-10-25T03:37:20.349Z:
<page url="https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4","分类":"Solver Pipeline（主流程）","名称":"Fluid Compress","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
```mermaid
graph TD
Input["从 DOP 导入的混合流体数据"]
Input --> P["Particles"]
Input --> S["Surface SDF"]
Input --> V["Vel+Pressure"]
P --> Output["输出"]
```

<p />

内部是一个压缩逻辑数据流

<b>1. 打包与数据结构原理</b>

- <b>Pack Points（Houdini Native Packed Geometry）：</b>
  <p>
  基于均匀空间网格（Spatial Grid / Tile）分割粒子。它按 <code>Tile Size</code> 将粒子划分到不同的 3D 空间块中，并将每个块内的粒子整合为单个 Packed Primitive。用 <code>Unpack</code> 恢复为标准 Houdini 点集
  </p>

  <p>
  其主要目的在于<b>几何体级别的封装</b>，优化视口显示速度与 I/O 磁盘写出，但<b>不会改变粒子坐标和属性的底层存储精度与表达形式</b>（内部粒子坐标仍为 32-bit float）。
  </p>
- <b>Convert VDB Points（OpenVDB Points Tree）：</b>
  <p>
  基于 OpenVDB 稀疏体素树结构（VDB Tree）。它将粒子映射到 VDB 叶子节点（Leaf Node）的体素中，并执行<b>数据层面的有损/无损位压缩（Bit-level Quantization）</b>。
  </p>

  <p>
  例如界面中的 <code>16-bit Fixed Point</code> 选项，直接将粒子的 32 位浮点世界坐标转换为相对于体素中心点的 16 位定点数偏移量，从底层内存与文件级别降低数据体积。用 <code>Convert VDB Points</code> (Unpack 模式) 或 VDB 算子处理。
  </p>

<b>2. 核心属性与压缩特性对比</b>

| <b>对比维度</b> | <b>Pack Points (packpoints)</b> | <b>Convert VDB Points (convertvdbpoints)</b> |
| --- | --- | --- |
| <b>底层数据结构</b> | Houdini Native Packed Primitives (空间分区块) | OpenVDB Sparse Grid (VDB Points 图层) |
| <b>坐标压缩机制</b> | 无压缩（保持 32-bit 原始浮点坐标） | 位级量化（16-bit Fixed Point / 8-bit 定点相对偏移） |
| <b>内存与磁盘体积</b> | 仅减少图层/元数据开销，体积压缩有限 | 极高（坐标与属性经位量化后体积可缩减 50%\~70%） |
| <b>主要应用场景</b> | 视口快速预览、分块延迟加载（Delay Load） | 磁盘缓存持久化存储、深层体素数据压缩 |
| <b>下游交互方式</b> | 用 <code>Unpack</code> 恢复为标准 Houdini 点集 | 用 <code>Convert VDB Points</code> (Unpack 模式) 或 VDB 算子处理 |

<b>3. 在 Fluid Compress 网络中的协作逻辑</b>

在节点图中，<code>packpoints1</code> 与 <code>convertvdbpoints1</code> 通常由开关节点（如 <code>switch_pack</code>）控制二选一，或作为互补层级存在：

- 当系统配置为标准 Packed 模式时，使用 <b>Pack Points</b> 输出带有 Tile 包围盒的原生 Geometry，兼顾兼容性与加载效率。
- 当开启极高压缩率模式时，使用 <b>Convert VDB Points</b> 触发 16-bit 坐标量化，以牺牲极小坐标精度为代价，获取最小的磁盘文件尺寸。

这两个 VOP 网络分别实现了 <b>Surface SDF 场的边界平滑截断</b> 与 <b>Velocity 速度场的动态逆向追踪剔除</b>。它们的核心目的都是<b>在不破坏后续解算/渲染效果的前提下，清理无用体素，最大化压缩文件体积</b>。

- <b>Surface 窄带：</b> 把远离表面的 SDF 数值强行“归一化”为常量，让 OpenVDB 树吃掉这些平坦区域。
- <b>Velocity 窄带：</b> 通过逆向 Trace 算法，剔除深层内部和空气中对表面演化无贡献的无效速度，只保留能推动表面形态或飞溅粒子的关键速度向量。

### Surface SDF 场的边界平滑截断(<code>clamp_bandwidth</code>)\*\*

这张图通过计算当前体素到边界及表面 SDF 的距离，对 SDF 距离值（SDF Distance Value）进行物理截断。

<b>1. 边界外插防畸变（边界 Padding 处理）</b>

- <b>节点：</b> <code>ix, iy, iz</code> $\rightarrow$ <code>subtract1</code> $\rightarrow$ <code>clamp2</code> $\rightarrow$ <code>volumeindextoposfile1</code> $\rightarrow$ <code>distance1</code>
- <b>逻辑：</b> 利用 <code>voxelpad</code> 限制体素索引，计算“原体素位置”与“靠近网格边缘的截断体素位置”之间的欧氏距离 <code>dist</code>。如果当前体素靠近包围盒边界，会加上这个额外的距离偏移量 <code>add1</code>。这能保证 SDF 场在网格边缘平滑过渡，防止在边缘处产生陡峭不连续的伪影。

<b>2. 深度阈值截断（Bandwidth Clamping）</b>

- <b>节点：</b> <code>bandwidth</code> $\rightarrow$ <code>negate1</code> $\rightarrow$ <code>clamp3</code> $\rightarrow$ <code>clamp1</code>
- <b>逻辑：</b> 读取原本的 <code>surface</code> 采样值（代表体素到流体表面的符号距离），将其强制限制在：

$$
\text{SDF Value} \in [-\text{bandwidth}, \, +\text{bandwidth}]
$$

- <b>目的：</b> 流体内部极深或空气中极远处的 SDF 数值对构建网格（Meshing）毫无作用。将其统一 Clamp 到固定的最大/最小值后，VDB 网格可以将这些常量区域直接合并（Tile 化），从而消灭大量冗余体素数据。

### <b>图二：速度场的逆向对流剔除 (</b><b><code>limit_velocity_bandwidth</code></b><b>)</b>

黄色 Sticky Note 清晰地写出了它的核心算法原理：

<b>算法逻辑：</b> 如果当前体素的速度不为零，且它当前处于窄带（Bandwidth）之外；算法会沿着速度场\*\*逆向对流（Advect Backwards）\*\*追踪一个时间步。如果在逆向追踪后，该点仍然处于窄带之外，则将该体素的速度直接清零 (<code>vel = 0</code>)。

<b>1. 触发判定条件（</b><b><code>and1</code></b><b>）</b>

只有满足以下 3 个条件，才会进入 <code>if_begin1</code> 逻辑分支：

- <code>compare1</code>：当前体素在 SDF 场中的深度超出指定的窄带范围（<code>cur_depth > velband</code>）。
- <code>compare2</code>：当前体素的速度模长平方大于极小阈值（<code>dot(vel, vel) > minspeed^2</code>），即有有效速度。
- <code>limitvel</code>：开启了速度限制开关。

<b>2. 逆向粒子对流追踪（</b><b><code>advectbyvolumes1</code></b><b>）</b>

- <b>节点：</b> <code>negate1</code>（将 <code>advecttime</code> 取负）$\rightarrow$ <code>advectbyvolumes1</code>
- <b>逻辑：</b> 使用负时间步长（$-dt$）从当前位置沿速度场反方向回溯。这相当于回答一个问题：<b>“在上一个瞬间，这个速度体素是不是从流体表面喷射出来的？”</b>

<b>3. 最终保留与清零（</b><b><code>volumesamplefile1</code></b><b> </b><b>$\rightarrow$</b><b> </b><b><code>compare3</code></b><b> </b><b>$\rightarrow$</b><b> </b><b><code>twoway1</code></b><b>）</b>

- 采样子流回到过去位置后的 <code>surface</code> 距离值。
- <b>若回溯后进入了表面窄带内：</b> 说明这个速度是流体飞溅（Splash/Spray）或表面运动的推力，<b>保留该速度</b>。
- <b>若回溯后依然在窄带外：</b> 说明这是远离流体主体且与表面运动无关的孤立废弃速度值，<code>twoway1</code> 将其输出置为 <code>0</code>。速度归零后，OpenVDB 树会在后续节点中将其作为背景节点删掉。
</content>
</page>
