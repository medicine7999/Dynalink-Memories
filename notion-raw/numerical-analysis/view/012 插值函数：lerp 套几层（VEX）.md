<!-- notion-backup | exported 2026-12-22T21:51:06Z | id 4063d285472681e5b130efc23ee09d02 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4063d285472681e5b130efc23ee09d02 as of 2026-11-04T04:20:18.008Z:
<page url="https://app.notion.com/p/4063d285472681e5b130efc23ee09d02">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4063d285472681e5b130efc23ee09d02","主题":"微积分·插值·逼近","名称":"插值函数：lerp 套几层（VEX）"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<callout icon="💡" color="blue_bg">
核心想法：VEX 里所有插值类函数，都是 lerp 套几层，或者在几个方向上各做一次 lerp。名字不同，动作相同。
</callout>

合并自 Fit Mix Lerp、B 样条 术语修正两篇，并修正了原文错误。上位概念（插值 vs 逼近 vs 加权平均）见 <mention url="https://app.notion.com/p/4013d285472681798071e131168cf67a">插值 加权平均 逼近 术语修正</mention>。相关：<mention url="https://app.notion.com/p/1e13d285472681ea87fec9eac88d2f3a">Ramp</mention> · <mention url="https://app.notion.com/p/1e03d2854726806896ccf261d0f80add">Gas Linear Combination & Gas Calculate & Volume Mix</mention>

## 1. 核心动作：lerp / invlerp / fit

$$
lerp(a, b, t) = a + t(b - a) = (1-t)\,a + t\,b
$$

- 几何：在 a、b 的连线上，走 t 的比例。lerp 这个名字就是 linear interpolation 的缩写。
- <code>invlerp(a, b, x) = (x − a)/(b − a)</code>：反过来，已知位置求比例 t。
- <code>fit(x, omin, omax, nmin, nmax) = lerp(nmin, nmax, invlerp(omin, omax, x))</code>，并把结果钳制在新区间内。
  - <code>efit</code> 不钳制，可以外推。
  - <code>fit01</code> / <code>fit10</code> / <code>fit11</code> 只是把输入区间固定成 (0,1) / (1,0) / (−1,1)。
- VOP 里的 Mix 就是 lerp。

<b>成本</b>

- lerp：先算 b − a（一次减法），再算 a + t·(b − a)（一条 FMA）。只有 b − a 预先算好时，才是单条 FMA。
- fit：两次减法 + 一次除法 + 一条 FMA + clamp（min/max）。除法的延迟是乘加的数倍，是 fit 的主要开销。输入区间是常量时，可以预先算好 1/(omax − omin)，把除法换成乘法。
- 浮点小细节：<code>a + t(b−a)</code> 在 t = 1 时不一定精确等于 b；<code>(1−t)a + tb</code> 两个端点都精确，但多一次乘法。

## 2. 一维：值 → 值的曲线

为什么要分段：如果用一个高次多项式一次穿过所有点，曲线会剧烈上下振荡（龙格现象）。所以改成每两个相邻点之间用一段低次多项式，再拼起来，这就是样条插值。

按每段多项式的次数分级：

| 次数 | 例子 | 连续性 |
| --- | --- | --- |
| 0 | Constant / step | 跳变 |
| 1 | lerp、fit、Linear ramp、lspline | 单段本身光滑；多段拼起来是折线，拐角处只有 $C^0$ |
| 3 | smooth、Catmull-Rom、Hermite、B-spline ramp | 段内光滑；拼接处 $C^1$（Catmull-Rom / Hermite）或 $C^2$（B 样条） |

<b>smooth（smoothstep）</b>

- <code>smooth(min, max, x)</code>：先 invlerp 得到 t，钳制到 \[0,1\]，再套 $3t^2 - 2t^3$。VEX 里没有叫 smoothstep 的函数，对应的就是 smooth。
- 它是三次 Hermite 的特例。三次 Hermite 的一般形式（端点 $P_0, P_1$，切线 $M_0, M_1$）：

$$
P(t) = (2t^3-3t^2+1)P_0 + (t^3-2t^2+t)M_0 + (-2t^3+3t^2)P_1 + (t^3-t^2)M_1
$$

- 取 $P_0=0,\ P_1=1,\ M_0=M_1=0$，就得到 $3t^2 - 2t^3$。

<b>多段曲线函数</b>

- <code>lspline</code> / <code>lkspline</code>：折线。
- <code>cspline</code> / <code>ckspline</code>：Catmull-Rom。
- <code>spline</code> / <code>kspline</code>：可以选 basis。
- <code>chramp</code>：曲线来自 Ramp 参数。
- 名字带 k 的版本可以自己指定每个 key 的位置；不带 k 的，key 均匀分布。

<b>求值三步</b>（所以不只是加减乘）

1. 找 t 落在哪一段：比较 / 二分查找，有分支。
2. 把 t 归一化到这一段的 \[0,1\]：一次 invlerp，含除法。
3. 算这一段的三次多项式：一般用 Horner 形式 <code>((a·t + b)·t + c)·t + d</code>，三条 FMA，而不是逐项算 $t^2$、$t^3$。

注意：不是所有 ramp 类型都经过 key，哪些算插值、哪些算逼近，见 <mention url="https://app.notion.com/p/4013d285472681798071e131168cf67a">插值 加权平均 逼近 术语修正</mention> 第 2 节。

## 3. 嵌套 lerp → 曲线

"样条"这个词来自造船：木匠把一根有弹性的木条卡在几颗钉子之间，弯出光滑的船体线条，这根木条就叫样条。

### 3.1 Bézier：de Casteljau 算法

