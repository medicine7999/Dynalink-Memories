# OpenPBR 的参数结构：界面、介质与混合
<!-- refs: 3 -->

读 OpenPBR 的思路一句话：纯态负责物理正确，混合负责表示现实材料的不均匀。每个纯态都是"一个界面 + 一种内部介质"；Metalness 和各种 Weight 表示覆盖率或开关，不是物质成分。所以读任何一个参数只问四件事：它配置哪个界面，配置界面下面哪种介质，它是不是覆盖率或开关，它是不是叠层或其他成分。

> 【按建议先定】材质 7 篇合成一篇还是两篇；这里先按两篇互相链接写：这篇讲参数怎么组织（界面、介质、覆盖率），一个纯态里在算什么（漏斗、D、PDF）见 [材质在算什么：积分与概率](material-integral.md)，你要改就说。

OpenPBR 本身是一个大一统着色器（über-shader）的参数化：用尽量少、尽量直观的参数，让使用者尽可能停留在物理合理的范围内。DFG 那页的方法句放在这里当提醒："节点参数是面向创作的控制接口，不是 D、F、G 三个公式项的同义词。"D、F、G 只是微表面镜面反射的计算配方，不是整个 OpenPBR 的分类表；漫反射、体积吸收和散射、Fuzz、自发光、几何裁切都不能硬塞进 DFG。

## 界面：反射拿走 F，剩下 1−F 进入材料

介电基底的表面是一个粗糙的 GGX 微表面界面，用一个 BSDF 描述（粗糙界面透射模型，原名 Walter 2007）。它同时有反射侧和透射侧，两侧共用同一组 D、G，再用界面反射比（Fresnel）F 分配能量：

```txt
反射侧  fr(ωi, ωo) = F · D · G / (4 · |n·ωi| · |n·ωo|)
透射侧  ft(ωi, ωo) = (|ωi·ht| · |ωo·ht|) / (|n·ωi| · |n·ωo|)
                     · ηo² · (1 − F) · D · G / (ηi·(ωi·ht) + ηo·(ωo·ht))²
```

D 是法线分布，决定高光和折射有多模糊；F 决定多少能量在界面反射（F）、多少进入材料（1−F），并随角度变化；G 是微表面之间对入射和出射方向的遮挡。ht 是透射侧的半程向量，ηi、ηo 是两侧折射率。

要点有三个。DFG 描述的是整个粗糙界面，反射侧（BRDF）和透射侧（BTDF）都用它，不只描述镜面反射。界面反射只算一次：规范指出镜面反射项出现在介电基底的三种成分里，合并同类项后只保留一份（规范转述，待查）。BTDF 本来就不包含界面反射，它是同一界面上和反射互补的那部分能量 1−F。

配置界面的参数：Specular Roughness 和 Anisotropy 改变 D，并和 G 联动，介电基底和金属共用这组粗糙度；Specular IOR、Specular Weight、Specular Color 改变 F，因此也改变进入材料的 1−F 和折射；薄膜（Thin Film）在界面上调制 F 产生干涉色，它不是额外的一套 DFG；涂层（Coat）是叠在基底上面的第二个介电界面，有自己的 DFG 和吸收。粗糙度的重点照 DFG 那页的原话："它不是只'调亮或调暗 Fresnel'。它主要改变 D 的法线分布，并与 G 的遮蔽计算联动；F 仍回答界面反射率的问题。"

## 内部介质：界面下面的几种纯态

介电基底的三种成分共享同一个顶部界面，区别只在界面下面装了什么介质。

