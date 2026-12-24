<!-- notion-backup | exported 2026-12-22T21:52:10Z | id 40e3d28547268005bc9af7060e1ae0df -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40e3d28547268005bc9af7060e1ae0df as of 2026-11-07T17:11:06.513Z:
<page url="https://app.notion.com/p/40e3d28547268005bc9af7060e1ae0df">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/40e3d28547268005bc9af7060e1ae0df","分类":"HDK与VEX","名称":"COP terrian性能实测"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
✅ COP 已有

| 节点 | 备注 |
| --- | --- |
| HeightField | 本质是预配置的 Layer COP |
| HeightField Noise |  |
| HeightField Erode | 参数与 SOP 3.0 版几乎逐条对应 |
| HeightField Slump |  |
| HeightField Strata | COP 独占 |
| HeightField Terrace | 输出多出 mesa / cliffs 两个 mask |
| HeightField Clip |  |
| HeightField Mask by Feature |  |
| HeightField Project |  |
| HeightField Transform 2D / 3D | SOP 只有一个 Transform |
| HeightField Visualize |  |
| HeightField Blur |  |
| HeightField to Mono / Mono to HeightField | COP 独占，类型互转 |
| HeightField to Geometry | COP 独占，回 SOP 的桥 |
| Height to Shadow | COP 独占 |
| Terrain Cobblestone / Sandy Rocks (recipes) | COP 独占，官方明说 SOP 无对应物 |

🔄 被通用节点接管

| SOP 节点 | COP 替代 |
| --- | --- |
| HeightField Layer（合成） | <code>Blend</code> COP |
| HeightField Blur / Distort by Noise | 通用噪声 + Blur / Displace |
| HeightField Remap | <code>Ramp</code> / <code>Color Correct</code> |
| HeightField Resample | 分辨率类 COP |
| HeightField File / Output | 通用图像 IO |
| HeightField Paint / Draw Mask | <b><code>Paint 3D</code></b><b> COP</b>（比 SOP 版强得多） |
| HeightField Pattern / Patch | 通用图案 COP |
| HeightField Mask by Geometry | <code>SOP Import</code> / <code>Project</code> |
| HeightField Layer Clear / Properties | 通用图层操作 |

地形图本质就是一张2.5D图，每个位置一个高度值，很多operator根据高度值计算，比如降雨落下来，沿坡度往低处流，沿途剥蚀基岩、携带 sediment、容量超了就沉积。

cop的terrian如果用CPU编译的化，速度会不会比SOP层级的terrian节点要慢？不会

可是opencl不是要编译吗？要编译，但这只是<b>一次性开销</b>，不影响每次 cook 的速度。

<p>
 某个 kernel 第一次在某个设备上用到时，驱动或运行时会把 OpenCL C 现场编译成该设备的机器码，CPU 和 GPU 都一样。CPU 上通常由 LLVM 那类后端把它编成多线程加 SIMD 的代码。
</p>

<b>之后不会重复编译：</b> 同一个 session 里编译结果会被缓存，后面拖参数、换帧都直接调用编好的版本。GPU 驱动通常还会把编译结果缓存到磁盘，下次打开会更快。

<b>会触发重新编译的情况：</b> kernel 代码改了，或者某个参数被做成了编译期常量（<code>#define</code> 或 option 开关），切换它时会生成一个新版本，第一次切换会稍微顿一下。普通的数值参数不会触发。

<b>SOP 那边其实也一样，</b> VEX 也要编译（wrangle 改代码时那一下停顿就是在编译），HeightField Erode 也是 OpenCL，同样要编译。

<b>底层基本是同一套东西。</b> Copernicus 的节点几乎全是 OpenCL kernel，在 CPU 上跑时用的是 CPU 的 OpenCL 运行时，会多线程加 SIMD。SOP 那边最重的 HeightField Erode 本身也是 OpenCL，切到 CPU 设备后跑的是类似的代码。所以侵蚀这类迭代计算，两边在 CPU 上差不多。

<b>COP 的额外开销更小。</b> 它的数据就是 2D 图层，节点之间传递很轻。SOP heightfield 是 volume 原语，每个节点都要走 SOP 的 cook、拷贝几何体和 mask/layer 管理。所以噪声、mask、remap 这类简单链条，COP 在 CPU 上甚至可能更快。

<b>COP 在 GPU 上的最大优势在 CPU 上就没了。</b> 在 GPU 上，COP 的数据可以一直留在显存里，节点之间不来回拷贝，这是它比 SOP 快一大截的主要原因。换成 CPU 后这个优势消失，只剩下"算法本身的速度"在比较。

