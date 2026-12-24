<!-- notion-backup | exported 2026-12-22T21:52:00Z | id 4013d2854726815b8ae6f21963ab3884 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726815b8ae6f21963ab3884 as of 2026-11-04T21:33:39.354Z:
<page url="https://app.notion.com/p/4013d2854726815b8ae6f21963ab3884">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d2854726815b8ae6f21963ab3884","分类":"硬件","名称":"<b>Streaming Multiprocessor</b>"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>Streaming Multiprocessor</b> 的本质，就是把 <b>控制电路（调度器）</b>、<b>计算电路（流处理器）</b> 和 <b>存储电路（寄存器等）</b> 封装在一起的完整物理计算单元。

### SM 内部的核心三大件

<b>1. 控制单元：Warp 调度器（Warp Scheduler）</b>

- <b>作用</b>：扮演“调度员”角色。负责监控哪些 Warp（32 个线程的集合）的数据已经准备好，并在每个时钟周期把指令派发给计算单元。

<b>2. 计算单元：流处理器（CUDA Core）+ 矩阵/光追单元</b>

- <b>作用</b>：负责干活的“算工”。
  - <b>流处理器（CUDA Core / SP）</b>：负责基础的 FP32 浮点数和 INT32 整数运算（一个 SM 内通常有 128 个）。
  - <b>Tensor Core</b>：负责矩阵乘加运算（一个 SM 内通常有 4 个）。
  - <b>RT Core</b>：负责光线追踪求交运算。

<b>3. 存储单元：寄存器文件（Register File）+ 共享内存（Shared Memory）</b>

- <b>作用</b>：数据的“高速暂存区”。
  - <b>寄存器（Register）</b>：离计算单元最近、速度最快的存储，用来给每个线程存放计算中的临时变量（你说的“自存器”即寄存器 Register）。
  - <b>共享内存（Shared Memory / L1 Cache）</b>：同一个 SM 内部所有线程可以共同读写的片上高速缓存。

### 结构汇总

可以将 SM 的硬件构成用一个简单的逻辑结构表示：

SM=控制Warp 调度器+计算(流处理器 + Tensor Core)+存储(寄存器文件 + Shared Memory)

GPU 芯片就是通过把几十甚至上百个这样的 SM 拼接到同一块硅片上，再连接全局显存（VRAM），从而构建出海量的并行算力。
</content>
</page>