| 纯态 | 界面下面的介质 | 光怎么走 | 散射函数 | 规范举例 | 主要参数 |
| --- | --- | --- | --- | --- | --- |
| 漫反射基底 Glossy-diffuse | 极致密，可视为密度无穷大 | 进入后立刻散射，几乎在原地出射 | 界面下的 diffuse BRDF | 木头、花岗岩、混凝土、纸板、墙漆 | Base Color、Base Diffuse Roughness |
| 次表面散射 Subsurface | 致密、强散射的均匀介质 | 多次散射后，从附近另一点出射 | BSSRDF | 塑料、大理石、皮肤、植物、食物 | Subsurface Color、Radius × Radius Scale、Anisotropy |
| 透射 Transmission | 稀疏、半透明的均匀介质 | 折射穿过，沿路吸收，也可散射 | BTDF + 体积介质 | 玻璃、水晶、液体；有散射时如蜂蜜、乳白玻璃 | Transmission Color、Depth、Scatter、Anisotropy、Dispersion |
| 金属 Metal | 无；导体吸收进入的光 | 只有界面反射 | conductor BRDF | 金属 | Base Color、Specular Color |

次表面散射和透射是同一类物理、两套参数。两者都是"介电界面 + 均匀参与介质"，用吸收、散射和相函数描述。规范说透射是对底层介质的另一种参数化，比次表面散射更适合透明用途，这些用途需要不同的控制，所以拆成不同成分；规范把镜面透射 lobe 和次表面 lobe 都描述成"透射进入介质"的 lobe，只是进的介质不同。区别在密度区间和参数化：透射用 Color、Depth（吸收）和 Scatter（散射系数）描述稀疏介质；次表面散射用 Radius（平均自由程）和 Color（多次散射后返回的反照率）描述致密介质。漫反射基底是次表面散射的极限：平均自由程趋近 0、密度趋近无穷时，次表面散射就趋近不透明的漫反射外观。

常用的 BSSRDF 近似是 S ≈ (1 − Fr(ωo)) · Sp(r) · Sω(ωi)，其中 Sω ∝ 1 − Fr(ωi)，它只包含光进入和离开时的两次界面透射，不包含界面反射。实现上，random walk 在 mesh 内部做体积路径追踪，dipole 这类扩散模型则把它近似成 BSSRDF；OpenPBR 规定物理目标，不强制唯一算法。

和 Standard Volume 对照：VDB 烟雾这类 Standard Volume 遵循同一套辐射传输（吸收、散射、相函数），区别是它没有介电界面，密度来自不均匀的三维体素场，射线直接穿过体积沿路积分。详见 [Volume 着色](volume-shading.md)。

| 类型 | 边界 | 介质 |
| --- | --- | --- |
| 透射 Transmission | mesh 表面的介电界面 | 均匀、稀疏 |
| 次表面散射 Subsurface | mesh 表面的介电界面 | 均匀、致密 |
| Standard Volume | 无 | 不均匀的 VDB 密度场 |

薄壁模式（Thin-walled）下，透射退化成一张薄介电片，不发生厚介质折射；次表面散射退化成漫反射加漫透射，Radius 和 Radius Scale 不再起作用。

## 混合：权重是覆盖率或开关，不是物质成分

规范里的基底是嵌套混合：

```txt
base-substrate  = mix(dielectric-base, metal,            base_metalness)
dielectric-base = mix(opaque-base,     translucent-base, transmission_weight)
opaque-base     = mix(glossy-diffuse,  subsurface,       subsurface_weight)
glossy-diffuse  = layer(diffuse, gloss)
```

mix 是统计混合：在一个着色点或像素覆盖的区域里，两种纯态按比例出现。像素收到的光本来就按面积相加，L_pixel = Σ wk · Lk。各自能量守恒、互易的 BSDF 做凸组合（权重非负、加起来为 1）后，结果仍然守恒、互易；规范的白炉测试要求这些纯态的任意混合都能通过。Transmission Weight 优先，设为 1 时 Subsurface Weight 不再起作用。规范还明确说 Transmission Weight 取 0 到 1 之间会造成物理上含糊的状态，相当于叠加了两种性质不同的体积介质，所以通常当布尔开关用（规范转述，待查）。因此不存在"既像玻璃又像玉石"的均匀材料，中间值只表示区域混合或过渡状态。

