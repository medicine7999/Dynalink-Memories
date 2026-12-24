<!-- notion-backup | exported 2026-12-22T21:49:40Z | id 7b93d2854726830e84d481c3586e25d5 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/7b93d2854726830e84d481c3586e25d5 as of 2026-11-27T11:02:45.195Z:
<page url="https://app.notion.com/p/7b93d2854726830e84d481c3586e25d5">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenPBR","date:日期:is_datetime":0,"url":"https://app.notion.com/p/7b93d2854726830e84d481c3586e25d5","名称":"OpenPBR：以 DFG 为锚点理解材质模型","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
这篇文章把 <b>D、F、G</b> 作为理解 OpenPBR 参数的锚点：不把所有参数硬塞进 DFG，而是逐项追问它在改变哪一个散射成分、是否影响 D/F/G，或属于其他模型与组合控制。

<embed source="../assets/7b93d2854726830e84d481c3586e25d5/OpenPBR-DFG-节点参数解释图.html" />

Houdini 22 的 MtlX OpenPBR Surface 是一套可混合、可分层的材质模型；节点参数是面向创作的控制接口，不是 D、F、G 三个公式项的同义词。

## 1. 先确定 DFG 的适用范围

对一个微表面镜面反射 Lobe，Cook–Torrance 的核心可写成：

$$
f_{spec}(\omega_i,\omega_o)=\frac{D(h)\,F(\omega_i,h)\,G(\omega_i,\omega_o)}{4(n\cdot\omega_i)(n\cdot\omega_o)}
$$

- <b>D — 法线分布</b>：哪些微表面法线朝向半程向量，决定高光的方向分布与形状。
- <b>F — Fresnel 反射</b>：界面反射多少、反射什么颜色，以及反射率如何随角度与材质变化。
- <b>G — 几何遮蔽</b>：微表面彼此遮住入射光或出射光的程度。

这是<b>微表面镜面反射的计算配方</b>，不是整个 OpenPBR 的分类表。漫反射、体积吸收/散射、Fuzz、自发光和几何裁切都不能简单归入 DFG。Coat 的镜面反射可以有另一套 DFG；Thin Film 通常是调制基底镜面反射的 F，而不是另加一套 DFG。

