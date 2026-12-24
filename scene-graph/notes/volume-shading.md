# Volume 着色：Standard Volume 与 Whitewater
<!-- refs: 4 -->

渲染器不是把 Volume 的格子一个个画成小方块，而是把网格当成一个连续函数来采样，"格子只是存储方式，不是显示方式"。Volume 着色就是沿一条光线一路采样这个连续函数：每走一步，按吸收和散射扣掉一部分透射率，再把这一步散射进来的光和自发光乘上当前透射率加进像素。Standard Volume 的参数（吸收、散射、相函数、发光）、Pyro 的曲线映射、白水的两层叠加，都是在定义这一步里加什么、扣什么。

> 【按建议先定】Gas Dynamics 的渲染页是否接收、放在哪；这里先按建议把"渲染器如何渲染烟雾体积"并进开头、"Karma Pyro Shader 的曲线映射"做成"Pyro 着色"一节，你要改就说。

## 一条光线一步一步怎么算

先看渲染器沿一条光线实际做的事，写成流水线（补写）：

```txt
T = 1, L = 0                                    # 透射率从 1 开始，像素亮度从 0 开始
for t in 0, Δt, 2Δt, … , D:                      # 光线在 Volume 里走过的距离，走几十到几百步
    x      = ray(t)
    ρ      = sample(density, x)                  # 周围 8 个体素三线性插值，不是取所在格子的值
    σa, σs = ρ · absorption, ρ · scattering      # 系数单位 m⁻¹
    σt     = σa + σs
    Ls     = Σ_lights p(ω′, ω) · L_in(x, ω′)     # 从灯那边散射到视线方向的光，L_in 自己也要往灯走一段算透射率
    L     += T · (σs · Ls + σe(x)) · Δt          # 这一步散射进来的光 + 自发光，乘上前面累积的透射率
    T     *= exp(−σt · Δt)                       # 再扣掉这一步的吸收和散射
    if T < 很小: break                           # 后面的东西已经看不见了
pixel = L + T · background
```

把 Δt 取到无穷小，就是原页的核心方程。原页的写法插了换行标签、花括号结构也坏了（原文写作带 underbrace 的 LaTeX，中间夹着 `<br />`，这里改正），用纯文本重写：

```txt
L(x, ω) = ∫₀ᴰ T(t) · σs(t) · ∫S² p(ω′, ω) · L_in(t, ω′) dω′ dt    # 散射贡献
        + ∫₀ᴰ T(t) · σe(t) dt                                       # 自发光贡献

T(t) = exp(−∫₀ᵗ σt(s) ds)，σt = σa + σs
```

原页的话："体积着色不是单一事件，而是沿光线路径积分（光在路径中不断与介质相互作用）。最终光强 = 散射贡献 + 自发光贡献。"T(t) 就是流水线里那个一路乘下来的 T：光从 t 处走到相机还剩多少，按指数衰减吸收（Beer–Lambert）累积。控制各向异性的是散射积分里的相函数 p(ω′, ω)：里面那层 ∫S² p(ω′, ω)·L_in dω′ 决定散射方向的分布。

## 格子只是存储方式，不是显示方式

你在 Gas 库里问过："为什么pyro的网格存储的是一格子一格子的，渲染出来确实很丝滑没有锯齿的边缘"。原页给了四个原因。

第一是插值，格子之间是连续的。渲染时光线穿过体积，在任意位置采样密度，这个位置通常落在几个体素中心之间，渲染器用周围 8 个体素做三线性插值（有的支持更高阶的滤波）。所以采到的密度在空间里平滑变化，不会出现"这一格 0.3、下一格突然 0.8"的台阶。如果把体积滤波设成最近邻（box、宽度很小），就能看到一块块的方格感，这时候格子的真面目才会露出来。

第二，烟本身就没有硬边。锯齿出现在"突变"的地方。烟的密度从浓到淡逐渐衰减，模拟里的平流和扩散又会进一步把它抹平，所以插值很容易把它表现得很顺。液体正好相反：它有一个锐利的界面，直接在网格上插值会糊或者出台阶，所以 FLIP 要先转成 level set 再变成表面（见 Gas Dynamics 的自由液面与窄带页）。

第三，体积积分在做平均。一条光线会在体积里采几十到几百个样本，累积透射率和散射光，每个像素的颜色是沿途很多次采样的加权结果，本身就带很强的平滑作用。再加上像素滤波、每像素多次采样和运动模糊，单个体素的边界基本不可能显现出来。

第四，体素通常比像素小或差不多大。以常见的分辨率，一个体素投影到屏幕上往往不到几个像素。只有镜头贴得很近、体素分辨率又低的时候，才会看到"糊"或者"块状"，而且通常先看到的是糊（插值把细节抹平），而不是锯齿。

