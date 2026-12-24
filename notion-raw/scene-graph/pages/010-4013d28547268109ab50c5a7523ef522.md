<!-- notion-backup | exported 2026-12-22T21:51:53Z | id 4013d28547268109ab50c5a7523ef522 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268109ab50c5a7523ef522 as of 2026-11-26T17:10:44.624Z:
<page url="https://app.notion.com/p/4013d28547268109ab50c5a7523ef522">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenPBR","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d28547268109ab50c5a7523ef522","名称":"OpenPBR","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
所有的渲染器优化包括多重重要性采样 MIS、光子映射，实际上都是在数学层面上寻找更好的概率密度函数，试图用最少的采样数量，来降低这个数值积分的方差Variance（在画面上表现为噪点）

微表面理论是计算机图形学中模拟粗糙表面光照的核心理论，通过将表面拆分为微小镜面来近似真实光照效果。

我时常疑惑为什么Base/Specular/Subsurface/Fuzz都有一个Roughness的调节，实际上这是一个概率相关的参数，调节的是不同基础底层的微表面法线朝向的概率密度分布。

选定一个微表面（面积 dA）。 朝着光源方向设计一个微小的立体角漏斗（dωi）。 计算这个漏斗里流进了多少辐射通量（入射辐射率 Li）。 根据微表面的材质属性（BRDF，比如被吸收了多少，微观粗糙度散射了多少），扣除一部分能量。把剩下的辐射通量，沿着指向摄像机的立体角漏斗（dωo）发射出去，这就是最终求解出的出射辐射率 Lo。

## OpenPBR的背景

