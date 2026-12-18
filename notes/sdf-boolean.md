# SDF 与布尔

VDB 格式的 SDF 其实是 SDF 的离散的 mesh 表达：实际上用 mesh 存了一组标量场。也就是存在离散网格上的 sdf 实际上是一组集合，所以可以做集合运算交并差集，而交并差在距离场上就是逐体素取 min / max。

## 离散 SDF 是一组集合

SDF 在每个位置存"到表面的距离"，外正、内负、表面为零。"小于零"的那些体素就是物体占据的集合，所以两个物体的并、交、差，就变成两张数值表逐个体素比大小，不需要像多边形布尔那样求交线、重建拓扑。

密集 mesh 和稀疏体素八叉树都可以表示离散后的 SDF。SDF 是概念，mesh 是存储方式，两者分开看；稀疏结构只是省内存，见 [VDB 树结构](vdb-tree.md)。

## mesh 转 SDF 的三步

这是 VDB from Polygons 做的事。第一步定体素大小（voxel size），也就是 VDB mesh 的分辨率、每个体素的物理尺寸。第二步给每个体素算一个值：体素中心到多边形 mesh 表面的最近距离，体素在 mesh 外部取正，在内部取负，正好在表面上为零。第三步只算窄带（narrow band）：为了省存储，只在靠近表面的一定范围内精确计算并存储 SDF 值，离表面远的体素不存，用一个恒定的最大值代替（在 VDB 里就是 background 和 tile）。

第二步里"在里面还是外面"要靠 mesh 闭合才判得准，mesh 有洞或自交时内外会判错，见 [拓扑与 mesh 合法性](mesh-topology.md)。

## 距离场上的布尔运算

| 布尔运算 | 距离场上的运算 | 含义 |
| --- | --- | --- |
| 并集 | D = min(D₀, D₁) | 取较小距离：离任一物体更近的位置 |
| 交集 | D = max(D₀, D₁) | 取较大距离：只有同时在两个物体内部的位置才为负 |
| 差集 D₀ 减 D₁ | D = max(D₀, −D₁) | 先把被减物体反相（里外对调），再做交集 |

（原表交集一行写作"只有同时靠近两物体的位置才为负"，应是同时在两物体内部才为负，这里改正。）

VDB Combine 的 SDF Union 最简单的实现就是取最小值。例子：一个 SDF 代表水杯，一个代表流体，new_sdf = min(sdf_cup, sdf_fluid)。

VDB Combine 里的线性运算（加减、数乘、线性组合）在另一页《Gas Linear Combination & Gas Calculate & Volume Mix》里，不在本库。两个 VDB 的体素大小或变换不一样时，Combine 前要先重采样对齐，见 [VDB 节点一览](vdb-nodes.md) 里 Resample 一条。

## 平滑并集

min 在两个物体接触处会留下尖锐的折线。想要接触边缘有圆滑的弧度，就把 min 换成平滑最小值 smin，k 是平滑宽度，k 越大，过渡区越宽、弧度越大。常用两种写法。

开根号的写法（原页用的就是这个，公式在原页已乱码成"21(a+b−(a−b)2+k2)"，这里重写）：

smin(a, b, k) = ½ · (a + b − √((a − b)² + k²))

多项式写法，只在 |a − b| < k 的范围里起作用，范围外就是普通 min：

h = clamp(0.5 + 0.5·(b − a)/k, 0, 1)
d = mix(b, a, h) − k·h·(1 − h)

写成 Volume Wrangle：

```c
// 输入 0：水杯 SDF，输入 1：流体 SDF，都叫 surface，体素已对齐
float a = f@surface;
float b = volumesample(1, "surface", @P);
float k = chf("k");

float h = clamp(0.5 + 0.5 * (b - a) / k, 0.0, 1.0);
f@surface = lerp(b, a, h) - k * h * (1.0 - h);
```

VEX 里 mix 就是 lerp。平滑并集得到的已经不是严格的距离场（过渡区里梯度长度不为 1），后面要接 VDB Renormalize SDF 把它修回距离。原笔记说 OpenVDB 的 vdb::tools::sdfUnion() 提供平滑选项（原文写作 sdfUnion；OpenVDB 里对应的函数是 openvdb::tools::csgUnion()，是硬的 min，不带平滑参数，平滑并集要自己写 smin 或之后用 VDB Smooth SDF 磨边，这里改正）。原页这里有一张图，在原笔记里。

原笔记在 VDB 一览里还留了一个空标题"VDB from Polygon（平滑水杯和流体 mesh 的边缘弧度）"，意思是同一件事的另一条路：先把水杯和流体网格各自转成 SDF，再用平滑并集或 VDB Smooth SDF 磨出交界处的弧度，最后转回 mesh。

## Volume Break

volume break：SDF 和几何体做 bool 计算。用一个 SDF Volume 把多边形几何切开，SDF 里面的部分和外面的部分分成两份，常用于破碎。

> 原笔记：VDB格式的SDF其实是SDF的离散的网格表达、vdb combine （SDF boolean）、volume break、VDB 一览