落地的几个场景。贴图边缘与过滤：Metalness 贴图大多是 0 和 1，只在油漆剥落、划痕、锈斑边缘出现中间值，远处做 mipmap 时也会被平均成小数。区域性的清透与浑浊：翡翠的玻璃种部分清透，糯种或棉絮部分浑浊，用遮罩逐区域选择透射或次表面散射，而不是整体设成 0.5。状态过渡：玻璃起雾、冰融化、金属生锈，用权重做 0→1 的过渡。跨渲染器交换：同一组参数可以在支持 OpenPBR 的渲染器之间通用，配合 USD 和 MaterialX 使用。

使用规则只有两条：纯材料把权重设为 0 或 1；中间值只来自遮罩、贴图过滤或过渡动画。

## Metalness、Specular、Roughness 在贴图工作流里

你在 Metallic-Roughness 页开头的判断："其实 metallic 主要是用来画贴图，参数调节的话很随机的，后续影响 specular 的部分有限。"资产制作里 Metallic 几乎永远是一张黑白遮罩，盲目拖到 0.3 或 0.7 在物理上很随机。现实物体是由明确的材质拼合成的，比如一把带塑料握把的铁锤，或者边缘掉漆露底的金属表壳，所以 Metallic 贴图的作用就是划分：纯白是金属，纯黑是非金属，只有边缘极细的一圈灰用于抗锯齿过滤，这和上面"只在剥落、划痕边缘和 mipmap 时出现小数"是同一个观点。

非金属时，Specular 控制那约 4% 的基础反射率 F0，Base Color 是光钻进材料后漫反射出来的固有色。金属没有内部漫反射，光要么被反射，要么被吸收；它的基础反射率很高（常见经验值 50%～100%），而且带颜色（黄金反射是黄色的），这时 Base Color 被拿去当金属的 F0，也就是高光颜色。原文接着说 Metallic=1 时"无论把 Specular 滑块拉到 0 还是 1，材质都不会有任何变化"，Specular 被渲染器屏蔽。这在 UE 和老式原则化材质里成立，在 OpenPBR 里不成立：金属分支的 Specular Weight 仍然缩放金属反射，Specular Color 控制金属的边缘（约 82° 掠角）色调（原文写作"Metallic=1 时 Specular 完全失效"，这里按 OpenPBR 改正，公式见附录二）。

成熟的流程里，连上 Metallic 贴图以后确实几乎不再碰 Specular，时间都花在 Roughness 贴图上的指纹、划痕和灰尘。原文说 Specular 默认 0.5"对应绝缘体 4% 的反射率"，这是 UE 和老式原则化材质的约定（F0 = 0.08 × Specular）；Standard Surface 和 OpenPBR 里 Specular Weight 默认是 1，4% 来自 Specular IOR 默认 1.5（补写）。非金属基础反射率 2%～5% 是常见经验值，水约 2%、塑料约 4% 对得上；原文"8% 的钻石"不对，钻石折射率约 2.42，F0 约 17%，8% 只是 UE 的 Specular 拉满时的上限（原文写作"8% 的钻石"，这里改正）。

Roughness 无论 Metalness 是 0 还是 1 都生效、原理相同：它不管光是非金属的弱反光还是金属的强反光，只负责把反射出来的光打散。粗糙度低，微面元法线高度一致，光集中反射进眼睛的概率高，高光锐利；粗糙度高，法线杂乱，高光变模糊、面积变大但中心变暗。

| 材质类型 | Metalness | Specular | Base Color 的作用 | Roughness |
| --- | --- | --- | --- | --- |
| 纯非金属（塑料、木材） | 0 | 有效，控制反光强弱，通常默认即可 | 漫反射固有色 | 光滑还是磨砂 |
| 纯金属（纯金、铬） | 1 | UE 类材质里失效；OpenPBR 里 Weight 仍缩放、Color 控制边缘色调 | 变成高光色，即金属的 F0 | 抛光镜面还是拉丝毛面 |

你的总结把三个参数落回 fr 的两项上："这个点反弹光线的能量有多大（Metalness/Specular），以及它反弹方向的集中概率有多高（Roughness）。"前者落在 F，后者落在 D。

