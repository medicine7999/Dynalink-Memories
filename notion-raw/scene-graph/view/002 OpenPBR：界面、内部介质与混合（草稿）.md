<!-- notion-backup | exported 2026-12-22T21:48:32Z | id 4413d285472683c18e2b0116167473c5 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4413d285472683c18e2b0116167473c5 as of 2026-11-29T09:17:17.536Z:
<page url="https://app.notion.com/p/4413d285472683c18e2b0116167473c5">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenPBR","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4413d285472683c18e2b0116167473c5","名称":"OpenPBR：界面、内部介质与混合（草稿）","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<embed source="../assets/4413d285472683c18e2b0116167473c5/OpenPBR-界面-介质-混合.html" />

读 OpenPBR 的思路：<b>纯态负责物理正确，混合负责表示现实材料的不均匀。</b>每个纯态都是“一个界面 + 一种内部介质”；Metalness 和各种 Weight 表示覆盖率或开关，不是物质成分。OpenPBR 本身是一个 über-shader 参数化：用尽量少、尽量直观的参数，让使用者尽可能停留在物理合理的范围内。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)

## 1. 界面 / Interface：反射拿走 F，剩下 1−F 进入材料

介电基底的表面是一个粗糙的 GGX 微表面界面，用<b>一个</b> BSDF 描述（Walter 2007）。它同时有反射侧和透射侧，两侧共用同一组 D、G，再用 Fresnel 的 F 分配能量。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/) [\[2\]](https://pbr-book.org/4ed/Reflection_Models/Rough_Dielectric_BSDF)

$$
f_r(\omega_i,\omega_o)=\frac{F\,D\,G}{4\,|n\cdot\omega_i|\,|n\cdot\omega_o|}
$$

$$
f_t(\omega_i,\omega_o)=\frac{|\omega_i\cdot h_t|\,|\omega_o\cdot h_t|}{|n\cdot\omega_i|\,|n\cdot\omega_o|}\cdot\frac{\eta_o^2\,(1-F)\,D\,G}{\big(\eta_i(\omega_i\cdot h_t)+\eta_o(\omega_o\cdot h_t)\big)^2}
$$

- <b>D — 法线分布</b>：微表面法线如何分布，决定高光和折射的模糊程度。
- <b>F — Fresnel</b>：多少能量在界面反射（F），多少进入材料（1−F），并随角度变化。
- <b>G — 几何遮蔽</b>：微表面之间对入射和出射方向的遮挡。

要点：

- <b>DFG 描述的是整个粗糙界面</b>，反射侧（BRDF）和透射侧（BTDF）都用它，不只描述镜面反射。
- <b>界面反射只算一次。</b>规范指出，镜面反射项 $f^R_\text{specular}$ 出现在介电基底的三种成分里，合并同类项后只保留一份。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)
- BTDF 本来就不包含界面反射；它是同一界面上与反射互补的那部分能量（1−F）。

### 配置界面的参数

- <b>Specular Roughness／Anisotropy</b>：改变 D，并与 G 联动。介电基底和金属共用这组粗糙度。
- <b>Specular IOR、Specular Weight／Color</b>：改变 F，因此也改变进入材料的 1−F 和折射。
- <b>薄膜 / Thin Film</b>：在界面上调制 F，产生干涉色；它不是额外的一套 DFG。
- <b>涂层 / Coat</b>：叠在基底上面的第二个介电界面，有自己的 DFG 和吸收，见第 4 节。

## 2. 内部介质 / Interior Media：界面下面的几种纯态

介电基底的三种成分共享同一个顶部界面，区别只在界面下面装了什么介质。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)

| 纯态 | 界面下面的介质 | 光怎么走 | 散射函数 | 规范举例 | 主要参数 |
| --- | --- | --- | --- | --- | --- |
| 漫反射基底 / Glossy-diffuse | 极致密，可视为密度无穷大 | 进入后立刻散射，几乎在原地出射 | 界面下的 diffuse BRDF | 木头、花岗岩、混凝土、纸板、墙漆 | Base Color、Base Diffuse Roughness |
| 次表面散射 / Subsurface | 致密、强散射的均匀介质 | 多次散射后，从附近另一点出射 | BSSRDF | 塑料、大理石、皮肤、植物、食物 | Subsurface Color、Radius × Radius Scale、Anisotropy |
| 透射 / Transmission | 稀疏、半透明的均匀介质 | 折射穿过，沿路吸收，也可散射 | BTDF + 体积介质 | 玻璃、水晶、液体；有散射时如蜂蜜、乳白玻璃 | Transmission Color、Depth、Scatter、Anisotropy、Dispersion |
| 金属 / Metal | 无；导体会吸收进入的光 | 只有界面反射 | conductor BRDF | 金属 | Base Color、Specular Color |

### 次表面散射与透射：同一类物理，两套参数

