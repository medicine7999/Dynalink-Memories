<!-- notion-backup | exported 2026-12-22T21:51:10Z | id 9663d285472683a7831181f6944bf8ee -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/9663d285472683a7831181f6944bf8ee as of 2026-11-17T16:25:16.980Z:
<page url="https://app.notion.com/p/9663d285472683a7831181f6944bf8ee">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/9663d285472683a7831181f6944bf8ee","主题分组":"模拟案例与应用","分类":"约束","名称":"PhysX 5 GPU 开源架构与 Warp 负载均衡机制","求解器":"通用"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 笔记定位

本笔记聚焦 PhysX GPU 的开源架构、CUDA 硬件语义、刚体破碎场景中的 Warp 负载均衡，以及 Direct GPU API 的显存内交互机制。

> 版本与证据边界：以下技术细节按提供的材料整理，尚未逐项对照特定 PhysX 版本的源码或官方文档。开源时间、模块路径、几何上限、CPU 回退范围与 API 能力都可能随版本、平台和配置变化；用于工程决策前应核实。

## 一、PhysX GPU 开源核心模块

材料将 2025 年 4 月开放的 PhysXGpu 描述为 BSD-3 协议下的源码模块，并指出相关实现可从 <code>Pxg</code> 前缀目录中定位：

- <code>gpubroadphase</code>：宽相碰撞。GPU 增量式扫掠裁剪（Incremental SAP）与多层级包围盒重叠对搜索。
- <code>gpunarrowphase</code>：窄相与接触生成。凸包、三角网格、四面体网格与 SDF 的并行碰撞检测，以及接触流形（Contact Manifold / Patch）生成。
- <code>gpusolver</code>：约束求解。TGS（Temporal Gauss-Seidel）与 PGS（Projected Gauss-Seidel）刚体约束求解、动态图着色分区，以及速度/冲量积分。
- <code>gpuarticulation</code>：多体动力学。基于 Featherstone 思路的精简坐标 CUDA 求解实现。
- <code>gpudeformable</code> / <code>gpupbd</code>：柔体与粒子。材料所列包括基于 FEM 的共旋转四面体柔体，以及基于 PBD 的粒子流体、布料和充气物内核。
- 相关但独立的工具：NVIDIA Flow（稀疏体素流体）与 NVIDIA Blast（预破碎拓扑与应力图断裂）可作为相邻工具链参考；它们不应与 PhysX GPU 核心模块混为一谈。

## 二、硬件依赖与跨平台限制

- CUDA 强绑定：材料指出 GPU 代码使用 <code>.cu</code>，并依赖 NVIDIA Warp 原语（如 <code>__shfl_sync</code>、<code>__ballot_sync</code>）、CUB 与 PTX；非 NVIDIA GPU 因而不能按同一 CUDA 路径初始化和执行。
- CPU 回退边界：材料认为，部分刚体与关节求解可回退到 CPU，而 FEM 柔体、PBD 流体/布料、充气物及 SDF 等 GPU 路径可能没有等价的 CPU 实现。实际支持范围须按产品版本和具体功能确认。
- Warp 宽度假设：以 32 线程 Warp 为单位的数据布局、掩码和批次设计，会增加向其他 GPU 执行模型移植时的适配成本；但不能仅凭硬编码宽度就推断移植必然不可行。

## 三、刚体破碎场景中的 Warp 负载均衡

破碎场景的几何复杂度、空间密度和接触数差异很大，若不同工作量混在同一 Warp 中，可能产生路径发散与长尾等待。材料归纳出以下四层处理思路；其中阈值和具体内核细节需要按源码版本核实。

### 1. 窄相分流与规模裁剪（Stream Compaction & Binning）

- 按类型分流：用并行扫描/压缩（例如材料中提到的 <code>cub::DeviceScan</code>）将宽相碰撞对按几何类型和规模写入不同队列，再启动专用 Kernel，减少同一 Warp 混合不同复杂度算法的情况。
- 控制最坏工作量：材料给出的例子是凸包最多 64 个顶点、单面最多 32 个顶点；超出时采用凸分解、简化或 SDF 等替代路径。此类数字应视为待核实的版本/内核限制，而非通用 PhysX 规则。

### 2. Warp / Sub-warp 协同评估

- 改变任务映射粒度：对 <code>pcmConvexConvex</code> 等凸—凸窄相任务，不一定采用“一线程处理一碰撞对”；可由一个 Warp（32 线程）或 Sub-warp（如 8/16 线程）协作处理一个碰撞对。
- 让并行落到几何内部：线程分担顶点、面法线、分离轴测试（SAT）或多边形裁剪，再通过 Warp 原语规约合并结果。目标是减少碰撞对间的分支差异，让同组线程执行更相似的工作。

### 3. 接触点规约：摩擦块（Friction Patch）

将同一碰撞对中法线相近的原始接触点合并成容量受控的 Contact Patch。材料给出的例子是最多以 4 个锚点构建摩擦块；固定数据宽度有利于后续约束打包，但容量与具体表示仍需核对实现。

### 4. 求解器分区与批次布局

- 图着色分区：把刚体视为顶点、约束视为边；同一分区中互不共享动态刚体的约束可并行处理，降低写冲突。
- 静态体解耦：若地面等静态刚体不参与动态冲突限制，多个约束可同时连接静态体，避免密集堆叠被切成过多极小分区。
- 高连接度动态节点：单个动态刚体若接触大量碎片，标准着色可能产生大量串行分区。可研究分批限制节点关联度，或将冲量写入临时累加缓冲并在阶段边界规约；这些是可行的设计方向，不能未经源码验证就视为 PhysX 的既定实现。
- 约束批次与数据布局：将互不冲突的约束按 Warp 宽度打包，并以 SoA/AoSoA 等布局组织雅可比、质量和速度数据，以改善 SIMT 执行和合并访存。材料所述“32 个约束对应一个 Warp”应按实际批次格式确认。

## 四、Direct GPU API：显存内闭环

材料把 <code>PxDirectGPUAPI</code> 描述为减少 CPU/GPU 往返的一种接口路径：在特定条件下，开发者可访问 PhysX GPU 侧数据，并通过自定义 CUDA Kernel 读取或处理模拟状态，减少经主存同步的成本。

工程价值：当冲量读取、刚体状态修改或自定义断裂逻辑能留在 GPU 侧时，可减少 PCIe 往返与同步开销，并有机会把模拟结果直接交给渲染侧缓冲。

核验重点：设备指针的有效期、可访问数据范围、同步/所有权规则、支持的写操作，以及与 Vulkan/DX12 资源互操作的条件，都必须以相应版本 API 文档为准；不能将“可访问 GPU 数据”泛化成任意修改 PhysX 内部状态。

## 相关笔记

- <mention url="https://app.notion.com/p/40e3d285472680d69183cc192a650547">bullet GPU化</mention>：约束图着色、GPU 负载规整与并行求解代价。
- <mention url="https://app.notion.com/p/41b3d28547268146974ffd21143408df">即时回写 vs 冻结旧态：约束迭代的两种写回时机</mention>：Gauss–Seidel、Jacobi 与分批即时回写的差别。
</content>
</page>