## 叠层与其他

涂层 Coat 是基底上面的第二个介电界面，有自己的粗糙度、IOR 和吸收，但不散射，Coat Weight 同样表示覆盖率。绒毛 Fuzz 是最上层的微纤维反射 lobe，有自己的模型，Fuzz Roughness 不是基底的 Specular Roughness。自发光 Emission 是材料自身发出的光，是渲染方程里的发射项 Le，不属于任何 BSDF。几何输入 Geometry（Normal、Coat Normal、Tangent 等）改变各 lobe 的方向输入，不是新的散射成分。

## 读一个参数时的判断顺序

1. 它在配置哪个界面？Base 还是 Coat；再看它改变 D、F 还是 G。
2. 它在配置界面下面的哪种介质？漫反射基底、次表面散射、透射，还是金属。
3. 它是覆盖率或开关吗？例如 Metalness、Transmission Weight、Subsurface Weight、Coat Weight。
4. 它是叠层或其他成分吗？例如 Coat、Fuzz、Thin Film、Emission。

DFG 那页把同一个顺序画成了一张总图：

```txt
参数属于哪个材质成分？
    ↓
它配置的是哪一个散射 Lobe 或组合关系？
    ↓
若是微表面镜面反射：主要落在 D、F、G 哪一项？
    ↓
若不属于 DFG：它控制漫反射、体积吸收/散射、层混合、发光还是几何？
```

所以 OpenPBR 参数不是互相重复的：粗糙度和各向异性主要塑造 D 和 G；IOR、Specular Weight 和 Color、Metalness、Thin Film 参与 F 或分支选择；其他参数配置各自的散射成分和层组合。两篇原页各带一个 HTML 附件（OpenPBR-界面-介质-混合.html、OpenPBR-DFG-节点参数解释图.html），DFG 页末尾还有 2 张截图，都在原页里，这里看不到。

## 附录一：Houdini 22 MtlX OpenPBR Surface 参数表

Houdini 按基底分支显示 Glossy-Diffuse、Metallic 和透射界面的同名参数，这些是分支版本，不是多个同名镜面层叠加。

Base

| 参数 | 计算上的位置 | 理解方式 |
| --- | --- | --- |
| Base Weight | 基底整体贡献 | 缩放漫反射与金属基底反射的贡献；不是单独的 D、F 或 G |
| Base Color | 依分支而异 | 介质分支主要是漫反射颜色；金属分支进入有色金属反射，影响 F 的颜色 |
| Base Diffuse Roughness | 漫反射模型 | 改变漫反射外观；不是镜面公式里的 D |
| Base Metalness | 分支混合 | 在介质与金属基底之间混合，决定用哪种反射模型，也影响漫反射参与程度；不是单纯的 F 强度旋钮 |

Specular（基底镜面 lobe）

| 参数及分支版本 | 主要影响 | 理解方式 |
| --- | --- | --- |
| Specular Weight（Glossy-Diffuse / Metallic） | F | 调整镜面反射贡献。原页记 Houdini 22 里它也会调整 specular_ior，若只想调反射的染色和存在感而不改 IOR，SideFX 建议用 Specular Color（SideFX 文档转述，待查） |
| Specular Color（Glossy-Diffuse / Metallic） | F | 介质分支是非物理的艺术化反射染色；金属分支控制金属反射的边缘色调 |
| Specular Roughness（Glossy-Diffuse / Metallic / Transmission） | D、G | 改变微表面粗糙度和高光宽窄；透射版本控制粗糙界面的透射与反射模糊 |
| Specular IOR（Glossy-Diffuse / Metallic / Transmission） | F；透射时也影响折射 | 控制界面反射率及其角度变化；透射界面的 IOR 还决定折射。不同分支的语义并不完全相同 |
| Specular Anisotropy（Glossy-Diffuse / Metallic Roughness Anisotropy） | D、G | 让粗糙度有方向性，高光沿切线方向拉长；方向由 Tangent 提供 |

