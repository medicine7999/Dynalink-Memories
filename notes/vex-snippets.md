# VEX 片段

这里收的是零散的实用 VEX 片段，每段前一句话说它做什么，代码基本原样保留，只把挤成一行的代码拆开、把明显的错误改掉。按功能查函数名请看 [VEX 与 VOP 按语义查找](vex-lookup.md)。

## Suction Force（吸附力）

在 FLIP 里按碰撞物的 SDF 往 surfacepressure 上加一个吸附项：外部离表面越近吸得越强，内部吸附更强。Suction force 实际创建的是一个自定义的 surface pressure 场，是 FLIP solver 默认属性的衍生（SDF 的意思见 [SDF 与布尔](sdf-boolean.md)）。

```c
float indist = ch('insidedistance');   // indist 和 outdist 分别定义物体内部和外部吸附效果的范围
float outdist = ch('outsidedistance');
float scale = ch('suctionstrength');   // scale 控制吸附效果的强度
vector obP = ptransform('space:object', @OpInput1, @P); // 把当前点转到对象空间，以便准确采样距离场
float sdf = volumesample(0, 0, obP);   // 采样 sdf 值
float influence = 0;
// 判断点在物体内部（sdf < 0）还是外部（sdf > 0）
// 外部的点根据 outdist（离物体表面的距离）计算 influence
if (sdf > 0) {
    if (outdist > 0)
        influence = clamp(0.5*sdf/outdist - 0.5, -0.5, 0);
    else
        influence = 0;
} else {
    if (indist > 0)
        influence = clamp(0.5*sdf/indist - 0.5, -1, -0.5);
    else
        influence = -1;
}
@surfacepressure += influence*scale;   // 影响值乘以 scale 后加到 @surfacepressure
```

原页面里这段代码被挤在一两行里，这里只是拆行，逻辑没改。

## Split String（取路径最后一段）

取出字符串属性 s@name 里以斜杠分隔的最后一段，用来处理 path 路径字符串。

```c
int len = arraylength(split(s@name, "/"));
s@name = split(s@name, "/")[len-1];
// 将最后一个元素的值赋给 s@name
```

split(s@name, "/") 把字符串按 / 切开，例如 "path/to/file" 得到 ["path", "to", "file"]；arraylength 求元素个数，这里是 3；再切一次，用 [len-1] 取最后一个（索引从 0 开始）。VEX 数组也支持负索引，所以 split(s@name, "/")[-1] 一行就够。

## Camera NDC（删掉相机画面外的点）

把点转到相机的 NDC 坐标（画面内 x、y 在 0 到 1 之间），超出画面加一圈留边的点删掉。

```c
v@ndc = toNDC("/obj/cam1", @P);   // ndc 坐标存为 @ndc 点属性
float x_pad = ch("x_pad");
float y_pad = ch("y_pad");

// 判断点是否超出 NDC 范围
int kill_x = v@ndc.x < 0 - x_pad || v@ndc.x > 1 + x_pad;
int kill_y = v@ndc.y < 0 - y_pad || v@ndc.y > 1 + y_pad;
i@kill = kill_x || kill_y;

// 删除被标记的点
if (i@kill) {
    removepoint(geoself(), @ptnum);
}
```

## Zero Centre Noise（零中心噪波）

把 noise() 大致在 0 到 1 之间的输出重新映射到 −1 到 1，让位移有正有负、平均为零。关键就是对噪波输出做一次范围重映射。

```c
float freq = ch("frequency");   // 频率参数
float amp = ch("amplitude");    // 振幅参数
vector n = noise(@P * freq);    // 生成范围约为 [0, 1] 的噪波
n = (n - 0.5) * 2.0;            // 重新映射到 [-1, 1]，零中心
@P += n * amp;                  // 把噪波加到 P 上
```

原文有两处改动：变量原名 noise，和函数 noise() 同名，改成 n 以免混淆；原文 "@P += noise * amp;" 跟在注释后面同一行，整句被当成了注释、不会执行，这里拆到单独一行。另外 noise() 的输出并不真正铺满 0 到 1，多数值集中在 0.5 附近，所以重映射后幅度达不到满的 ±1。

## 零碎写法

几条随手记的写法：按颜色累加属性、按 y 做递减效果、取反、随机 pscale、读取字符串参数。