- 两者都是“介电界面 + 均匀参与介质”，用吸收、散射和相函数描述。规范说，透射是对底层介质的另一种参数化，比次表面散射更适合透明用途；这些用途需要不同的参数来控制，所以拆成不同成分。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)
- 规范把 $f^T_\text{specular}$ 和 $f_\text{SSS}$ 都描述为“透射进入介质”的 lobe：前者进入透射的介质，后者进入次表面散射的介质。
- <b>区别在密度区间和参数化</b>：透射用 Color／Depth（吸收）和 Scatter（散射系数）描述稀疏介质；次表面散射用 Radius（平均自由程）和 Color（多次散射后返回的反照率）描述致密介质。
- <b>漫反射基底是次表面散射的极限</b>：平均自由程趋近 0、密度趋近无穷时，次表面散射趋近不透明的漫反射外观。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)
- 常用的 BSSRDF 近似为 $S\approx(1-F_r(\omega_o))\,S_p(r)\,S_\omega(\omega_i)$，其中 $S_\omega\propto 1-F_r(\omega_i)$。它只包含光进入和离开时的两次界面透射，不包含界面反射。[\[3\]](https://pbr-book.org/3ed-2018/Volume_Scattering/The_BSSRDF)
- 实现上，random walk 会在网格内部做体积路径追踪；dipole 等扩散模型则把它近似成 BSSRDF。OpenPBR 规定物理目标，不强制唯一算法。

### 与 Standard Volume 对照

VDB 烟雾这类 Standard Volume 遵循同一套辐射传输：吸收、散射、相函数。区别是它<b>没有介电界面</b>，密度来自不均匀的三维体素场，射线直接穿过体积并沿路积分。

| 类型 | 边界 | 介质 |
| --- | --- | --- |
| 透射 / Transmission | 网格表面的介电界面 | 均匀、稀疏 |
| 次表面散射 / Subsurface | 网格表面的介电界面 | 均匀、致密 |
| Standard Volume | 无 | 不均匀的 VDB 密度场 |

### 薄壁模式 / Thin-walled

- 透射退化成一张薄介电片，不发生厚介质折射。
- 次表面散射退化成漫反射 + 漫透射；Radius 和 Radius Scale 不再起作用。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)

## 3. 混合 / Mixing：权重是覆盖率或开关，不是物质成分

规范中的基底是嵌套混合：[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)

```txt
base-substrate  = mix(dielectric-base, metal,            base_metalness)
dielectric-base = mix(opaque-base,     translucent-base, transmission_weight)
opaque-base     = mix(glossy-diffuse,  subsurface,       subsurface_weight)
glossy-diffuse  = layer(diffuse, gloss)
```

- <code>mix</code> 是统计混合：在一个着色点或像素覆盖的区域里，按比例出现两种纯态。像素收到的光本来就按面积相加：$L_\text{pixel}=\sum_k w_k L_k$。
- 各自能量守恒、互易的 BSDF 做凸组合后，结果仍然守恒、互易；规范的白炉测试要求这些纯态的任意混合都能通过。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)
- <b>Transmission Weight 优先</b>：设为 1 时，Subsurface Weight 不再起作用。
- 规范明确说，Transmission Weight 取 0 到 1 之间的值会造成<b>物理上含糊的状态</b>，相当于叠加了两种性质不同的体积介质，所以通常应当把它当作布尔开关。[\[1\]](https://academysoftwarefoundation.github.io/OpenPBR/)
- 因此，不存在“既像玻璃又像玉石”的均匀材料；中间值只表示区域混合或过渡状态。

### 落地场景

- <b>贴图边缘与过滤</b>：Metalness 贴图大多是 0 和 1，只在油漆剥落、划痕、锈斑边缘出现中间值；远处做 mipmap 时也会被平均成小数。
- <b>区域性的清透与浑浊</b>：翡翠的玻璃种部分清透，糯种或棉絮部分浑浊。用遮罩逐区域选择透射或次表面散射，而不是整体设成 0.5。
- <b>状态过渡</b>：玻璃起雾、冰融化、金属生锈，用权重做 0→1 的过渡。
- <b>跨渲染器交换</b>：同一组参数可以在支持 OpenPBR 的渲染器之间通用，配合 USD／MaterialX 使用。

### 使用规则

- 纯材料把权重设为 0 或 1。
- 中间值只来自遮罩、贴图过滤或过渡动画。

## 4. 叠层与其他 / Layers & Extras

- <b>涂层 / Coat</b>：基底上面的第二个介电界面，有自己的粗糙度、IOR 和吸收，但不散射。Coat Weight 同样表示覆盖率。
- <b>绒毛 / Fuzz</b>：最上层的微纤维反射 lobe，有自己的模型；Fuzz Roughness 不是基底的 Specular Roughness。
- <b>自发光 / Emission</b>：材料自身发出的光，是渲染方程里的发射项 $L_e$，不属于任何 BSDF。
- <b>几何输入 / Geometry</b>：Normal、Coat Normal 等改变各 lobe 的方向输入，不是新的散射成分，本文暂不展开。

## 读一个参数时的判断顺序

1. <b>它在配置哪个界面？</b>是 Base 还是 Coat；再看它改变 D、F 还是 G。
2. <b>它在配置界面下面的哪种介质？</b>漫反射基底、次表面散射、透射，还是金属。
3. <b>它是覆盖率或开关吗？</b>例如 Metalness、Transmission Weight、Subsurface Weight、Coat Weight。
4. <b>它是叠层或其他成分吗？</b>例如 Coat、Fuzz、Thin Film、Emission。

## 参考

1. [OpenPBR Surface 规范](https://academysoftwarefoundation.github.io/OpenPBR/)
2. [pbrt v4：Rough Dielectric BSDF](https://pbr-book.org/4ed/Reflection_Models/Rough_Dielectric_BSDF)
3. [pbrt v3：The BSSRDF](https://pbr-book.org/3ed-2018/Volume_Scattering/The_BSSRDF)
4. [Houdini：OpenPBR Surface 节点文档](https://www.sidefx.com/docs/houdini/nodes/vop/mtlxopen_pbr_surface.html)

<p />
</content>
</page>