Transmission（界面反射之外的透射与体积行为）

| 参数 | 主要位置 | 理解方式 |
| --- | --- | --- |
| Transmission Weight | 混合 | 在不透明与透射的介质基底之间切换；不是 D、F、G 项 |
| Transmission Color | 体积吸收 | 透射基底的吸收颜色；Depth 为零时退化成非物理的表面染色 |
| Transmission Depth | 指数衰减吸收（Beer 定律） | 光在介质内部走多远后达到指定的透射颜色 |
| Transmission Dispersion Scale | 色散 | 缩放折射率随波长变化造成的色散 |
| Transmission Dispersion Abbe Number | 色散 | 色散系数（Abbe Number），描述折射率随波长变化的程度 |
| Transmission Scatter | 体积散射 | 透射介质内部散射的颜色 |
| Transmission Anisotropy | 体积散射相函数 | 内部散射偏前还是偏后；不是微表面 G |

Subsurface：Subsurface Weight 在不透明介质的漫反射与次表面散射之间混合；Color 是次表面散射呈现的颜色；Radius 是光在内部平均传播和散射的距离尺度；Radius Scale 分别缩放 RGB 的传播距离；Anisotropy 是内部散射相函数的方向偏好。它可以和表面镜面反射同时存在，但本身不是 DFG 镜面 lobe。

Fuzz：Weight 控制微纤维层的存在程度，Color 是它的颜色，Roughness 控制 Fuzz 高光宽窄，属于 Fuzz 模型自己的粗糙度。

Coat

| 参数 | 主要影响 | 理解方式 |
| --- | --- | --- |
| Coat Weight | 层覆盖 | 涂层的存在程度 |
| Coat Roughness | D、G | Coat 高光的宽窄与遮蔽 |
| Coat Anisotropy | D、G | Coat 高光的方向性，方向来自 Coat Tangent |
| Coat Index of Refraction | F | 涂层界面的反射 |
| Coat Color | 层间吸收 | 穿过涂层看下层时的吸收染色 |
| Coat Darkening（Glossy-Diffuse / Metallic） | 层间能量 | 调整物理涂层导致的下层变暗；不是新的 D、F、G 项 |

Thin Film：Weight 是干涉效果的覆盖程度，Thickness（Glossy-Diffuse / Metallic 两个版本）改变光程差和干涉相位，Index of Refraction 影响界面反射和干涉结果。三者都落在 F，薄膜不是"加进 D、G 的另一个粗糙表面"。

Emission：Emission Luminance 和 Emission Color 控制自发光亮度和颜色，不属于 DFG。

Geometry

| 参数 | 与 DFG 的关系 | 理解方式 |
| --- | --- | --- |
| Opacity | 不属于 DFG | 几何裁切 / 不透明度 |
| Thin Walled | 不属于 DFG | 把对象当薄壳，改变透射或次表面的模型路径 |
| Normal | 改变 D/F/G 的方向输入 | 基底的法线方向 |
| Coat Normal | 改变 Coat D/F/G 的方向输入 | 涂层独立的法线 |
| Tangent | 为各向异性 D/G 提供方向 | 基底各向异性高光的方向 |
| Coat Tangent | 为 Coat 各向异性 D/G 提供方向 | 涂层各向异性高光的方向 |

## 附录二：F 位置上的三组参数

这一节来自 OpenPBR 页后半的"公式层"，讲 metal、specular、thin-film 三组参数怎么改 F。具体公式是 AI 对规范的转述，还没对过规范原文（待查）。骨架仍是渲染方程 Lo(ωo) = ∫Ω fr(ωi, ωo) · Li(ωi) · cos θi dωi，一块典型的 OpenPBR 表面被拆成若干 lobe（漫反射、基底镜面、薄膜修正、Coat 镜面、Fuzz 等），这三组参数控制基底镜面 lobe。所有镜面 lobe 都用微表面镜面反射公式（Cook–Torrance）fspec = D(h) · F(ωi, h) · G(ωi, ωo) / (4 · (n·ωi) · (n·ωo))，D 默认 GGX，G 是和 GGX 配套的微表面遮蔽函数（Smith-GGX），F 分金属和介质两套。

