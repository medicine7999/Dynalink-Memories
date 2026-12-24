<!-- notion-backup | exported 2026-12-23T06:38:19Z | id 2fa3d28547268086b17cdedef430b19a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a as of 2026-11-28T21:22:26.672Z:
<page url="https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<page-discussions discussion-count="1" url="pageDiscussions://2fa3d285-4726-8086-b17c-dedef430b19a">
<example-discussions>
<discussion id="discussion://2fa3d285-4726-8086-b17c-dedef430b19a/2fa3d285-4726-8086-b17c-dedef430b19a/4263d285-4726-8044-ba14-001caacd76b8" comment-count="1" resolved="false" type="comment" context="page">
<comment id="4263d285-4726-800f-90f8-001db2181c6f" url="https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a?d=4263d28547268044ba14001caacd76b8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-28T21:10:24.220Z">复杂材质的编译和计算还得靠CPU</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a","分类":"ocean layer","名称":"ocean材质编译","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
老流程：

ocean 材质是没办法用 xpu 渲染的，这个也是这些镜头最头疼的地方。方法有些考验合成。

海水的折射和反射是两种材质分开处理渲染的，最后在合成中在需要的地方添加折射。

1. 海水反射，用的是 materialX 的 standard 材质，置换图需要使用海洋工具提前 bake 成序列，官方视频里面有说过，如何 bake。[https://www.youtube.com/watch?v=fx8Y9NwBkTI&list=PLiBvc76R-E3BHkeVp1re93cgJv\_AcrSEN&index=12](https://www.youtube.com/watch?v=fx8Y9NwBkTI&list=PLiBvc76R-E3BHkeVp1re93cgJv_AcrSEN&index=12)
2. 需要将置换图的红绿蓝顺序要调整下，要不然置换出来的效果不对，这个步骤在材质里处理。
3. 折射用 pyro preview 材质，单独渲染。

反射、折射，两者在合成中叠加起来用，在渲染反射的时候带一个 P 层，可以在合成中控制折射的区域。

---

新老流程本质上一样：都是在渲染时、每一帧对海面网格做置换。区别只是新流程把「烘焙置换图」这一步挪进了渲染器里现算。

## 问题起点：XPU 为什么读不了老 Ocean 材质

- 老的 Ocean Surface 是 VEX 材质，着色时实时读取波谱、计算置换，还会去查找泡沫粒子。
- Karma XPU 只支持 USD Preview Surface、MaterialX 和 Karma 专用节点，<b>VEX 材质一律不支持</b>。
- 所以思路是：把 VEX 在着色时做的计算提前算好（烘焙），材质换成 XPU 能读的 MaterialX。

### 老 Ocean Surface 材质的组成

| 部分 | 作用 | XPU 下怎么处理 |
| --- | --- | --- |
| Displacement 置换 | 读波谱，算出海浪形状 | 烘焙成贴图序列 |
| Waves 海浪 | 漫反射、反射、折射、衰减 | MaterialX Standard Surface 重做 |
| Whitecaps 白浪 | 由 cusp（浪尖尖锐度）决定 | cusp 一起烘焙进贴图通道 |
| Foam 泡沫 | 着色时查找泡沫粒子 | 单独处理 |
| 水下体积 | 官方建议配 Uniform Volume，负责衰减和散射 | 换成 XPU 支持的体积材质 |

## 烘焙这一步在做什么

波谱 = 生成海浪的参数（一堆不同频率的波叠加）。烘焙 = 把每一帧的计算结果存成贴图。

1. Ocean Evaluate SOP 打开 <b>UV Attribute</b>，给网格加采样用的 uv。
2. 在 <b>Export to Texture</b> 页设置：
   - <b>Channels</b>：置换和 cusp 存进哪些通道
   - <b>Raster Depth</b>：16 位浮点就够
   - <b>Bake All Displacements to One Layer</b>：把所有层、遮罩、噪波合成一张贴图
3. 按帧范围输出贴图序列。
4. MaterialX 材质里按 uv 读贴图，接到置换上；cusp 通道当白浪遮罩。

类比：贴图像录好的视频，分辨率和帧数都固定；波谱像公式，代入时间就能算出任意一帧。

## 老流程（Houdini 19.5 + XPU）

1. <b>反射层</b>：MaterialX Standard Surface + 烘焙好的置换贴图序列。
2. <b>调整 RGB 顺序</b>：烘焙贴图的通道排列和 MaterialX 置换要求的不一致，要在材质里重新排列，否则浪的方向不对。
3. <b>折射层</b>：用 Pyro Preview 体积材质单独渲染水体（水下的透光和深度衰减），不是泡沫粒子。
4. <b>合成</b>：两层叠加；渲反射时带一个 P 层，在合成里控制折射出现的区域。

## 新流程（Houdini 20 起：Houdini Procedural: Ocean）

- 不再烘焙贴图。只缓存：
  - 波谱模板 <code>bgeo.sc</code>（<b>一帧就够</b>）
  - 泡沫粒子序列（需要完整帧数）
- 渲染时由程序化节点现算置换，支持 Karma CPU、XPU 和第三方渲染器。
- 内置三个材质：Surface（海面）、Interior（水下体积）、Proxy（视口显示）；Surface 默认是 MaterialX。
- 老 VEX Ocean 材质在 XPU 下依然不能用。

## 用 USD 来理解

|  | 老流程 | 新流程 |
| --- | --- | --- |
| 几何 prim | 2 个：海面网格 + 水下体积 | 2 个：海面 + 水下均匀体积 |
| 材质 prim | Standard Surface、Pyro Preview | Surface、Interior、Proxy |
| 置换数据来源 | 逐帧贴图（材质里读） | 程序化 prim 引用的波谱文件 |
| 渲染方式 | 两层分开渲，合成里叠 | 两个 prim 一起渲 |
| 海面附带的 primvar | cusp 来自贴图通道 | <code>cusp</code>、<code>foam</code> 渲染时生成 |

注意：新流程的海面在渲染时才细分、置换出来，所以 Scene Graph 里看到的层级和最终渲染的几何不完全对应。

## 渲染时置换具体做什么

1. <b>细分（Dicing）</b>：按相机把低精度网格细分，近处密、远处稀，由 Dicing Quality 控制。
2. <b>置换</b>：新细分出来的点本来没有浪的信息，每个点都按当前时间的波谱单独算出 XYZ 偏移，形成真实的浪形和细节（不只是上下起伏，浪尖会被挤尖）。大浪和小波都来自同一个波谱。
3. <b>生成 primvar</b>：同时算出 <code>cusp</code> 和 <code>foam</code>，给材质画白浪和泡沫。

### cusp 怎么来

- 对水平置换求偏导，得到 2×2 雅可比矩阵 J。
- det J ≈ 1 无变形；\< 1 被挤压（接近浪尖）；\< 0 水面翻折。
- Houdini 中 cusp 低于 0 表示被拉开，大于 1 表示翻折，与 cusp ≈ 1 − det J 吻合（具体公式文档未写，属推断）。

## 为什么不直接输入高精度网格

可以直接用。默认用渲染时置换，主要为了大场景、长镜头：

- <b>数据量</b>：4096×4096 网格约 1680 万点，每帧约 700 MB，240 帧上百 GB（粗略估算）。
- <b>精度分配</b>：渲染时置换按相机自动分配密度。
- <b>加载</b>：Solaris 视口和 USD 场景更轻。

小范围、短镜头：直接缓存高精度网格更简单。大海面、能看到地平线、长镜头：渲染时置换更划算。

## 参考

- [Houdini Procedural: Ocean（Solaris）](https://www.sidefx.com/docs/houdini/solaris/houdini_ocean_procedural.html)
- [Houdini Procedural: Ocean LOP 节点（20.5）](https://www.sidefx.com/docs/houdini20.5/nodes/lop/houdinioceanprocedural.html)
- [Karma XPU](https://www.sidefx.com/docs/houdini/solaris/karma_xpu.html)
- [Ocean Surface 材质](https://www.sidefx.com/docs/houdini/gallery/shop/vopmaterial/oceansurface.html)
- [Ocean Evaluate SOP](https://www.sidefx.com/docs/houdini/nodes/sop/oceanevaluate.html)
- [Karma XPU and Guided Oceans in Houdini 20](https://berkerdag.medium.com/karma-xpu-and-guided-oceans-in-houdini-20-3711d4203f38)
- [SideFX 官方烘焙视频（原评论链接）](https://www.youtube.com/watch?v=fx8Y9NwBkTI&list=PLiBvc76R-E3BHkeVp1re93cgJv_AcrSEN&index=12)
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://2fa3d285-4726-8086-b17c-dedef430b19a/2fa3d285-4726-8086-b17c-dedef430b19a/4263d285-4726-8044-ba14-001caacd76b8" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="4263d285-4726-800f-90f8-001db2181c6f" url="https://app.notion.com/p/2fa3d28547268086b17cdedef430b19a?d=4263d28547268044ba14001caacd76b8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-28T21:10:24.220Z" by-you="true">复杂材质的编译和计算还得靠CPU</comment>
</discussion>
</discussions>
