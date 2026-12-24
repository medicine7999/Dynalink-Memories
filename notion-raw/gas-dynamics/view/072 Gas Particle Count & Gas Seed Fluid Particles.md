<!-- notion-backup | exported 2026-12-23T06:38:20Z | id 1e53d28547268079bc16e9747ba1aad9 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d28547268079bc16e9747ba1aad9 as of 2026-10-23T15:11:02.564Z:
<page url="https://app.notion.com/p/1e53d28547268079bc16e9747ba1aad9" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性映射、变换与矩阵运算","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d28547268079bc16e9747ba1aad9","分类":"边界与碰撞约束","名称":"Gas Particle Count & <b>Gas Seed Fluid Particles</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<b>reseeding和droplet都读同一个密度场，是平行的两个用户，不是上下游关系</b>。

<b>密度场</b>：把粒子数（或质量）splat 到体素上，得到每个格子"有多满"。

<b>Pass 1：Droplet Detection（粒子视角）</b>

- 每个粒子在自己的位置<b>采样</b>密度场。
- 低于 Droplet Threshold，就标成 droplet（孤立粒子）。
- droplet 的运动更接近弹道，不再完全受压力投影约束，从而避免孤立粒子被压力场"吸回去"或抖动。

<b>Pass 2：Reseeding（体素视角）</b>

- 逐个看液体内部、表面附近（Oversampling Bandwidth）的体素，统计里面有几个粒子。
- 少于 Birth Threshold 就补粒子，多于 Death Threshold 就删粒子。
- 目标是让每个格子的粒子数维持在 oversampling 附近，防止流体内部出现空洞或粒子堆积。

<b>为什么容易误解</b>

droplet 本身就是"密度低"的结果。reseed 看到的是同一个低密度，但它的处理方式不是"给 droplet 补粒子"。droplet 所在区域一般被视为表面以外或稀疏区，reseed 不会去填它，否则飞溅的水滴会凭空长胖。

一句话记忆：<b>密度场是"尺子"，droplet 用它给粒子贴标签，reseed 用它给格子调粒子数。</b>

另外，droplet 是否计入 reseed 的计数、在表面带内怎么处理，不同 Houdini 版本的 FLIP Solver 细节可能有差异。需要的话，我可以打开 FLIP Solver 里面对应的 microsolver 帮你确认。

- <b>Reseed</b>：按体素读，直接看"这个格子里有几个粒子"，是离散计数。
- <b>Droplet</b>：按粒子读，在粒子的<b>连续位置</b>上对密度场做插值采样（通常是三线性），得到"这个粒子周围有多密"，再和阈值比较。

区别在于：

1. <b>结果挂在谁身上</b>：droplet 是粒子属性（每个粒子一个值），reseed 的判断落在体素上。
2. <b>插值 vs 计数</b>：同一个格子里的两个粒子，靠近满格子那侧的采样值高，靠近空格子那侧的低，可能一个是 droplet、一个不是。直接按体素计数做不到这种区分。
3. <b>密度场本身不一定是原始计数</b>：splat 时粒子往往按核函数分摊到周围几个体素，所以场是平滑过的，比单纯"落在哪格算哪格"更连续。

所以可以理解成：<b>先统计/splat 出体素密度，droplet 再从粒子位置去插值读它。</b>

- <b>Droplet Detection 统计的量 = 粒子局部密度（local particle density）</b>
  <p>
  → 用来判断粒子是否“脱离主体流体”。
  </p>
- <b>Reseeding 统计的量 = 每个体素内的粒子数量 / 粒子体积密度（particles-per-voxel）</b>
  <p>
  → 用来维持粒子分布的均匀性，防止空洞/过密。
  </p>
- <b>两者共用的核心算法 = 粒子 → 网格（P2G）建一个“密度场/计数场”</b>
  <p>
  但两者细节不同：Reseeding 的计数是"每个体素里落了几个点"的<b>硬计数</b>，不需要核函数；Droplet 那类"半径 h 内有多少邻居、按距离加权"的<b>核密度估计</b>（SPH-style）才需要半径邻域查询。
  </p>

  <p>
  （Droplet Detection 具体用哪个 microsolver 和数据结构，HDK 头文件里看不出来，待查。）
  </p>