什么时候会穿帮：分辨率太低时烟会像一团棉花，缺少细节；镜头贴近烟的边缘时，偶尔能看出体素的格子纹理。前者靠提高分辨率或上采样解决，后者在渲染器里把体积滤波换成更宽的钟形（Gaussian）或三次滤波通常就能抹掉。插值本身的理论在 Geometry Context 的 Volume 笔记里。

## 参数：吸收、散射、相函数、发光

体积着色基于辐射传输方程（Radiative Transfer Equation），核心包含三个过程：

| 过程 | 含义 | 着色器对应 |
| --- | --- | --- |
| 吸收（Absorption） | 光强随路径减少 | 吸收系数 σa（absorption coefficient） |
| 散射（Scattering） | 光线改变传播方向 | 散射系数 σs + 相函数（Phase Function） |
| 自发光（Emission） | 材质内部发光 | 发光分布函数 EDF |

能量损失来自两个系数：吸收系数控制光被吸收的概率，散射系数控制光被随机散射的概率，二者单位都是 m⁻¹，也就是每走一米发生一次的期望次数。它们在流水线里乘上 density，所以 density 越大、这一步扣掉的透射率越多。

体积分布函数（Volume Distribution Function, VDF）描述参与介质中光的散射分布。原页写"VDF 总是归一化——对所有方向积分为 1.0，只控制光线改变方向的概率，不改变能量总量"，这句说的其实是相函数：相函数 p 对所有方向积分为 1，只决定散射后往哪个方向走、不改变能量；VDF 除了相函数还带着吸收和散射系数，能量损失正是它管的（原文把相函数的性质写在了 VDF 上，这里改正）。

相函数是定义在球面上的函数（输入方向 ω′、输出方向 ω），可以用球谐函数（Spherical Harmonics）展开表示；BRDF 表示各向异性反射时也可以在角度空间里用球谐函数展开。MaterialX 用的是单参数前后向相函数（Henyey-Greenstein），一个 anisotropy 参数就够：−1 是全部往回散（后向），0 是各向同性，+1 是全部往前散（前向）。烟和云一般偏前向，所以逆光看烟边会亮（补写）。

体积自身也可以发光，用发光分布函数（Emission Distribution Function, EDF）。体积发光的单位是 W·m⁻³·sr⁻¹，和面光源 EDF 的单位（W·m⁻²·sr⁻¹）不同（原文单位写成被 $ 包进中文括号的残缺公式，这里改正）：体积发光是"每走一米加多少辐射亮度"，沿光线积分一段长度才变成像素上的亮度，所以多一个 m⁻¹（补写）。这个单位是否和 MaterialX 规范原文一致（待查）。

MaterialX 里和体积有关的几种类型：

| 类型 | 作用 |
| --- | --- |
| VDF | Volume Distribution Function（体积散射函数） |
| EDF | Emission Distribution Function（体积或表面发光函数） |
| volumeshader | 完整的体积着色器，最终被渲染器调用 |
| BSDF / surfaceshader | 可与 VDF 叠加形成"表面 + 内部介质"结构 |

两个 VDF 节点：

| 节点 | 关键输入 | 物理意义 |
| --- | --- | --- |
| `absorption_vdf` | absorption (color3) | 纯吸收介质；RGB 通道分别给出每米吸收率，典型用来模拟透明但有颜色的液体或烟雾 |
| `anisotropic_vdf` | absorption (color3)、scattering (color3)、anisotropy (float) | 用单参数前后向相函数；anisotropy（−1～1）控制后向散射、各向同性或前向散射 |

Standard Volume 和材质里的透射、次表面散射是同一套辐射传输（吸收、散射、相函数），区别只在边界和介质：透射和次表面有 mesh 表面的介电界面、内部介质均匀，Standard Volume 没有界面、密度来自不均匀的 VDB 场，射线直接穿过体积沿路积分。三行对照表在 [OpenPBR 的参数结构](openpbr.md)。表面材质那边的积分和抽样见 [材质在算什么](material-integral.md)。

## Pyro 着色：曲线映射

用 Source Range 选定一段温度，映射到曲线的横轴上，再用曲线高度决定这段温度的亮度或颜色。

你录的原话："曲线跟这个 temperature 的值。 source range 从左到右会根据我输入的这个值去 temp 把 temperature 场这一这一排的数组给映射进去。如果说它 temperature 场它高于二，那我这个场就映射不到，那我这个曲线就映射不到了。"整理成一句：Source Range 把一段温度映射到曲线横轴，超出最大值（这里是 2）的温度在曲线上没有自己的位置。下面一节会写清楚，"映射不到"不等于不发光：高于最大值的温度被钳到最右端，仍然发光，只是彼此没有亮度差别。