三个控制点 A、B、C：

1. P1 = lerp(A, B, t)
2. P2 = lerp(B, C, t)
3. P = lerp(P1, P2, t)

P 走出的轨迹就是<b>二次 Bézier</b>。四个点套三层，就是三次 Bézier。

- 曲线经过首尾两点，不经过中间的控制点，中间点只是把曲线"拉"过去。
- 问题：一段 Bézier 里，每个控制点都影响整条曲线（全局影响）。控制点一多，次数就高，难以控制。

### 3.2 B 样条：de Boor 算法

- 也是嵌套 lerp。区别在于：每一层、每一对点用的比例不是同一个 t，而是由节点向量算出来的 $(t - u_i)/(u_j - u_i)$，这本身就是一次 invlerp。
- <b>局部控制从哪来</b>：每个基函数只在少数几段节点区间上不为零（紧支撑），所以一个控制点只影响附近几段，动它不会牵动整条曲线。
- 节点向量决定在哪里分段。节点重复（重数增加）会降低该处的连续性；首尾节点各重复 degree + 1 次（clamped），曲线就会经过首尾控制点。
- 三次 B 样条段与段之间 $C^2$ 连续，一般不经过控制点（逼近）。

### 3.3 NURBS

- R 是 Rational（有理）：每个控制点带一个权重 w。
- 做法：把 (wx, wy, wz, w) 当成 4D 点，照样做 de Boor，最后再除以 w。
- 多出来的这一步除法，让 NURBS 能精确表示圆和圆锥曲线，这是普通 B 样条做不到的。

### 3.4 术语：次数 vs 阶

- degree（次数）= 多项式的最高次幂。
- order（阶）= degree + 1。
- 线性 = degree 1 = order 2；三次 = degree 3 = order 4。
- Houdini 曲线参数里的 Order 是"阶"：Order 4 = 三次曲线。
- 中文"一阶 / 二阶"经常被混用，笔记里用"一次 / 三次"指 degree 更不容易出错。

## 4. 几何体上的插值：primuv

<code>primuv(geo, attr, prim, uvw)</code>：在一个 prim 内，按参数坐标取属性值，内部按 prim 类型插值。常和 <code>xyzdist</code> 配合：xyzdist 找到最近的 prim 和 uv，primuv 再取那里的属性。

- <b>线</b>
  - polyline：先由 u 找到在哪一段，段内做 lerp。u 默认按段数等分，不是按弧长；需要弧长参数时用 <code>primuvconvert</code> 转换。
  - NURBS / Bézier 曲线：就是第 3 节的求值。
- <b>面</b>
  - 三角形：重心坐标 $(1-u-v)A + uB + vC$，可以看成两次 lerp。
  - 四边形：双线性。先沿 u 方向做两次 lerp，再沿 v 方向做一次，一共三次。
- <b>体</b>
  - volume 采样（<code>volumesample</code>）：三线性，4 + 2 + 1 = 7 次 lerp。
- <code>uvsample</code>：按 UV 属性（纹理坐标）找到位置再插值。<code>prim_attribute</code> 是 primuv 的旧写法。

### USD 的 interpolation：和 primuv 讲的是同一件事

USD 里每个 primvar（法线、UV、颜色等）都带一个 <code>interpolation</code> 标记。这个标记同时回答两个问题：值存在哪儿，以及在面内部怎么插值。Houdini 的四种属性类型和它一一对应：

| Houdini 属性存在 | USD interpolation | 在面内部怎么取值 |
| --- | --- | --- |
| detail | constant | 整个物体一个值，不插值 |
| prim | uniform | 每个面一个值，面内不变 |
| point | vertex | 角点共享一个值，面内插值（三角形用重心坐标，四边形用双线性） |
| vertex | faceVarying | 每个面的每个角各存一个值，面内同样插值，但相邻面在共享点上可以取不同的值 |

两个常见的例子：

- <b>硬边法线</b>：同一个点在两个面里需要不同的法线，所以 N 要存在 Houdini 的 vertex 上，导出后对应 faceVarying。存在 point 上就只能是平滑法线。
- <b>UV 接缝</b>：道理相同，同一个点在接缝两侧有两套 UV，所以 uv 通常是 vertex 属性，也就是 faceVarying。

USD 里还有一个 <b>varying</b>，它和 vertex 的区别要放到细分曲面或曲线上才看得出来：

- <b>vertex</b>：按表面自己的基函数插值。细分曲面就按细分规则走，B 样条曲线就按 B 样条走，对应第 3 节。
- <b>varying</b>：不管表面是什么类型，一律只做线性或双线性插值，对应第 1 节的 lerp。

所以这张表就是第 4 节的另一种说法：先看值存在点、角还是面上，再决定在面内套几层 lerp。

## 5. 旋转：slerp

- 两个四元数直接 lerp，结果长度会变，转动速度也不均匀。
- <code>slerp</code> 沿球面上的大圆走，转速恒定。<code>slerpv</code> 对两个向量做同样的事。

## 一句话总结

fit = invlerp + lerp；曲线 = 分段 + 每段多项式（或嵌套 lerp）；几何体上的插值 = 在 1 / 2 / 3 个方向上各做 lerp。

## 不同领域的叫法

| 数学本体 | 名称A（数学/数值分析系） | 名称B（计算机图形/物理模拟系） | 名称C（机器学习/信号处理系） | 备注 |
| --- | --- | --- | --- | --- |
| 线性插值函数 | 线性插值函数（Linear Interpolation） |  |  | 一次 B 样条（degree 1，Linear B-Spline） |
</content>
</page>