Droplet 与 Reseeding 用的是同一个「局部密度估计」思想，但目的完全不同。

<b>Reseeding</b>

- 在 FLIP Solver 内部将两个底层的 microsolver  Gas Particle Count 和 Gas Seed Fluid Particles关联，并暴露常用参数。

<p>
<b>Gas Particle Count</b>

- 功能：对每个体素（voxel）内的粒子数量进行统计，并将结果存入一个标量场（field）中。
</p>

<p>
<b>Gas Seed Fluid Particles</b>

- 功能：读取"Gas Particle Count"生成的粒子数场，将其与用户设定的目标密度和阈值比较，然后在粒子稀疏的体素中创建新粒子，或在过密的体素中删除多余粒子。
- 主要参数：
  - <b>Particles Per Voxel</b>（目标粒子数/体素）
  - <b>Birth Threshold</b>（出生阈值，当前数 \< 目标 × 此值时才增粒）
  - <b>Death Threshold</b>（死亡阈值，当前数 > 目标 × 此值时才删粒）
  - <b>Seed</b>（随机种子，用于新粒子位置抖动）
  - <b>Surface Oversampling</b> / <b>Oversampling Bandwidth</b>（表面附近的超采样控制）
  - <b>Enable Narrowband</b> / <b>Narrowband Width</b>（窄带内才做增删）
  - <b>Interpolate Attributes</b>（新粒子属性插值方式）
</p>

### Narrowband 强制打开reseeding

narrowband 会计算出窄带的 field（nb\_field），然后由 gas seed particle fluid 在其中撒点。

当你启用 Narrow Band 时，reseeding 会强制保持开启，这是因为启用窄带就意味着必须重新进行粒子撒点。

### 空间哈希

空间哈希<code>Spatial Hashing</code>通常指的是在均匀网格<code>uniform grid</code>下的一种空间划分技术，其核心思想是通过将空间划分为均匀的格子，再将对象的位置映射到哈希表中的桶<code>Bucket</code>，从而实现高效的邻近查询或碰撞检测（筛选潜在碰撞对<code>Broad Phase</code>）。

#### 这两个 microsolver 实际用的结构（已对照本机 HDK 22.0.368 头文件核实）

<b>结论</b>：用的不是哈希表，而是 <b>OpenVDB 的 </b><b><code>openvdb::tools::PointIndexGrid</code></b>。原笔记里写的 <code>GU_SpatialTree</code> 在 HDK 中不存在；存在的是 <code>UT_SpatialTree</code>，但它与这两个 solver 无关。

- <code>GAS/GAS_ParticleCount.h</code>
  - <code>#include <openvdb/tools/PointIndexGrid.h></code>
  - <code>countParticlesPartial(SIM_RawField *dst, const openvdb::tools::PointIndexGrid *ptgrid, const UT_JobInfo &info)</code>
  - 多线程条件是 <code>dst->shouldMultiThread()</code>，也就是按<b>目标场</b>来切分任务
- <code>GAS/GAS_SeedFluidParticles.h</code>
  - <code>ReseedingParms</code> 里有 <code>PointIndexGrid::ConstPtr ptgrid</code> 和 <code>openvdb::math::Transform::Ptr xform</code>
  - <code>reseedParticlesPartial</code> 按 tile 并行
  - 要增删的点先写进 <code>ReseedingWrangler</code> 的 per-tile 缓冲（<code>new_points</code> / <code>del_points</code>），最后 <code>apply()</code> 一次性提交。这样线程之间不需要锁 GU\_Detail。
- 同样 include 了 PointIndexGrid 的还有：<code>GAS_ParticleToSDF</code>、<code>GAS_ParticleToField</code>、<code>GAS_ParticleSeparate</code>、<code>GAS_SeedMarkers</code>。FLIP 里"粒子 → 场"的这一族基本都走这套结构。

