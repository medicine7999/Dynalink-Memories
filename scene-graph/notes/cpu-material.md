# 为什么复杂材质还得回 CPU
<!-- refs: 1 -->

你在 ocean材质编译 页留的评论就是这页的结论："复杂材质的编译和计算还得靠 CPU。"老的 Ocean Surface 是 VEX 材质，着色时现场读波谱、算置换、查泡沫粒子，Karma XPU 不执行 VEX 材质，所以只有两条路：把这段计算挪到渲染之前烘焙成贴图，或者换成渲染器自己会算的 Houdini Procedural: Ocean。

> 【按建议先定】Gas Dynamics 那 4 篇渲染页是否接收、放在哪；这里先按建议接收，ocean材质编译单独成这一篇短页，你要改就说。

这是 [材质在算什么](material-integral.md) 里"描述与计算"那条线的一个实例：材质本该只是交给 Hydra 的参数，但老 Ocean 材质里夹带了一整段波谱求值的计算，这段计算归渲染器执行，而 XPU 执行不了它。CPU 和 GPU 在杂乱材质上各自便宜在哪，见 Computing Language 的 CPU 渲染器页。

新老流程本质上一样：都是在渲染时、每一帧对海面 mesh 做置换。区别只是新流程把"烘焙置换图"这一步挪进了渲染器里现算。

## XPU 为什么读不了老 Ocean 材质

老的 Ocean Surface 是 VEX 材质，着色时实时读取波谱、计算置换，还会去查找泡沫粒子。Karma XPU 只支持 USD Preview Surface、MaterialX 和 Karma 专用节点，VEX 材质一律不支持。所以思路是把 VEX 在着色时做的计算提前算好，材质换成 XPU 能读的 MaterialX。

| 老 Ocean Surface 的部分 | 作用 | XPU 下怎么处理 |
| --- | --- | --- |
| Displacement 置换 | 读波谱，算出海浪形状 | 烘焙成贴图序列 |
| Waves 海浪 | 漫反射、反射、折射、衰减 | MaterialX Standard Surface 重做 |
| Whitecaps 白浪 | 由 cusp（浪尖尖锐度）决定 | cusp 一起烘焙进贴图通道 |
| Foam 泡沫 | 着色时查找泡沫粒子 | 单独处理 |
| 水下体积 | 官方建议配 Uniform Volume，负责衰减和散射 | 换成 XPU 支持的体积材质 |

## 老流程：烘焙置换，再在合成里拼

你原来记的做法："ocean 材质是没办法用 xpu 渲染的，这个也是这些镜头最头疼的地方。方法有些考验合成。海水的折射和反射是两种材质分开处理渲染的，最后在合成中在需要的地方添加折射。"

1. 海水反射用 MaterialX 的 standard 材质，置换图要用海洋工具提前 bake 成序列（SideFX 官方视频讲过怎么 bake，原页有链接）。
2. 置换图的红绿蓝顺序要调整，要不然置换出来的效果不对（浪的方向不对），这一步在材质里处理。
3. 折射用 pyro preview 材质单独渲染，渲的是水下的透光和深度衰减，不是泡沫粒子。
4. 反射、折射两层在合成里叠加；渲反射时带一个 position 层（P），在合成里控制折射出现的区域。

这套是 Houdini 19.5 加 XPU 时代的做法。烘焙这一步在做什么：波谱是生成海浪的参数（一堆不同频率的波叠加），烘焙就是把每一帧的计算结果存成贴图。Ocean Evaluate SOP 打开 UV Attribute，给 mesh 加采样用的 uv；在 Export to Texture 页设 Channels（置换和 cusp 存进哪些通道）、Raster Depth（16 位浮点就够）、Bake All Displacements to One Layer（把所有层、遮罩、噪波合成一张贴图）；按帧范围输出贴图序列；MaterialX 材质里按 uv 读贴图接到置换上，cusp 通道当白浪遮罩。

你的类比："贴图像录好的视频，分辨率和帧数都固定；波谱像公式，代入时间就能算出任意一帧。"烘焙就是把公式提前播成视频，换来 XPU 能读，代价是分辨率和帧数被钉死。

## 新流程：Houdini Procedural: Ocean（Houdini 20 起）

不再烘焙贴图，只缓存两样：波谱模板 bgeo.sc（一帧就够）和泡沫粒子序列（要完整帧数）。渲染时由程序化节点现算置换，支持 Karma CPU、XPU 和第三方渲染器。内置三个材质：Surface（海面）、Interior（水下体积）、Proxy（视口显示），Surface 默认是 MaterialX。老 VEX Ocean 材质在 XPU 下依然不能用。

用 USD 来看两条流程的差别：

|  | 老流程 | 新流程 |
| --- | --- | --- |
| 几何 prim | 2 个：海面 mesh + 水下体积 | 2 个：海面 + 水下均匀体积 |
| 材质 prim | Standard Surface、Pyro Preview | Surface、Interior、Proxy |
| 置换数据来源 | 逐帧贴图（材质里读） | 程序化 prim 引用的波谱文件 |
| 渲染方式 | 两层分开渲，合成里叠 | 两个 prim 一起渲 |
| 海面附带的 primvar | cusp 来自贴图通道 | cusp、foam 渲染时生成 |

注意新流程的海面在渲染时才细分、置换出来，所以 Scene Graph 里看到的层级和最终渲染的几何不完全对应。

## 渲染时置换具体做什么

```txt
dice(mesh, camera, dicing_quality)      # 按相机细分低精度 mesh：近处密、远处稀
for 每个新点:
    offset = spectrum(t).eval(uv)       # 按当前时间的波谱单独算 XYZ 偏移
    position += offset                  # 不只是上下起伏，浪尖会被挤尖
    cusp, foam = ...                    # 同时生成 primvar，给材质画白浪和泡沫
```

（上面的流水线写法是按原页三步改写的。）（补写）细分出来的新点本来没有浪的信息，每个点都按当前时间的波谱单独算偏移，大浪和小波都来自同一个波谱。

cusp 的来历：对水平置换求偏导得到 2×2 的局部拉伸矩阵 J（原文写作雅可比矩阵）。det J ≈ 1 是没有变形，det J < 1 是被挤压（接近浪尖），det J < 0 是水面翻折。Houdini 里 cusp 低于 0 表示被拉开、大于 1 表示翻折，和 cusp ≈ 1 − det J 吻合，但具体公式文档没写，属于推断。局部拉伸矩阵怎么从频谱算出来，见 Gas Dynamics 的海面求值页。

## 为什么不直接输入高精度 mesh

可以直接用。默认用渲染时置换，主要是为了大场景、长镜头。数据量：4096×4096 的 mesh 约 1680 万点，每帧约 700 MB，240 帧上百 GB（粗略估算）。精度分配：渲染时置换按相机自动分配密度。加载：Solaris 视口和 USD 场景更轻。所以小范围、短镜头直接缓存高精度 mesh 更简单；大海面、能看到地平线、长镜头时渲染时置换更划算。

原页参考了 SideFX 文档的 Houdini Procedural: Ocean（Solaris 与 20.5 的 LOP 节点页）、Karma XPU、Ocean Surface 材质、Ocean Evaluate SOP，以及一篇 Karma XPU and Guided Oceans in Houdini 20 的文章。

> 原笔记：ocean材质编译
