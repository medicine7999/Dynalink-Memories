<!-- notion-backup | exported 2026-12-23T01:38:27Z | id 40c3d285472680fdbd8ddc563965a01d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40c3d285472680fdbd8ddc563965a01d as of 2026-11-02T19:12:59.463Z:
<page url="https://app.notion.com/p/40c3d285472680fdbd8ddc563965a01d">
<page-discussions discussion-count="1" url="pageDiscussions://40c3d285-4726-80fd-bd8d-dc563965a01d">
<example-discussions>
<discussion id="discussion://40c3d285-4726-80fd-bd8d-dc563965a01d/40c3d285-4726-80fd-bd8d-dc563965a01d/e973d285-4726-820c-90dc-037137ea0209" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40c3d285-4726-807d-ba6a-001d01bb0ee4" url="https://app.notion.com/p/40c3d285472680fdbd8ddc563965a01d?d=e973d2854726820c90dc037137ea0209&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-02T19:13:44.408Z">本质上是<b>同一个东西，用在不同的地方</b>：<br />• <b>Attribute Wrangle</b>：SOP 节点，对一份 SOP 几何跑一遍 VEX。<br />• <b>Geometry Wrangle</b>：DOP 节点，对<b>模拟对象身上的几何</b>跑 VEX。这份几何就是 DOP object 里名为 <code>Geometry</code> 的那块数据，可以在 Data Name 参数里改。<br />两者的 VEX 写法几乎一样，<code>@P</code>、<code>@v</code>、<code>i@id</code> 等照常使用，底层都是 CVEX。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/40c3d285472680fdbd8ddc563965a01d","分类":"硬件","名称":"context和kernel"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
GPU 的 context是一个容器，里面装着设备、显存分配、编译好的 kernel 和命令队列。

buffer 属于某个 context，换一个 context 就不认识它。

所以要先建 context，再在里面创建其他东西。

也就是context这个概念包含了kernel，kernel专门负责写函数

<b>Context 容器内部</b>包含了你提到的所有核心组件：

- <b>设备绑定 (Device)</b>：连接物理 GPU。
- <b>显存分配 (Buffer)</b>、<b>编译好的 Kernel（内核函数）和命令队列（Command Queue / Stream）</b>。
- 图中展示了它们之间的协作关系（命令队列调度执行、Kernel 绑定 Buffer 并对其进行读写）。

<image source="../assets/40c3d285472680fdbd8ddc563965a01d/Gemini_Generated_Image_t25nv9t25nv9t25n.jpg" />

你对 GPU Context（上下文）和 Kernel（内核函数）的基本层级关系理解是准确的。在 GPU 编程模型（如 CUDA、OpenCL、OpenGL/Vulkan）中，Context 是管理所有运行时状态和资源的顶层逻辑实体，而 Kernel 是被加载到该 Context 中并受其管理的资源之一。

以下是对这两个概念及其关系的精确拆解：

### 1. Context 的核心作用：资源隔离与状态管理

GPU 硬件本身可以被多个进程或线程同时访问。为了防止不同任务之间的资源冲突，驱动程序引入了 Context。

- <b>地址空间隔离</b>：每个 Context 拥有独立的虚拟内存地址空间。Context A 中分配的显存（Buffer/Device Memory）指针，在 Context B 中是无效的（除非显式使用跨上下文共享机制，如 CUDA IPC 或 OpenGL 共享上下文）。
- <b>生命周期绑定</b>：当一个 Context 被销毁时，隶属于它的所有显存、命令队列（Command Queue / CUDA Stream）、事件（Event）以及已加载的模块（Module / Program）都会被驱动程序自动回收。

### 2. Kernel 的本质与所处位置

你提到“kernel 专门负责写函数”，在概念上需要进一步区分<b>源代码阶段</b>和<b>运行时阶段</b>：

