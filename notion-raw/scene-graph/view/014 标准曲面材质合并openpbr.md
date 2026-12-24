<!-- notion-backup | exported 2026-12-22T21:53:02Z | id 4013d285472681bf98b2f88b50e4201f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681bf98b2f88b50e4201f as of 2026-11-26T16:49:23.838Z:
<page url="https://app.notion.com/p/4013d285472681bf98b2f88b50e4201f">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenPBR","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681bf98b2f88b50e4201f","名称":"标准曲面材质合并openpbr","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
标准曲面材质的本质，是在微观几何体上对半球面进行积分求解。

$$
L_o(p, \omega_o) = L_e(p, \omega_o) + \int_{\Omega} f_r(p, \omega_i, \omega_o) L_i(p, \omega_i) (\omega_i \cdot n) d\omega_i
$$

材质里调的参数（Base Color, Roughness, Metallic 等），在定义这个积分公式里的 $f_r$（BRDF，双向反射分布函数）。

与其说我们在调材质，不如说我们是在用统计学和数值积分，来近似模拟微观几何体与光子的碰撞概率。

渲染器的工作，也就是从摄像机发射射线，然后在这个曲面的交点 $p$ 处，对整个半球 $\Omega$ 上的入射光 $L_i$ 做积分。

为什么说它是个微观层面的纯几何问题？

因为现代标准曲面材质的核心是微表面理论（Microfacet Theory）。

把粗糙的表面视作由无数个完美的微小镜面（微面元）组成的纯几何体。

标准的高光 BRDF 公式长这样：

$$
f_r = \frac{D F G}{4 (\omega_o \cdot n)(\omega_i \cdot n)}
$$

这里的核心项全是纯粹的几何描述：

- <b>$D$</b><b> (法线分布函数 NDF)：</b> 纯几何概率问题。描述在微观尺度下，有多少比例的微面元法线刚好朝向能把光反射进你眼睛的方向。你调的 Roughness（粗糙度），改变的就是这个微观几何法线的散布状态。法线分布函数
- <b>$G$</b><b> (几何遮蔽函数 Geometry Function)：</b> 纯几何遮挡问题。描述这些微观的小山峰、小坑洼之间，是如何互相遮挡光线（Shadowing）和视线（Masking）的。
- <b>$(\omega_i \cdot n)$</b><b>：</b> 经典的点乘，入射光向量与法线向量夹角的余弦，用来计算几何投影面积（Lambert's Cosine Law）。

<p />
</content>
</page>