<b>推断</b>（头文件只有函数签名，看不到 .C 实现）：

- 计数是 <b>gather</b> 式：每个线程负责一块体素，用 ptgrid 取出落在这些体素里的点，然后计数。
- 它和 scatter 式 P2G（每个粒子往所在体素 +1）结果相同，但不需要原子加，所以更适合多线程。
- ptgrid 的 transform 应该和计数场的体素对齐，这样"落在哪个体素"就是一次 floor。

#### PointIndexGrid 的原理

- <b>结构</b>：一棵标准 VDB 树（5-4-3）。叶节点 <code>PointIndexLeafNode</code> 存一个<b>连续的点索引数组</b>，每个体素只存它在这个数组里的偏移区间。所以同一个体素里的点，在内存里是连续存放的。
- <b>不存粒子</b>：结构里只有指向外部点数组的索引，不复制粒子数据。
- <b>构建</b>：调用 <code>createPointIndexGrid(points, xform)</code>。底层是 <code>openvdb/tools/PointPartitioner.h</code>，头文件描述为 <i>"parallel radix-based sorting"</i>：把点按 8³ 的 bucket 做稳定排序，而且空间无界。
- <b>和空间哈希的关系</b>：它和 Green 2008（CUDA particles）"算 cell key → 基数排序 → cellStart / cellEnd"是同一个思路。区别只在"由格子找到粒子区间"这一步：Green 用数组或哈希表，PointIndexGrid 用 VDB 树。所以它有 VDB 的好处：稀疏、空间无界、带 accessor 缓存。

#### HDK 中几种点邻域结构对照

| 类 | 头文件 | 结构 | 备注 |
| --- | --- | --- | --- |
| <code>openvdb::tools::PointIndexGrid</code> | <code>openvdb/tools/PointIndexGrid.h</code> | VDB 树 + 排序后的点索引数组 | Particle Count / Seed Fluid Particles / Particle To SDF 等使用；Houdini 侧的构建辅助在 <code>GU/GU_VDBPointTools.h</code>（<code>GUvdbCreatePointIndexGrid</code>） |
| <code>UT_PointGrid</code> | <code>UT/UT_PointGrid.h</code> | 有界均匀网格，多线程构建，线性时间查询 | 头文件注释明确写了参考 Green, <i>Particle Simulation using CUDA</i> |
| <code>UT_HashGrid</code> | <code>UT/UT_HashGrid.h</code> | <b>真正的空间哈希</b>：格子存在哈希表里，按需创建 | <code>fullinit=true</code>：插入时把点登记到周围 27 格，查询只看 1 格；<code>false</code>：只登记 1 格，查询看 27 格。在建表成本和查询成本之间取舍 |
| <code>GU_NeighbourList</code> | <code>GU/GU_NeighbourList.h</code> | 为每个点预先建好固定半径的邻居列表 | 内部可以用 hash grid，也可以用 KD-tree（<code>GEO_PointTree</code>） |
| <code>UT_KDTree</code> / <code>GEO_PointTree</code> | <code>UT/</code>、<code>GEO/</code> | kd-tree | 适合半径不一或 k 近邻查询 |
| <code>UT_SpatialTree</code> | <code>UT/UT_SpatialTree.h</code> | 通用 N 维细分树，存带包围盒的对象 | 面向有体积的对象，不是专为点设计 |

- <code>GAS_SPH</code>、<code>GAS_ParticleForces</code>、<code>GAS_ParticleNeighbourUpdate</code>、<code>GAS_ParticleSeparate</code> 引用了 <code>UT_PointGrid</code> / <code>GU_NeighbourList</code> / <code>UT_HashGrid</code> 中的某一个。这类需要逐粒子半径邻域的 solver 走的是 UT/GU 这一套。

<image source="../assets/1e53d28547268079bc16e9747ba1aad9/image.png" />
</content>
</page>
