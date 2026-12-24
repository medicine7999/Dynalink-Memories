<!-- notion-backup | exported 2026-12-23T06:40:52Z | id 1e13d2854726815ab356f88c77347184 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e13d2854726815ab356f88c77347184 as of 2026-11-04T03:18:08.447Z:
<page url="https://app.notion.com/p/1e13d2854726815ab356f88c77347184">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e13d2854726815ab356f88c77347184","分类":"原理","名称":"Snippet（打散）","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## Sunction Force

sunction force实际创建了自定义surface pressure场，是flip solver默认属性的衍生

```c
float indist = ch('insidedistance');//indist和outdist分别定义了物体内部和外部的吸附效果的范围
float outdist = ch('outsidedistance');float scale = ch('suctionstrength');//scale控制吸附效果的强度
vector obP = ptransform('space:object',@OpInput1,@P);//obP将当前点的位置转换为对象空间，以便准确采样距离场
float sdf = volumesample(0,0,obP);//采样sdf值
float influence = 0;//判断点是在物体内部（sdf < 0）还是外部（sdf > 0），外部（sdf > 0）的点根据outdist（离物体表面的距离）计算influence
if (sdf > 0){    if (outdist > 0)        influence = clamp(0.5*sdf/outdist - 0.5, -0.5, 0);    else        influence = 0;}else{    if (indist > 0)        influence = clamp(0.5*sdf/indist - 0.5, -1, -0.5);    else        influence = -1;}@surfacepressure += influence*scale;//计算出的影响值乘以scale后，加到@surfacepressure
```

## Split String

提取属性<code>s@name</code>中以斜杠 (<code>/</code>) 分隔的最后一个部分，用于处理path路径的字符串

```c
int len = arraylength(split(s@name, "/"));
s@name = split(s@name, "/")[len-1];
//将最后一个元素的值赋给 s@name
```

- <code>split(s@name, "/")</code>：将字符串 <code>s@name</code> 按 <code>/</code> 分割。例如，<code>"path/to/file"</code> 分割后会得到 <code>["path", "to", "file"]</code>。
- <code>arraylength(...)</code>：计算数组的元素个数。例如，<code>["path", "to", "file"]</code> 的长度为 3。
- <code>split(s@name, "/")</code>：再次分割字符串 s@name
- <code>[len-1]</code>：访问数组中最后一个元素（数组索引从 0 开始，所以最后一个元素是 <code>len-1</code>）。

## Camera NDC

```c
v@ndc = toNDC("/obj/cam1", @P);float x_pad = ch("x_pad");float y_pad = ch("y_pad");
// ndc坐标传递为@ndc点属性
int kill_x = v@ndc.x < 0 - x_pad || v@ndc.x > 1 + x_pad;int kill_y = v@ndc.y < 0 - y_pad || v@ndc.y > 1 + y_pad;i@kill = kill_x || kill_y;
// 判断点是否超出 NDC 范围

if (i@kill) {    removepoint(geoself(), @ptnum);}
// 删除被标记的点
```

## Zero Centre Noise

实现这个的关键是对噪波进行重新映射，通常通过调整其输出范围来实现

```c
float freq = ch("frequency");//创建频率参数
float amp = ch("amplitude");//创建振幅参数
vector noise = noise(@P * freq);//生成范围为[0, 1]的噪波
noise = (noise - 0.5) * 2.0;//将噪波重新映射到[-1, 1]@P += noise * amp;//将噪波应用到P
```

- <code>noise(@P * freq)</code> 生成范围为 <code>[0, 1]</code> 的噪波。
- <code>(noise - 0.5) * 2.0</code> 将噪波范围重新映射到 <code>[-1, 1]</code>，使其零中心。
- 将此噪波应用到 <code>@P</code> 或其他属性后，你就得到了一个以零为中心的噪波效果。

## vex script

```c
if（@Cd.x != 0)f@custage += 1;//根据颜色定义属性
fit（v@p.y,...,...);//从y轴映射，可以做一个从y轴递减数值的效果
@active = !@stopped;//!取反
@pscale = fit01(rand(@ptnum),0.1,3);//随机pscale
chs("../xxx.usd")//自动查找文件路径，chs函数返回一个string
```

### Fuse

- 找到当前几何体上只有一个连接邻居的点（通常是线段的末端点）
- 在第二个输入流的几何体中寻找离它最近的点，并将这个末端点吸附（fuse）到那个最近点的位置上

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
</content>
</page>