整个材质则把不同散射成分组织起来：基底可以含镜面反射与漫反射、次表面或透射；Coat 和 Fuzz 可作为额外层；Thin Film 改变特定界面的反射；Emission 和 Geometry 各有自己的作用。层与混合不是把所有参数简单相加，需按材质模型的组合与能量约束处理。[\[1\]](https://www.sidefx.com/docs/houdini/nodes/vop/mtlxopen_pbr_surface.html)

## 2. Base：基底分支与基底贡献

| Houdini 22 参数 | 计算上的位置 | 理解方式 |
| --- | --- | --- |
| <b>Base Weight</b> | 基底整体贡献 | 缩放漫反射与金属基底反射的贡献；不是单独的 D、F 或 G。 |
| <b>Base Color</b> | 依分支而异 | 介质分支主要是漫反射颜色；金属分支进入有色金属反射，影响 F 的颜色。 |
| <b>Base Diffuse Roughness</b> | 其他：漫反射模型 | 改变漫反射外观；不是镜面微表面公式里的 D。 |
| <b>Base Metalness</b> | 分支混合 | 在介质与金属基底之间混合，影响使用哪种 Fresnel/反射模型，也影响漫反射的参与程度；不是单纯的 F 强度旋钮。 |

## 3. Specular：基底镜面 Lobe 的 D、F、G 控制

Specular 是容易混淆的组名：它既指整块镜面反射，又包含分别作用于 F 与 D/G 的参数。Houdini 还按基底分支显示 Glossy-Diffuse、Metallic，以及透射界面的对应参数；这些是分支版本，不代表多个同名镜面层叠加。[\[1\]](https://www.sidefx.com/docs/houdini/nodes/vop/mtlxopen_pbr_surface.html)

| 参数及分支版本 | 主要影响 | 理解方式 |
| --- | --- | --- |
| <b>Specular Weight</b>：Glossy-Diffuse Specular Weight、Metallic Specular Weight | <b>F</b> | 调整镜面反射贡献。Houdini 22 中它也会调整 <code>specular_ior</code>；若想调整反射染色/存在感而不改变 IOR，SideFX 建议使用 <code>Specular Color</code>。 |
| <b>Specular Color</b>：Glossy-Diffuse Specular Color、Metallic Specular Color | <b>F</b> | 介质分支是非物理的艺术化反射染色；金属分支控制金属反射的边缘色调。 |
| <b>Specular Roughness</b>：Glossy-Diffuse Specular Roughness、Metallic Specular Roughness、Transmission Specular Roughness | <b>D、G</b> | 改变微表面粗糙度与高光宽窄；粗糙度也参与几何遮蔽模型。透射版本控制粗糙界面的透射/反射模糊。 |
| <b>Specular IOR</b>：Glossy-Diffuse Specular IOR、Metallic Specular IOR、Transmission Specular IOR | <b>F</b>；透射时也影响折射 | 控制界面的反射率及其角度变化；透射界面的 IOR 还决定折射。不同分支的具体语义并不完全相同。 |
| <b>Specular Anisotropy</b>：Glossy-Diffuse Specular Roughness Anisotropy、Metallic Specular Roughness Anisotropy | <b>D、G</b> | 让粗糙度具有方向性，使高光沿某个切线方向拉长；方向由 <code>Tangent</code> 提供。 |

<b>粗糙度的重点</b>：它不是只“调亮或调暗 Fresnel”。它主要改变 D 的法线分布，并与 G 的遮蔽计算联动；F 仍回答界面反射率的问题。GGX NDF 的细节参见 <mention url="https://app.notion.com/p/4013d285472681279d02e8152dfa3ada">法线分布函数</mention>。[\[3\]](https://app.notion.com/p/4013d285472681279d02e8152dfa3ada)

## 4. Transmission：界面反射之外的透射与体积行为

透射界面仍会涉及 Fresnel 对反射/透射能量的分配，粗糙界面也会用到微表面方向分布；但光进入介质后的吸收、色散与体积散射不是普通镜面 DFG。

| 参数 | 主要位置 | 理解方式 |
| --- | --- | --- |
| <b>Transmission Weight</b> | 混合/分配 | 在不透明与透射的介质基底之间调节比例；不是单独的 D/F/G 项。 |
| <b>Transmission Color</b> | 体积吸收/透射色 | 控制透射基底的吸收颜色；<code>Transmission Depth</code> 为零时会退化成非物理的表面染色。 |
| <b>Transmission Depth</b> | Beer 定律吸收 | 设定光在介质内部传播多远后达到指定透射颜色。 |
| <b>Transmission Dispersion Scale</b> | 色散 | 缩放折射率随波长变化造成的色散效果。 |
| <b>Transmission Dispersion Abbe Number</b> | 色散 | 描述介质折射率的波长变化程度；控制不同颜色折射的差异。 |
| <b>Transmission Scatter</b> | 体积散射 | 控制透射介质内部散射的颜色。 |
| <b>Transmission Anisotropy</b> | 体积散射相函数 | 控制内部散射偏向前方或后方；不是微表面 G。 |

## 5. Subsurface：介质内部的散射

次表面是另一种散射成分。它可以与表面镜面反射同时存在，但它本身不是 DFG 镜面 Lobe。

| 参数 | 主要作用 |
| --- | --- |
| <b>Subsurface Weight</b> | 在不透明介质的漫反射与次表面散射之间混合。 |
| <b>Subsurface Color</b> | 控制次表面散射呈现的颜色。 |
| <b>Subsurface Radius</b> | 控制光在介质内部平均传播/散射的距离尺度。 |
| <b>Subsurface Radius Scale</b> | 分别缩放 RGB 通道的次表面传播距离。 |
| <b>Subsurface Anisotropy</b> | 控制内部散射相函数的方向偏好。 |

## 6. Fuzz：微纤维反射层

| 参数 | 主要作用 |
| --- | --- |
| <b>Fuzz Weight</b> | 控制微纤维层的存在程度。 |
| <b>Fuzz Color</b> | 控制 Fuzz 层的颜色。 |
| <b>Fuzz Roughness</b> | 控制 Fuzz 高光的宽窄；它属于 Fuzz 模型自己的粗糙度，不等同于基底镜面 D 项的粗糙度。 |

## 7. Coat：另一层镜面反射

Coat 是一个额外的涂层。它的镜面反射可用另一套 DFG 来理解；涂层还会影响下层透射出来的能量与颜色。

| 参数 | 主要影响 | 理解方式 |
| --- | --- | --- |
| <b>Coat Weight</b> | 层覆盖/混合 | 控制涂层的存在程度。 |
| <b>Coat Roughness</b> | <b>D、G</b> | 控制 Coat 镜面高光的宽窄与遮蔽。 |
| <b>Coat Anisotropy</b> | <b>D、G</b> | 控制 Coat 高光的方向性；方向来自 <code>Coat Tangent</code>。 |
| <b>Coat Index of Refraction</b> | <b>F</b> | 控制涂层界面的 Fresnel 反射。 |
| <b>Coat Color</b> | 层间吸收 | 控制穿过涂层看到下层时的吸收染色。 |
| <b>Coat Darkening</b>：Glossy-Diffuse Coat Darkening、Metallic Coat Darkening | 层间能量影响 | 调整物理涂层导致的下层变暗效果；不是新的 D、F 或 G 项。 |

## 8. Thin Film：调制基底的 Fresnel 项

| 参数及分支版本 | 主要影响 | 理解方式 |
| --- | --- | --- |
| <b>Thin Film Weight</b> | <b>F</b> | 控制薄膜干涉效果的覆盖程度。 |
| <b>Thin Film Thickness</b>：Glossy-Diffuse Thin Film Thickness、Metallic Thin Film Thickness | <b>F</b> | 膜厚改变光程差与干涉相位，从而改变波长相关的反射颜色。 |
| <b>Thin Film Index of Refraction</b> | <b>F</b> | 薄膜折射率影响界面反射与干涉结果。 |

薄膜不是“加进 D/G 的另一个粗糙表面”；它主要改变基底反射的 F，形成随波长与角度变化的颜色。[\[1\]](https://www.sidefx.com/docs/houdini/nodes/vop/mtlxopen_pbr_surface.html)

## 9. Emission：自发光

| 参数 | 主要作用 |
| --- | --- |
| <b>Emission Luminance</b> | 控制自发光亮度；不属于 DFG 反射计算。 |
| <b>Emission Color</b> | 控制自发光颜色；不属于 DFG。 |

## 10. Geometry：改变界面或输入方向的控制

| 参数 | 与 DFG 的关系 | 理解方式 |
| --- | --- | --- |
| <b>Opacity</b> | 不直接属于 DFG | 控制几何裁切/不透明度。 |
| <b>Thin Walled</b> | 不直接属于 DFG | 把对象作为薄壳处理，会改变透射或次表面的模型路径。 |
| <b>Normal</b> | 改变 D/F/G 的方向输入 | 提供基底的法线方向。 |
| <b>Coat Normal</b> | 改变 Coat D/F/G 的方向输入 | 为 Coat 提供独立法线。 |
| <b>Tangent</b> | 为各向异性 D/G 提供方向 | 决定基底各向异性高光的方向。 |
| <b>Coat Tangent</b> | 为 Coat 各向异性 D/G 提供方向 | 决定涂层各向异性高光的方向。 |

## 11. 一张总图：怎样读任意一个参数

```txt
参数属于哪个材质成分？
    ↓
它配置的是哪一个散射 Lobe 或组合关系？
    ↓
若是微表面镜面反射：主要落在 D、F、G 哪一项？
    ↓
若不属于 DFG：它控制漫反射、体积吸收/散射、层混合、发光还是几何？
```

因此，OpenPBR 参数不是完全互相重复的：粗糙度和各向异性主要塑造 D/G；IOR、Specular Weight/Color、Metalness 与 Thin Film 参与 F 或分支选择；其他参数则配置各自的散射成分与层组合。

## 12. 与已有笔记的关系

- <mention url="https://app.notion.com/p/4013d28547268109ab50c5a7523ef522">OpenPBR</mention>：保留为 OpenPBR 背景、slab/layer/mix 与完整模型概览；本篇承接其 DFG 参数映射，避免把两篇写成同一篇内容。
- <mention url="https://app.notion.com/p/4013d285472681bf98b2f88b50e4201f">标准曲面材质合并openpbr</mention>：适合精简为微表面与 DFG 的入门说明，或并入本篇开头；它与本篇的公式与 D/G 解释重复较多。
- <mention url="https://app.notion.com/p/4013d2854726819bb4c1fe2fc5f1ae99">Metallic-Roughness工作流</mention>：保留其贴图制作和常见工作流内容；Base Color、Metalness、Specular、Roughness 的概念会与本篇部分重叠。
- <mention url="https://app.notion.com/p/4013d285472681279d02e8152dfa3ada">法线分布函数</mention>：保留为 D 项的数学深挖；本篇只交代它与 OpenPBR 参数的映射。

<image source="../assets/7b93d2854726830e84d481c3586e25d5/2-image.png" />

<image source="../assets/7b93d2854726830e84d481c3586e25d5/image.png" />
</content>
</page>
