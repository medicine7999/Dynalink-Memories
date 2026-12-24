<!-- notion-backup | exported 2026-12-23T01:38:18Z | id 4013d2854726817c9860c7c74bb940d2 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2 as of 2026-11-03T21:06:00.006Z:
<page url="https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2","分类":"原理","名称":"SPGrid与openVDB","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在 Houdini没有任何模块使用 SPGrid。

SideFX 是 OpenVDB 开源生态的主要推动者。在 Houdini 的架构设计中，CPU 端的稀疏场统一采用 OpenVDB，GPU 端的稀疏场统一采用 NanoVDB。无论是 Pyro（烟火）、FLIP（流体）、MPM（物质点法），还是 Karma 渲染器与 HDK（Houdini Development Kit）底层 API，均围绕 VDB 规范搭建。

SPGrid 的运行前提是向操作系统内核申请极大的连续虚拟地址空间（利用 Linux <code>mmap</code> / Windows <code>VirtualAlloc</code> 进行 4KB 物理页动态 Commit）。这种依赖系统内核特性的机制与 Houdini 跨平台（Linux、Windows、macOS）的内存管理模型，以及异构计算（GPU 显存与 CPU 内存间的高效同步）在设计理念上存在冲突。

SPGrid（Set and Page-based Grid）在架构设计上高度契合并极度依赖 AVX-512 等宽向量指令集。其核心内存排布与数据对齐方式在最初设计时，即直接以 SIMD 吞吐量和硬件缓存行利用率为目标。

SPGrid 契合 AVX-512 的核心机制

- <b>规整的分块数据布局（Page Layout 与 Array of Structures of Arrays, AoSoA）：</b>
  - SPGrid 将 3D 空间划分为固定尺寸的规整数据块（通常为 $4 \times 4 \times 4$ 或 $4 \times 4 \times 8$ 的体素块，对应一个 4KB 物理内存页）。
  - 这种固定尺寸的局部立方体在内存中是完全连续对齐的，非常适合以 16 个浮点数（512 位）为步长直接进行对齐加载（Aligned Vector Load，如 <code>_mm512_load_ps</code>），不需要运行时进行额外的 Gather/Scatter 重排。
- <b>高效模板计算（Stencil Kernel 并行化）：</b>
  - 在 PDE（偏微分方程）求解（如拉普拉斯算子、散度、梯度计算）中，SPGrid 利用紧凑且已知的内存偏移量计算邻域体素。
  - 连续的 16 路 Float32 向量可以直接执行统一的 FMA（乘加）计算，消除控制流分叉并最大化 AVX-512 FPU 的吞吐量。
- <b>位掩码（Bitmask）与硬件 Opmask 完美映射：</b>
  - SPGrid 使用紧凑的位图（Bitmask）来标记激活的体素与拓扑边界。
  - AVX-512 引入了专用的硬件 Opmask 寄存器（<code>k0</code>–<code>k7</code>），可以直接将 SPGrid 的激活位图加载到掩码寄存器中，在向量化计算时直接实现谓词执行（Predication），避免无效计算或分支跳转开销。

SPGrid 与 OpenVDB 对比

| <b>特性</b> | <b>SPGrid</b> | <b>OpenVDB</b> |
| --- | --- | --- |
| <b>底层数据结构</b> | 稀疏虚拟内存映射 + 紧凑物理页（Page-based） | 动态深度 B+ 树（Tree-based） |
| <b>AVX-512 向量化效率</b> | <b>极高</b>（连续数组内存、固定步长对齐） | <b>一般</b>（需沿树节点解引用指针，存在间接寻址） |
| <b>内存依赖</b> | 强依赖 OS 虚拟内存分页（<code>mmap</code> / <code>VirtualAlloc</code>） | 自主管理内存分配（跨平台与异构兼容性好） |
| <b>主攻场景</b> | 高性能科学计算、高密度网格 PDE 求解 | 动态拓扑变形、通用 DCC 资产交换与跨平台渲染 |

SPGrid 本质上是通过操作系统虚拟内存映射换取了“近乎致密数组”的内存局部性，因此能够完全吃满 AVX-512 的 512 位带宽；而 OpenVDB 优先考虑了跨平台移植性与动态稀疏拓扑的灵活更新，因而在纯向量化计算密度上低于 SPGrid。

## 术语约定

| 层级 | 推荐术语 | 常用说法 | 用法规则 |
| --- | --- | --- | --- |
| <b>工程实现层</b> | <b>SPGrid / OpenVDB 等稀疏网格结构</b> | 稀疏体素、Paged Sparse Grid | 通通归为“<b>网格数据结构</b>”，只谈存储与访问，不要放到“微分/差分”那一层里 |
</content>
</page>