1. <b>代码阶段</b>：开发者编写的是运行在 GPU 上的并行函数代码（如 CUDA 中的 <code>__global__</code> 函数，或 OpenCL 中的 <code>__kernel</code> 函数）。
2. <b>编译阶段</b>：这些代码被编译器编译成中间代码（如 PTX、SPIR-V）或直接编译成特定 GPU 架构的机器码（如 SASS）。
3. <b>运行时阶段（进入 Context）</b>：程序在主机端（CPU）创建 Context 后，会将编译好的二进制代码加载到该 Context 中（在 OpenCL 中称为创建 <code>cl_program</code> 和 <code>cl_kernel</code> 对象；在 CUDA Driver API 中称为 <code>cuModuleLoad</code> 和 <code>cuModuleGetFunction</code>）。此时，Kernel 成为了该 Context 内部管理的一个可执行对象。

### 3. 标准执行流程（以 OpenCL / CUDA 底层逻辑为例）

你总结的“先建 Context，再创建其他东西”完全符合底层的实际调用顺序：

1. <b>获取设备（Device）</b>：查询物理 GPU 硬件。
2. <b>创建上下文（Context）</b>：在目标设备上初始化独立的运行环境。
3. <b>创建队列（Command Queue / Stream）</b>：在 Context 内创建用于向 GPU 发送指令的通道。
4. <b>分配内存（Buffer）</b>：在 Context 的虚拟地址空间内申请显存，并将数据从主机内存复制到显存。
5. <b>加载与构建 Kernel</b>：将函数代码编译并绑定到当前 Context，生成可调用的 Kernel 对象。
6. <b>设置参数并入队执行</b>：将同一 Context 下的 Buffer 绑定为 Kernel 的参数，通过命令队列向 GPU 发送执行 Kernel 的指令。

### 4. 不同 API 中的表现差异

- <b>OpenCL</b>：严格遵循上述显式流程，开发者必须手动调用 <code>clCreateContext</code>，并在后续所有 API（如 <code>clCreateBuffer</code>、<code>clCreateKernel</code>）中传入该 Context 的句柄。
- <b>CUDA</b>：
  - <b>Driver API</b>（底层）：与 OpenCL 类似，需要显式调用 <code>cuCtxCreate</code> 管理上下文。
  - <b>Runtime API</b>（常用）：隐藏了 Context 的概念。当你第一次调用 <code>cudaMalloc</code> 或启动 <code>kernel<<<...>>></code> 时，CUDA Runtime 会自动在后台为当前设备创建并绑定一个默认的主上下文（Primary Context），因此开发者在写常规 CUDA 代码时感觉不到 Context 的存在，但底层逻辑完全一致。
- <b>OpenGL</b>：Context 不仅包含 Buffer 和 Shader（对应计算中的 Kernel），还包含大量的图形渲染管线状态（如混合模式、深度测试状态、绑定的纹理单元等）。切换 Context 的开销通常比单纯的计算 API 更大。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://40c3d285-4726-80fd-bd8d-dc563965a01d/40c3d285-4726-80fd-bd8d-dc563965a01d/e973d285-4726-820c-90dc-037137ea0209" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40c3d285-4726-807d-ba6a-001d01bb0ee4" url="https://app.notion.com/p/40c3d285472680fdbd8ddc563965a01d?d=e973d2854726820c90dc037137ea0209&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-02T19:13:44.408Z" by-you="true">本质上是<b>同一个东西，用在不同的地方</b>：<br />• <b>Attribute Wrangle</b>：SOP 节点，对一份 SOP 几何跑一遍 VEX。<br />• <b>Geometry Wrangle</b>：DOP 节点，对<b>模拟对象身上的几何</b>跑 VEX。这份几何就是 DOP object 里名为 <code>Geometry</code> 的那块数据，可以在 Data Name 参数里改。<br />两者的 VEX 写法几乎一样，<code>@P</code>、<code>@v</code>、<code>i@id</code> 等照常使用，底层都是 CVEX。</comment>
</discussion>
</discussions>