原页嵌了一个你做的 Source Range 交互图（pyro_ramp_source_range_mapping.html），在原页里，这里看不到；下面第二张图按这页的说法重画了一个。

调曲线：

- 高温更强：拉高右边
- 低温更弱：压低左边
- 中温更亮：抬高中间
- 火变细：左端压到 0，或提高 Source Range 最小值

Source Range：曲线两端对应 Source Range 这两个固定数值，不是每帧场的最小值和最大值，不会自动归一化。范围固定，同一温度在每帧才是同一亮度，火变冷时自然变暗。

- 高于最大值：钳到最右端，仍然发光，但彼此没有亮度差别
- 低于最小值：钳到最左端，最左端高度为 0 时不发光
- 最大值设太大：曲线右段用不到，调了没反应
- 最大值设太小：高温全被钳平，火芯糊成一片

最大值用 Compute Range（Pyro Bake Volume / Pyro Solver SOP）查，它只算当前帧，要多看几个关键帧；也可以用 Volume Reduce。最小值不必照抄，按想要的火焰边缘调。

补充三条。设计目的是模拟和外观分开，改曲线不用重新模拟；Pyro 的 temperature 通常不是真实开尔文温度。映射出的 Le 是体积发光系数，像素亮度还要沿光线累加，并受透射率影响：L = ∫ T(s)·Le(x(s)) ds，就是上面核心方程的自发光那一项，也就是流水线里的 σe(x)。Blackbody 模式下颜色不走 ramp；Planck Blackbody 高温时功率增长很快，可能要压低强度。火盆工程（pcgfire）里调的就是这一套。

## Whitewater：同一个采样点叠两层

核心思路新旧通用：白水粒子先栅格化成 density 体积，再按体积渲染，"不是粒子一套 shader、体积一套 shader"。同一个体积采样点上叠加两层：体积层是散射 + 吸收，给出雾状、透光、厚度感；反射层是用 gradient 当法线的光泽反射，给出泡沫表面的高光。Density 控制体积的不透明度和厚度（主导雾化感）；Gradient 是因为"体积里本来没有表面法线"，用 density（或 SDF）的梯度方向充当法线，反射层才有高光。白水粒子从哪来（FLIP 白水）留在 Gas Dynamics 的白水笔记里，梯度怎么求的理论见 Geometry Context 的 Volume 笔记。

旧版是 Basic Whitewater（VEX，Mantra / Karma CPU）：`volumeshadercore1`（Volume Shader Core）负责体积层，density 控制雾化与不透明度；`pbrreflect1`（PBR Non-Metallic）负责反射层，法线接 gradient。Karma XPU 不能用。

新版是 Karma Whitewater VOP（原文写"H21 起"，版本待查；MaterialX）。一个节点把体积层和反射层合在一起，输出 `volumeshader`，接 volume material；Karma CPU 和 XPU 都能用，有 Karma Whitewater Material 预设可一键生成。输入：

- Absorption / Scattering：物理系数（单位 m⁻¹），可按 RGB 分别设；density 不再直接接入，要自己乘到这两个系数上
- Anisotropy：−1～1，负值后向散射，正值前向散射，0 均匀；超过 ±0.8 容易出 fireflies（经验值，待查）
- Reflect Color / Reflect Roughness：反射层染色和粗糙度（没有旧版 PBR Non-Metallic 的 IOR / 界面反射比（Fresnel）等参数）
- Gradient：世界空间法线，只给反射层用

新旧对比：

|  | 旧 Basic Whitewater | 新 Karma Whitewater |
| --- | --- | --- |
| 体系 | VEX | MaterialX |
| 渲染器 | Mantra / Karma CPU | Karma CPU / XPU |
| 体积参数 | density × opacity/scale | absorption / scattering 系数 + anisotropy |
| 反射层 | PBR Non-Metallic（参数多） | 只有 reflect color / roughness |
| 法线来源 | gradient | gradient（不变） |

搭建要点：SOP 里准备好两个场，density（标量 VDB）和 gradient（矢量 VDB，可用 VDB Analysis 对 density 或 SDF 求梯度）；材质里读入 density 乘到 scattering / absorption 上，gradient 接到 Gradient 输入。

放回上面的流水线看，新版"density 要自己乘到系数上"就是那一行 σa, σs = ρ·absorption, ρ·scattering 交给你自己连；反射层是在同一个 x 上多加一项按 gradient 当法线算的镜面反射（补写）。

> 原笔记：Standard Volume、Whitewater Shader、渲染器如何渲染烟雾体积、Karma Pyro Shader 的曲线映射