metal 组。base_metalness = 1 时基底走导体分支，用 F82-tint 近似，解决只用反射比近似式（Schlick）描述不了金属边缘色彩的问题。μ 是入射角余弦：

```txt
F_metal(μ) = specular_weight · [F_s(μ) − Δ82(μ)]
F_s(μ)     = F0 + (1 − F0) · (1 − μ)⁵ ,      F0 = base_weight · base_color
Δ82(μ)     = μ·(1 − μ)⁶ / (μ̄·(1 − μ̄)⁶) · [F_s(μ̄) − F(μ̄)]
μ̄ = 1/7 ,  F(μ̄) = specular_color · F_s(μ̄)
```

μ̄ = 1/7 ≈ 0.143，接近 cos 82° ≈ 0.139，所以叫 82（补写）。specular_color 给出约 82° 近掠角处反射率的色调，specular_weight 整体缩放，specular_roughness 换算成 GGX 的 α。原理：金属没有单一的 IOR 而是复折射率，F82-tint 用两段颜色（法线方向的 F0 和 82° 掠角的色调）代替复数 IOR 计算，既能艺术化控制金属边缘泛色，又不让曲线顶端被拉高到破坏能量守恒。这就是上面"Metallic=1 时 Specular 仍有作用"的依据。

specular 组。base_metalness < 1 时基底是电介质，基础反射率由 specular_ior 算出，再用 specular_weight 对 IOR 重标定，用新的 η′ 重算随角度变化的反射比：

```txt
F0 = ((1 − η) / (1 + η))² ,       η = n_base / n_ext
ε  = sgn(η − 1) · √(specular_weight · F0)
η′ = (1 + ε) / (1 − ε)
```

（原文左边写作 F_s(μ)，右边与 μ 无关，这里改写成 F0。）specular_color 对反射做 RGB 染色（比如带色的镀膜玻璃），specular_roughness 和 specular_roughness_anisotropy 控制 GGX 的各向同性或各向异性 α。原理：介质反射比曲线的形状由物理严格限定，这种做法保持形状不变，只通过重解 IOR 把整条曲线沿纵轴缩放，比直接把曲线乘一个颜色更符合光学行为。

thin-film 组。在金属或介质基底上再叠一层微米级的极薄介质膜，用薄膜干涉公式（Belcour–Barla）把虹彩直接写进 F。thin_film_weight 是 0～1 的覆盖率（常接遮罩控制厚度渐变或褪色），thin_film_thickness 是物理厚度 d，决定干涉条纹间距，thin_film_ior 是薄膜折射率 n_f，决定峰值色调。简化的干涉公式：

```txt
F_film(λ, μ) = (F12 + F23 + 2·√(F12·F23)·cos δ) / (1 + F12·F23 + 2·√(F12·F23)·cos δ)
δ = 4π · n_f · d · μ / λ
```

F12、F23 是薄膜上、下界面的单次反射比；严格说 δ 里的 μ 应是光在膜内折射角的余弦，并且这个简化式忽略了界面反射带来的相位跳变（补写）。工程上这部分折算成对 F 的波长相关调制，再乘进微表面公式。膜极薄，不引入新的法线分布或遮蔽，所以不改 D 和 G，只改 F。

小结：metal 组用导体 F82-tint 定 F，specular 组定介质 F 的基准 IOR、色调和能量缩放，thin-film 组在同一个 F 上叠干涉调制。三者都插在 F 的位置，D（GGX）、G（Smith-GGX）和分母 4·(n·ωi)·(n·ωo) 的骨架始终不变。

> 原笔记：OpenPBR：界面、内部介质与混合（草稿）、OpenPBR：以 DFG 为锚点理解材质模型、Metallic-Roughness工作流