```c
if (@Cd.x != 0) f@custage += 1;            // 根据颜色定义属性
fit(@P.y, ..., ..., ..., ...);              // 从 y 轴映射，可以做一个随 y 递减的数值效果
@active = !@stopped;                        // ! 取反
@pscale = fit01(rand(@ptnum), 0.1, 3);      // 随机 pscale
chs("../xxx.usd")                           // chs 返回一个 string
```

原文的 if 和 fit 用了全角括号"（"，VEX 不认，这里改成半角；原文 fit 写的是 v@p.y，那是另一个小写的 p 属性，位置应写 @P.y，这里改正；fit 需要 5 个参数（值、旧最小、旧最大、新最小、新最大）。原注释说 chs "自动查找文件路径"，准确地说 chs 读的是某个节点参数的字符串值，括号里应写参数路径（例如 "../file1/file"），读到的正是那个参数里填的文件路径。

## Fuse（把线段末端吸附到最近点）

找到当前几何体上只有一个连接邻居的点（通常是线段末端），在第二个输入的几何体里找离它最近的点，把末端点吸附过去。邻居数用的是拓扑查询，找最近点用的是空间查询（见 [Point Cloud 半径查询](pc-query.md)）。

```c
// 计算连接到当前点的邻居点的数量。
// 0 代表查询第一个输入口，@ptnum 是当前点的编号。
int num_neighs = neighbourcount(0, @ptnum);

// 如果邻居点的数量等于1（说明这是一个末端点）
if (num_neighs == 1) {

    // 在第二个输入口(1)的几何体中，以当前点(@P)为中心，
    // 在由 "dist" 通道参数指定的半径内，寻找最多 "numPts" 通道参数指定数量的最近点。
    // pcopen 返回一个句柄(handle)，用于后续查询。
    int handle = pcopen(1, "P", @P, chf("dist"), chi("numPts"));
    
    // 声明一些变量，用于存储从找到的点上获取的信息。
    string near_name; // 附近点的 name 属性
    vector near_pos;  // 附近点的 P (位置) 属性
    int near_pt;      // 附近点的 ptnum (点编号) 属性

    // 遍历 pcopen 找到的所有点。
    // 如果找到了点，这个循环就会执行。
    while (pciterate(handle)) {
        // 从找到的那个点上导入各种属性值。
        pcimport(handle, "point.number", near_pt); // 导入点编号
        pcimport(handle, "name", near_name);       // 导入 "name" 属性
        pcimport(handle, "P", near_pos);           // 导入 "P" (位置) 属性
        
        // 核心操作：将当前末端点的位置(@P)设置为找到的那个附近点的位置(near_pos)。
        // 这就是"吸附"或"融合"操作。
        @P = near_pos;

        // 创建新的属性用于调试或后续操作，记录吸附目标的信息。
        v@near_pos = near_pos; // 创建一个名为 near_pos 的矢量属性
        i@near_pt = near_pt;     // 创建一个名为 near_pt 的整数属性
    }
}
```

注意：循环会把每个找到的点都赋一次 @P，最后留下的是最后迭代到的那个点，而不一定是最近的。要吸附到最近点，把 numPts 设为 1，或在循环里赋值后 break。

## Polygon 节点一句话小记

旧节点目录页末尾留下的几条一句话笔记：

- Add：增加点和面，支持程序化批量构面，常结合 Attribute Wrangle。
- Blast：删除。
- Fuse：焊接，依据 Snap Distance 合并同域或邻域点。
- Clip：基于标记属性裁切。
- Subdivide：细分。
- Mirror：对称复制，自动焊接中线。
- Remesh：重构成接近等边的三角形（原理见 [重新划分 mesh](remesh.md)）。
- Rest：用 P/N 属性生成 rest 数组。
- Split：相当于两个 Blast 分流。
- Poly Frame：计算切线（tangentuv）。
- Poly Fill：填补未封闭的多边形。
- Poly Reduce：减面。
- Shrinkwrap：原记为"凹面体，将输入表面收缩到目标碰撞表面，本质最近点投射"。（存疑：Houdini 自带 Shrinkwrap SOP 的文档描述是先求输入的凸包，再把面沿法线往里收；"收缩贴到另一个目标表面"的效果更接近 Ray SOP 的最近点模式，用前请核对。）
- Connectivity：根据物体的连接性给 class 属性。
- Primitive Properties：对 primitive 做局部坐标的缩放旋转平移，或调整 volume 的边界框。
- Facet：Unique Points 为每个 primitive 创建单独的点作为顶点。
- Sort：对点号、面号等排序。

> 原笔记：Snippet（打散）、Geometry Nodes 目录(待删除)
