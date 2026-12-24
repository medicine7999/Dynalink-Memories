# 合成与色彩：Nuke 的原子操作与 ACES
<!-- refs: 3 -->

Nuke 节点数量很多，但大多数都是多个基础节点的变体或组合，比如 Keylight 就是抠像用的组合封装。合成这一步做的是像素代数（混合、遮罩、通道搬运），色彩管理是把场景线性的数值映射到显示器上的规则，两者都在渲染算完之后。

## 七类基础节点

下表按"基础节点 + 它的变体"把常用节点分成七类。节点名已经核对过一遍：原表 Write 一类里的 WriteFFmpeg、Render、FileOut 不是 Nuke 的节点，这里删掉（原文写作"Write、WriteGeo、WriteFFmpeg、Render、FileOut"，这里改正；视频输出是 Write 节点选 mov 等文件类型，渲染 3D 场景的是 ScanlineRender，不在输出类）；Roto 一类里的 Bezier 是早期版本的形状节点，已被 Roto / RotoPaint 取代，"Erode/BlurMask"里没有叫 BlurMask 的节点，改成 Erode（原文写作"Bezier、SplineWarp、EdgeBlur、Erode/BlurMask"，这里改正）。Merge 一类里的 Plus、Minus、Multiply、Screen、Over、Under、Mask 大多是 Merge 节点的 operation 选项，菜单里有它们的快捷入口，本身就是"一个基础节点的变体"（补写）。Card2D 和 Lin2Log 两个名字没核实到（待查）。

| 类别 | 常见子类 / 变种节点 | 主要功能说明 |
| --- | --- | --- |
| Merge（合成 / 图层混合类） | Merge、Plus、Minus、Multiply、Screen、Over、Under、Mask、ContactSheet | 图层混合、算术合成、通道叠加，处理两个或多个图像流的合成关系 |
| Grade（调色 / 对比度类） | Grade、ColorCorrect、HueCorrect、Exposure、Gamma、Log2Lin、Lin2Log（待查）、Saturation | 调整色彩、亮度、对比度、饱和度、色温、色域转换 |
| Transform（变换类） | Transform、Reformat、CornerPin、STMap、Card2D（待查）、Crop、Tile、SphericalTransform | 平移、缩放、旋转、重格式化、空间映射、透视校正 |
| Roto（遮罩绘制） | Roto、RotoPaint、SplineWarp、EdgeBlur、Erode | 绘制遮罩、Alpha 区域、形状动画、手绘修饰 |
| Blur（卷积 / 滤波类） | Blur、Defocus、MotionBlur、VectorBlur、Sharpen、Soften、Median、Dilate/Erode | 模糊、锐化、景深、运动模糊、去噪等卷积滤波处理 |
| Copy（通道操作类） | Copy、Shuffle、ShuffleCopy、Remove、AddChannels、CopyBBox | 通道数据传递、提取、重排、删除，Alpha 与 RGB 的交互 |
| Write（输出类） | Write、WriteGeo | 输出图像序列、视频、几何数据，渲染到硬盘或网络位置 |

原页表格下面有 4 张截图，这里看不到。第 3 张和第 4 张之间夹着一句语音记下的话：

"难怪要单独渲染就是单独渲染的话他可以单独对每一个角色或者场景的物体呢做合成"

意思是：分层、分对象渲染，是为了合成时能单独处理每个角色或物体。

## 相同的像素代数，不同的数据

贴图绘制（Texture Painting）和后期合成（Compositing）在二维栅格上的图层运算可以共享同一套像素代数；但它们处理的数据所处的空间、物理含义、边界条件和最终目标不同，所以不能用同一种心智模型理解。贴图绘制是为三维表面构造材质参数，是光照计算的输入；后期合成是在相机成像后的二维画面里拆解、调整并重组渲染结果，是对光学信号的处理。