![](https://picx.zhimg.com/80/v2-5139f497eba709fdb62d99e26647f020_1440w.jpg?source=ccfced1a)

OpenPBR 是 Adobe 与 Autodesk 在 MaterialX 技术委员会指导下合作设计的物理材质模型，基于经生产验证的 Autodesk Standard Surface 与 Adobe Standard Material。

![](https://picx.zhimg.com/80/v2-94eb4ddd54104084a0dac47c6e61cef4_1440w.png?source=ccfced1a)

和 OpenUSD 一样，OpenPBR 的定位仍然是描述（Description），只记录场景中物体的材质参数。材质参数作为输入，最终由 Hydra 接口读取；渲染器负责完成具体的光照积分、BSDF 求值、重要性采样等渲染方程相关运算。当然，也可以使用加、减、乘、除、Remap、Noise、Frame 等节点进行参数衰减或纹理遮罩，也就是制作程序化材质。这些运算直接使用 MaterialX 提供的节点，但这样会与原有的 VOP 运算重复。

MaterialX 的运算由渲染器开发者自行选择底层函数，只要表面参数保持一致即可。因此，这套底层运算和 vexfunction 一样，使用了 coremath。

OpenUSD 说到底，是尽可能将描述与计算分离，但又不能完全归为描述，因为 scatter、程序化材质等操作仍涉及计算。

从 OpenUSD 的代码来看，它是一种纯粹的声明式语言，同时包含面向对象语言的全部操作：scheme 就是一个类，variant 就是变体，并具备封装、继承和多态等特性。

---

## OpenPBR的结构

OpenPBR的结构很简单，基础底层/涂层/柔化，而基础底层又分电介质和金属。

金属的反射由复折射率决定且没有漫反射，电介质则有光泽漫反射和基于菲涅尔方程的镜面反射。

物理上并不存在50%金属和50%电介质的单体物质，在真实物理世界中，物质要么是导体，要么是绝缘体。出于美术考量，OpenPBR允许基础底层在这两者之间进行0到1的连续混合，这也是为什么Base参数栏同时出现了metalness和diffuse。

OpenPBR把材质抽象成可组合的九个slabs再用两个operator（layer+ mix），这是基于辐射度学的，辐射度可以线性叠加。

所有 slab 在光学上都用 BSDF + 体介质参数严格定义，确保能量守恒 & 互易性。

- metalness\_ 0‑1 插值 metal & dielectric；
- <i>transmission\_weight</i> 决定透射比例并自动联动 IOR；
- <i>coat</i>、<i>fuzz</i>、<i>thin‑film</i> 均是「加一层」而非“换一套”BSDF；
- 参数范围有限制，防止走到非物理区间 。

![](https://pica.zhimg.com/80/v2-709ed86feb1a70779c794bc7dbc677dd_1440w.png?source=ccfced1a)

metalness-roughness工作流，specular的定位。

为什么镜面反射要搞出三种参数来控制？反复封装看起来不合理，实际上是为了解决美术生产的需求，用美术的绘制手段来作假。例如roughness贴图是为BRDF提供预先绘制好的参数。而烘焙贴图是将原本需要实时计算的结果（如光照或高模细节）提前计算并存储为贴图，在渲染时作为输入参数使用，当然这属于游戏贴图的手段了。

- 基础底层：由金属或电介质混合而成。基础底层的界面（电介质或金属）会产生主镜面反射光方向分布球。电介质基体表示下面三个成分中的一个，它们可以混合统计：

1. 光泽-漫反射：具有不透明内部介质的电介质，例如木材、混凝土、纸板和墙漆。
2. 次表面：具有高散射内部介质的电介质，例如塑料、大理石、皮肤、植物和食物。
3. 半透明基础：具有半透明内部介质的电介质，例如玻璃、晶体和液体。

- 涂层：一种可选的电介质层，它可能具有吸收介质，用作基础底层上的涂层。该涂层的电介质界面提供一个次镜面反射光方向分布球。
- 柔化：一个可选的层，表示微纤维（如细发、桃毛、纺织股线和灰尘粒子）在其他所有对象上的反射。

---

## 公式层：metal / specular / thin-film 参数组

### 1. 渲染方程的骨架

OpenPBR 仍然严格服从经典的路径积分方程（Path Integral）：

$$
L_o(\omega_o)=\int_{\Omega}\!f_r(\omega_i,\omega_o)\,L_i(\omega_i)\,\cos\theta_i\,d\omega_i
$$

这里的核心在于 BSDF $f_r$ 的构成。一块典型的 OpenPBR 材质表面被拆分成若干个 BSDF Lobe（漫反射、基底镜面、薄膜修正镜面、外层 Coat 镜面、Fuzz 散射等）。<b>metal / specular / thin-film</b> 三组参数控制的是<b>基底镜面 Lobe</b>。

### 2. 微表面镜面 Lobe 的基本公式

所有镜面 Lobe 都采用 Cook–Torrance 微表面模型：

$$
f_\text{spec}(\omega_i,\omega_o)=\frac{D(h)\;F(\omega_i,h)\;G(\omega_i,\omega_o)}{4\,(n\cdot\omega_i)\,(n\cdot\omega_o)}
$$

- <b>NDF (D项)</b>：默认 GGX 分布。
- <b>Fresnel (F项)</b>：分为金属与介质两套公式（即下文的 metal 与 specular 组）。
- <b>几何遮蔽 (G项)</b>：与 GGX 匹配的 Smith-GGX。

### 3. metal 参数组 —— 导电体 Fresnel 的 "F82-tint" 模型

当 <code>base_metalness = 1</code> 时，基底走<b>导电体（金属）</b>分支，采用 Adobe 引入的 <b>F82-tint Fresnel 近似</b>，解决纯 Schlick 无法准确描述金属边缘色彩的问题：

$$
\mathbf{F}_{\text{metal}}(\mu) = \mathtt{specular\_weight}\;\bigl[\mathbf{F}_{\text{Schlick}}(\mu) - \Delta_{82}(\mu)\bigr]
$$

$$
\mathbf{F}_{\text{Schlick}}(\mu) = \mathbf{F}_0 + (1 - \mathbf{F}_0)(1 - \mu)^5, \quad \mathbf{F}_0 = \mathtt{base\_weight} \cdot \mathtt{base\_color}
$$

$$
\Delta_{82}(\mu) = \frac{\mu(1-\mu)^6}{\bar{\mu}(1-\bar{\mu})^6} \bigl[\mathbf{F}_{\text{Schlick}}(\bar{\mu}) - \mathbf{F}(\bar{\mu})\bigr], \quad \bar{\mu}=\tfrac{1}{7}, \quad \mathbf{F}(\bar{\mu}) = \mathtt{specular\_color} \cdot \mathbf{F}_{\text{Schlick}}(\bar{\mu})
$$

- <code>specular_color</code>：给出 $82^\circ$ 近掠角反射率的额外色调（Tint）。
- <code>specular_weight</code>：整体开关或缩放 Fresnel 反射。
- <code>specular_roughness</code>：转换为 GGX 粗糙度 $\alpha$。

<b>物理原理</b>：金属没有单一的 IOR，而是复折射率。F82-tint 用两段颜色（法线方向的 $\mathbf{F}_0$ 与 $82^\circ$ 掠角的 Tint）替代复数 IOR 计算，既允许艺术化控制金属边缘泛色，又保证 Schlick 曲线顶端不会被拉高到破坏能量守恒的值。

### 4. specular 参数组 —— 介质 Fresnel 与 IOR 调制

当 <code>base_metalness < 1</code> 时，基底被视为<b>电介质</b>，基础反射率由 <code>specular_ior</code> 算出：

$$
F_s(\mu) = \left|\frac{1-\eta}{1+\eta}\right|^2, \quad \eta = \frac{n_\text{base}}{n_\text{ext}}
$$

再用 <code>specular_weight</code> 对 IOR 做一次<b>重标定 (Remapping)</b>：

$$
\eta' = \frac{1+\epsilon}{1-\epsilon}, \quad \epsilon = \operatorname{sgn}(\eta-1)\sqrt{\mathtt{specular\_weight}\;F_s}
$$

用新的 $\eta'$ 重算角度依赖的 Fresnel。

- <code>specular_color</code>：对 $F_s$ 做 RGB 染色（例如带色的镀膜玻璃）。
- <code>specular_roughness</code> / <code>specular_roughness_anisotropy</code>：控制 GGX 的各向同性或各向异性粗糙度 $\alpha$。

<b>物理原理</b>：介质 Fresnel 曲线的形状由物理严格限定。这种方法保持曲线形状不变，只通过重解 IOR 把整条曲线沿纵轴缩放，比直接把 Schlick 和颜色相乘更符合光学行为，不破坏能量守恒。

### 5. thin-film 参数组 —— 波干涉叠加到 Fresnel

可以在金属或介质基底上再叠加一层<b>极薄（微米级）的介质膜</b>，使用 Belcour–Barla 模型，把虹彩（Iridescence）直接写入 Fresnel 项：

- <code>thin_film_weight</code>：$0-1$ 的覆盖率（常接 Mask 贴图控制厚度渐变或褪色）。
- <code>thin_film_thickness</code>：物理厚度 $d$，决定干涉条纹间距。
- <code>thin_film_ior</code>：薄膜折射率 $n_f$，决定峰值色调。

简化后的干涉公式：

$$
F_{\text{film}}(\lambda,\mu) = \frac{F_{12} + F_{23} + 2\sqrt{F_{12}F_{23}} \cos\!\bigl(\tfrac{4\pi n_f d\,\mu}{\lambda}\bigr)}{1 + F_{12}F_{23} + 2\sqrt{F_{12}F_{23}} \cos\!\bigl(\tfrac{4\pi n_f d\,\mu}{\lambda}\bigr)}
$$

$F_{12}$、$F_{23}$ 分别是薄膜上、下界面的单次 Fresnel 反射率。工程实现中这部分折算为对 $F$ 的波长依赖调制，再乘进微表面公式。

<b>物理原理</b>：单层薄膜内部多次反射与透射，不同波长因光程差发生相长或相消干涉，改变光谱分布。膜极薄，不引入新的法线分布或遮蔽，因此<b>不改变 D 项和 G 项，只影响 F 项</b>。

### 6. 小结

- <b>metal 组</b> → Fresnel $F$ 采用导电体 F82-tint 模型，粗糙度照 GGX 映射。
- <b>specular 组</b> → 介质 Fresnel $F$ 的基准 IOR、色调与能量缩放。
- <b>thin\_film 组</b> → 在<b>同一个</b> $F$ 项上叠加波干涉调制，产生虹彩。

三者都“插”在微表面镜面公式的 $F$ 位置，$D$ (GGX) + $G$ (Smith-GGX) + 分母 $4(n\cdot\omega_i)(n\cdot\omega_o)$ 的骨架始终不变。
</content>
</page>
