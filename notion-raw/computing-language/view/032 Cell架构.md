<!-- notion-backup | exported 2026-12-23T01:37:37Z | id 40c3d28547268060984cc96fb9cb2a71 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40c3d28547268060984cc96fb9cb2a71 as of 2026-11-02T19:51:07.984Z:
<page url="https://app.notion.com/p/40c3d28547268060984cc96fb9cb2a71">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/40c3d28547268060984cc96fb9cb2a71","分类":"硬件","名称":"Cell架构"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
它对硬件趋势的判断（内存墙、吞吐计算、显式数据管理）基本是对的，问题出在让人写程序这一层。

Cell 像一个过早把底层细节暴露给程序员的 GPU 原型。

<p>
它的思维方式：<b>先想数据怎么排、怎么流，再想算法。</b> 
</p>

核心思想：<b>把猜你要什么数据的硬件全砍掉，换成更多计算单元，把数据搬运交给程序员。</b>

传统 CPU 大量晶体管花在缓存、分支预测、乱序执行上，目的是隐藏内存延迟。Cell 认为这些开销太大，干脆让 SPE 只有一块确定性的小内存。程序员显式写 DMA，用双缓冲做“算这块的同时搬下一块”。只要数据流规整，SPE 的利用率可以非常高。

这个判断本身是对的，计算便宜，搬数据才贵，今天所有高性能硬件设计都建立在这个前提上。

- <b>1 个 PPE</b>：PowerPC 核，顺序执行，2 路 SMT。性能不强，主要负责调度和跑操作系统。
- <b>8 个 SPE</b>：真正干活的部分。PS3 里有 1 个为提高良率被屏蔽，1 个留给系统，游戏实际能用 6 个。
- 每个 SPE 有 128 位 SIMD 单元、128 个 128 位寄存器、<b>256KB 本地存储（Local Store），没有缓存</b>。访问主存只能靠 DMA，由程序员自己发起。
- 各单元之间用环形总线 EIB 连接。
- 3.2GHz 下单精度峰值约 200 GFLOPS，在 2006 年非常夸张。

<p />

<b>显式内存层级</b>：Local Store 本质上就是后来 GPU 的 shared memory / OpenCL 的 <code>__local</code>。你在 Houdini OpenCL 里手动把数据搬进 local memory 再算，就是 SPE 的工作方式。

<b>吞吐优先、异构计算</b>：少量控制核加大量计算核，后来的 GPU 计算、各种 NPU/加速器都是这个路子。

<b>倒逼出数据导向设计（DOD）</b>：PS3 时代的引擎程序员被迫把数据改成 SoA、按块切分、写 job system。这套方法后来成了游戏引擎的主流，在 PS4 的 x86 上也依然有效。

<b>超算上成功了</b>：改进双精度的 PowerXCell 8i 用在 IBM Roadrunner 上，2008 年成为第一台突破 1 PFLOPS 的超级计算机。

<b>编程负担太重</b>：DMA 对齐、256KB 塞下代码加数据、手动双缓冲、PPE 和 SPE 分开编译……写一个高效 SPU 程序的成本远高于普通 CPU。PS3 早期很多跨平台游戏表现不如 Xbox 360，就是因为 SPE 基本闲着。

<b>隐藏延迟的方式不如 GPU 聪明</b>：2007 年 CUDA 出现。GPU 用海量线程切换来隐藏延迟，程序员写的是“一个线程处理一个元素”的标量代码，硬件自动调度。Cell 则要求你手动排流水线。两者算力相当时，好写的那个赢了。
</content>
</page>