共同的二维运算有三种。混合模式（Multiply、Add、Over 等）按像素和通道做分量运算，以前景 A 覆盖背景 B 为例，预乘 Alpha 下 C = A + B × (1 − α_A)。遮罩是单通道标量场，控制作用范围或插值权重，例如 lerp(A, B, mask)。模糊、色阶 / 曲线重映射、噪声这类图像算子，作为二维运算时计算形式也相同。相同的算术形式不代表相同的数据语义：必须同时考虑通道含义、颜色空间和数据表示。

上表里的 Over 本身就能拆成两个更基础的 Merge 运算：先 Multiply 把背景乘上 (1 − α_A)，再 Plus 把前景加上去（补写）。

| 维度 | Texture Painting | Compositing |
| --- | --- | --- |
| 空间坐标 | 三维表面的 UV / Ptex 参数化空间；要考虑拓扑、UV 畸变与接缝 | 相机投影后的屏幕 / NDC 空间，可结合深度等 2.5D 信息 |
| 数据语义 | 材质与 BRDF 输入，如 Base Color、Metallic、Roughness、Normal、Height | 渲染后的辐射度（Radiance）及 AOV，如漫反射、高光、深度、法线、Cryptomatte |
| 通道组织 | 面向材质：同一材质层可同时写入多个关联通道 | 面向数据流：节点图常把 AOV 分支拆开处理，再合流重建画面 |
| 边界处理 | 关注 UV 接缝、边缘外扩（Dilation / Padding）与 Mipmap 采样 | 关注 Alpha 预乘、抗锯齿半透明边缘，以及深度和运动矢量等画面信息 |
| 视角 / 时间 | 通常是视角无关的表面资产 | 通常依赖相机视角，要处理帧间连续性、运动模糊等 |
| 计算目标 | 构造供着色器和渲染方程使用的表面属性 | 调整并重组光照计算后的图像信号，保持 AOV 与 Beauty 的关系 |

落到操作上有四条约束。贴图通道不是普通颜色层：法线是向量场，混合后通常要重新归一化，粗糙度等标量通道要守住有效值域，画一层铁锈时 Base Color、Roughness、Metallic、Height 往往要一起变（贴图这一半的工作流见 [OpenPBR 的参数结构](openpbr.md) 里 Metallic-Roughness 那段）。贴图边缘要为采样留余量：UV 岛边缘做外扩，降低 Mipmap 读到岛外背景色造成接缝的风险。合成要分清 Alpha 的表示方式：预乘 Alpha 下的 Over 和直通（Unpremultiplied）颜色的处理方式不同，不适合在预乘状态下做的颜色操作，先 Unpremult，处理完再 Premult，避免边缘亮边或黑边。合成重组要尊重信号含义：AOV 通常在场景线性空间里做光照分量的调整与重组，漫反射直接光、间接光和高光等分量共同构成 Beauty，具体关系取决于渲染器的 AOV 定义。

记忆锚点：

> 贴图绘制 = 面向三维表面、材质通道耦合的参数构造。
> 后期合成 = 面向二维屏幕、基于线性光学信号的拆解与重组。
> 两者共享像素级混合算术，但上游空间映射和下游计算目标不同。

## ACES

ACES 映射是把渲染器输出的场景线性辐射度，映射到屏幕 / 显示设备所需的色彩和对比度范围上。

"本质上是如何正确映射HDR的问题，ACES 映射相对于光谱来说也是一种trick近似。"

它本质上是给显示器看的色彩管理和伽马 / 曲线压缩，默认只在 Viewport 或最终 LDR 输出时应用。

在 ACES 里，所有场景线性空间（如 ACES2065-1、ACEScg）都用线性传输特性（gamma = 1.0），数值大小直接对应场景里光的能量，不经过任何曲线压缩或扩展：一个光源亮度翻倍，数值也翻倍，和物理里的辐射度或曝光值一样线性变化。所以上面说的合成运算（Over、AOV 相加）都在这个线性空间里做，映射到显示器的那一下留到最后（补写）。

> 原笔记：nuke的原子操作、ACES、贴图绘制与后期合成：相同像素代数，不同计算模型
