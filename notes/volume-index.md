# Volume 的索引坐标与 VEX

Volume 的每个体素有两套坐标：整数索引 (i, j, k) 和空间位置 @P，两者之间只差一个仿射变换。邻居由索引给出，i±1、j±1、k±1 就是左右前后上下，不需要像 Point Cloud 那样查找，也不需要像 mesh 那样读连接表，见 [几何体的三类数据结构](structures.md)。

## 索引和位置

体素数据基于规则的三维笛卡尔网格，沿轴对齐。每个体素用整数索引 (i, j, k) 表示，对应 x、y、z 方向的格点位置，索引构成离散、等间距的格点阵列。内存里体素只认 (i, j, k)，通过仿射变换 T 映射到真实坐标：

p = T · (i, j, k, 1)

T 里包含原点偏移、体素尺寸（voxel size）和可选的旋转。映射之后，就可以用笛卡尔坐标下的各种函数。Volume 图元自己也带一个点和一个变换矩阵，就是用来存这个 T 的。

在 Volume Wrangle 里 @P 是当前体素中心的位置，仍然是一个三维向量，照样可以参与几何或场运算：length(@P) 是到原点的距离，normalize(@P) 得到方向，distance(@P, some_position) 是两点间的欧氏距离。这些运算不依赖几何是不是"点类型"，只依赖 @P 这个三维坐标值。

@P 默认是当前几何的本地空间（对象的局部坐标系），不是世界坐标。在 SOP 里直接访问 @P，拿到的是这份几何在所属对象里的局部坐标，原点 (0,0,0) 对应对象的变换原点，不是世界原点。

## VEX 函数速查

```c
// 按位置采样（三线性插值），标量场：density、temperature、mask 等
float dens = volumesample(0, "density", @P);

// 按位置采样，向量场：速度、力、位移
vector vel = volumesamplev(0, "vel", @P);

// SDF 也是一个普通标量 Volume，直接用 volumesample 采，外正内负
float dist = volumesample(1, "surface", @P);

// 标量场的空间梯度；对 SDF 来说就是法线方向
vector grad = volumegradient(0, "density", @P);

// 按整数索引读值（不插值）
float d = volumeindex(0, "density", set(ix, iy, iz));
vector v = volumeindexv(0, "vel", set(ix, iy, iz));

// 索引 → 位置
vector pos = volumeindextopos(0, "density", set(ix, iy, iz));

// 位置 → 索引（返回 vector，要整数时自己转 int）
vector idx = volumepostoindex(0, "density", @P);

// 每个轴的体素数 {nx, ny, nz}，常用来算步长或遍历网格
vector res = volumeres(0, "density");
```

原速查卡有几处写错，上面已改正：原文写作 volumesampleSDF(0, @P)，VEX 没有这个函数，SDF 用 volumesample 采它所在的 Volume（Houdini 的 SDF Volume 常叫 surface）；原文写作 int idx[] = volumeindex(0, "density", @P) 并注释为"坐标→体素索引"，实际上 volumeindex 是"给索引、读值"，第三个参数是索引向量，返回 float；原文写作 vector3 idx = volumepostoindex(...)，VEX 里没有 vector3 类型，返回的是 vector；原文写作 int res[] = volumeres(...)，volumeres 返回的是 vector。

## 邻居就是索引加减一

Volume Wrangle 里当前体素的索引绑定为 @ix、@iy、@iz，分辨率为 @resx、@resy、@resz。取邻居就是把索引加减一，再用 volumeindex 读回来。下面用 6 个面邻居算离散拉普拉斯，正好是 Lap(f) = Σ wᵢ (fᵢ − f) 在规则网格上的样子：每个邻居权重都是 1 / dx²。

```c
// Volume Wrangle，跑在 density 上
float c  = @density;
float xp = volumeindex(0, "density", set(@ix + 1, @iy, @iz));
float xm = volumeindex(0, "density", set(@ix - 1, @iy, @iz));
float yp = volumeindex(0, "density", set(@ix, @iy + 1, @iz));
float ym = volumeindex(0, "density", set(@ix, @iy - 1, @iz));
float zp = volumeindex(0, "density", set(@ix, @iy, @iz + 1));
float zm = volumeindex(0, "density", set(@ix, @iy, @iz - 1));

// 体素边长：相邻两个索引的位置差
float dx = length(volumeindextopos(0, "density", set(1, 0, 0))
                - volumeindextopos(0, "density", set(0, 0, 0)));

f@lap = (xp + xm + yp + ym + zp + zm - 6.0 * c) / (dx * dx);
```

这就是 Volume 和 Point Cloud、mesh 最大的不同：拓扑是隐含在索引里的，所以拉普拉斯、梯度在 Volume 上都是固定的模板，见 [扩散与拉普拉斯](diffusion.md) 和 [梯度与法线](gradient-normal.md)。VDB 是稀疏的，索引照样连续可用，只是没分配的地方读回 background 或 tile 值，见 [VDB 树结构](vdb-tree.md)。

## 例子：往回追的平流

上面两种访问方式在平流里会一起用到。平流是让场跟着速度走：烟的 density 被风吹走，速度场自己也被自己带着走。直接往前推做不到，因为格点不会动，往前推出去的值落在两个格点中间没人接。做法反过来：站在格点 x_G 上问"下一步流到这里的流体，上一步在哪"，顺着速度往回追 dt，落到位置 x_P，把 x_P 处的旧值搬到 x_G。教材里这叫 semi-Lagrangian advection。

x_P 一般不在格点上。先用位置算出索引（位置换成索引坐标再取整），就知道它落在哪个格子里；再拿这个格子四个角（三维是八个角）的旧值，按 x_P 离各角的远近加权平均。这四个角就是 x_P 的邻居，同样是索引给出的，不用查找。下图点任一格点当 x_G，可以看到回追的路径和四个角的权重。

```c
// Volume Wrangle，跑在 density 上；第二个输入是速度场 vel
vector v  = volumesamplev(1, "vel", @P);        // 当前格点的速度
vector p0 = @P - v * @TimeInc;                   // 往回追一步，得到 x_P
@density  = volumesample(0, "density", p0);      // 在 x_P 处按周围格点插值读旧值
```

这里只往回走了一步直线，路径弯的时候会追偏；Gas Advect 会把 dt 拆成几小步、每步重新取速度，沿着弯路追回去，图里那条曲线就是这样走出来的。

代价来自插值：每一步都把周围几个格点平均一次，场会被一点点抹平，这就是数值耗散，所以烟越来越糊，小涡旋会慢慢消失。FLIP 引入粒子就是为了躲开这一步：速度存在粒子上，粒子自己往前走，网格只负责压力投影，最后只把速度的变化量传回粒子，不再每步反复插值。

> 原笔记：体素的位置坐标@P与向量计算、Volume Fuction、数据结构与运算
