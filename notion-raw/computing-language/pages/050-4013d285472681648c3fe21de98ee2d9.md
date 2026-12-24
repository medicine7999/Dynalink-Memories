<!-- notion-backup | exported 2026-12-22T21:53:10Z | id 4013d285472681648c3fe21de98ee2d9 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681648c3fe21de98ee2d9 as of 2026-10-24T10:31:51.497Z:
<page url="https://app.notion.com/p/4013d285472681648c3fe21de98ee2d9">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681648c3fe21de98ee2d9","分类":"硬件","名称":"Tiling"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<p>
 tiled 
</p>

语义层级还是属于硬件编程的数据？

Tiling 是把数据切块以复用

Tiling 解决带宽，但只有一层尺度；要处理低频误差必须再加多尺度层次——那就是多重网格，而它底层依然跑的是 tiled kernel。

切的是数据数组

目的<b>省带宽</b>：让数据复用

<b>Tiled</b> 和 <b>分页</b> 是两个在不同领域用于解决<b>大数据量或大空间加载、渲染性能问题</b>的技术手段。它们的底层核心逻辑相似（都是“按需加载、分块管理”），但应用场景和实现方式有本质区别。

1. <b>解决痛点的底层逻辑相同</b>
   <p>
   两者的本质都是“分而治之”（Divide and Conquer）。当单次处理的数据量超过系统承载能力时，将其切割成标准化的小单元（瓦片 或 页），只处理当前用户“关注”的部分。
   </p>

- <b>空间数据库</b>：当后端存储了海量的地理空间数据（GIS）时，前端请求地图瓦片（Tiled）时，后端数据库其实是通过空间索引和<b>分页/分块查询</b>机制来高效检索出对应瓦片内的数据并返回的。

tensorcore直接将固定大小的矩阵块16×16×16作为最小计算单元。这不就是tiled的思想吗？对，但因果是反过来的：<b>16×16×16 不是 tiling 思想的实现，它是上层 tiling 的约束源。</b>

经典 tiling 是为存储层次服务的——把大矩阵切成能塞进某一级缓存的块，让数据在被换出前反复复用，参数（8×8 还是 64×256）由 cache 容量和寄存器压力决定，是连续的、可移植的、可调的。而 MMA 的 16×16×16 由<b>面积和功耗预算</b>决定：这个规模刚好能在物理上布成一个紧密耦合的数据通路，又能被一个 warp 的寄存器高效驱动。

<b>反过来它把 tiling 变难了。</b> TensorCore 让算力涨得远比带宽快，arithmetic intensity 的门槛被抬高，复用比必须更高才能喂饱那个固定形状的 MMA。于是 Hopper 之后冒出 TMA、多级异步流水、warp specialization 这一整套复杂结构——<b>全是为了伺候一个形状固定的硬件原语</b>。这是硬件固化反向塑造软件的典型。<br />

那说白了，Tensor Core 就是为了让这个大规模的这个矩阵乘更加的，就是效能更加提升了，而是可控性呢，就是可操作性的变小。<br />

核心机制是指令摊薄：一条 <code>mma</code> 编码 16×16×16 = 4096 次 FMA，取指、译码、发射的开销被 4096 次运算平摊掉。而代价就是这个块必须<b>定长</b>——你没法用固定数据通路去服务一个尺寸可变的块，那走的是 CPU 上 gather/scatter 的路子，摊薄就没了。再叠上低精度（乘数器面积随位宽平方缩）和紧耦合数据通路（操作数在 lane 间直连，不反复过通用寄存器堆），才凑出那个数量级。所以 16×16×16 不是拍脑袋划的线，它是<b>能把指令开销摊到可忽略的最小物理块</b>，是效率最优点本身。<br /><br /><br /><br />
</content>
</page>