<b>可能更慢的情况：</b> 有些 COP 节点是按 GPU 思路写的，比如多 pass、大半径的 blur 或 distance 类操作。GPU 上这样很划算，CPU 上就显得笨重。

这次把地形相关的节点尽量都测一遍：SOP 和 COP 两边、CPU 和 GPU 两种设备，每个节点分别记录冷启动（含编译）、磁盘缓存命中和热 cook 三种时间。

2048² 高度场，侵蚀类节点 20 步，SOP 19 个节点、COP 20 个节点。设备分 GPU 和 CPU，每种都先用全冷缓存跑一个进程，再复用磁盘缓存跑一个进程，总共 4 个独立进程。CPU 那两轮会比较久，预计十几分钟，跑完我整理成表发给你。

<b>一、热 cook 耗时（单位 ms，已排除编译时间）</b>

| 功能 | SOP·CPU | COP·CPU | SOP·GPU | COP·GPU |
| --- | --- | --- | --- | --- |
| 噪声 | 391 | 125 | 390 | 3 |
| 侵蚀 | 15938 | 14952 | 1548 | 2060 |
| 坍塌 slump | 300 | 1572 | 79 | 80 |
| 梯田 | 177 | 45 | 174 | 5 |
| 裁切 clip | 31 | 4 | 31 | 0.7 |
| 模糊 | 27 | 34 | 27 | 0.9 |
| 重采样 2x | 177 | 24 | 174 | 0.6 |
| 坡度遮罩 | 61 | 2161 | 57 | 51 |
| AO | 4988 | 7347 | 117 | 135 |
| 阴影 | 1319 | 475 | 23 | 9 |
| 重映射 | 8.5 | 1.2 | 8.2 | 0.1 |
| 投影 | 25 | 80 | 26 | 73 |

两边互转很便宜：COP→几何体和 SOP→COP 都只要 2 到 5 ms。

<b>二、编译开销（每个节点首次 cook 比热 cook 多出的时间，全部节点合计）</b>

|  | 无缓存（第一次用） | 有磁盘缓存 |
| --- | --- | --- |
| SOP·GPU | 8.7 s | 1.3 s |
| SOP·CPU | 5.7 s | 1.2 s |
| COP·GPU | 6.6 s | 0.44 s |
| COP·CPU | 4.4 s | 0.51 s |

另外，OpenCL 启动本身要 1.7 到 1.9 秒，有缓存后降到 0.2 秒。单个节点里开销最大的是：SOP 侵蚀在 GPU 上首次 cook 多出 5.6 秒，COP 侵蚀多出 2.9 秒，COP strata 多出 1.15 秒；有缓存后这些都只剩几十毫秒。SOP 有缓存后仍剩约 1.2 秒，CPU 和 GPU 一样多，所以这部分不是编译，而是 HDA 加载等首次初始化。

<b>结论</b>

1. <b>回答你最初的问题：</b> COP 在 CPU 上整体不比 SOP 慢。COP 这组合计 27 秒，SOP 这组合计 45 秒，不过两组包含的节点不完全相同，合计只能作参考。逐个节点来看：
   - COP 更快：噪声、梯田、裁切、重采样、阴影。
   - COP 更慢：坡度遮罩（慢 35 倍）、坍塌、AO、投影。
   - 打平：侵蚀。
2. <b>很多 SOP 高度场节点根本不走 OpenCL。</b> 噪声、梯田、模糊、重采样、重映射、投影、散布在 CPU 和 GPU 上耗时完全一样，切换设备对它们没有影响。只有侵蚀系列、AO、阴影、凹度、流场、坍塌受设备影响。
3. <b>COP 真正的优势在 GPU 上的轻量节点。</b> 它们都在 1 ms 以下，所以拖参数是实时的。重计算的节点（侵蚀、AO、坡度遮罩）在 GPU 上和 SOP 差不多，侵蚀反而是 SOP 略快。
4. <b>"预编译"的作用：</b> 只有第一次使用时要付几秒的编译代价，之后<b>磁盘缓存能消掉约 90%。</b>缓存在三个地方：<code>%TEMP%\houdini_temp</code> 下的 <code>OCL_CodeCache</code> 和 <code>VEX_CodeCache</code>，以及 NVIDIA 的 <code>ComputeCache</code>。升级 Houdini 或显卡驱动、或者用清理工具清了 Temp 目录之后，会重新编译一次。

<b>注意几点：</b>

- 坍塌、AO、扭曲、凹度和曲率这几组，SOP 和 COP 的参数或算法并不等价，横向比较只能看量级。最可靠的是"同一个节点 CPU 对 GPU"和"无缓存对有缓存"这两类对比。
- SOP 的 xform 只改变换信息，不重采样，所以几乎是 0 ms。
</content>
</page>
