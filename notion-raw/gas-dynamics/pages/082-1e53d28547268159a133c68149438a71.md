<!-- notion-backup | exported 2026-12-23T06:44:08Z | id 1e53d28547268159a133c68149438a71 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d28547268159a133c68149438a71 as of 2026-09-02T03:08:16.741Z:
<page url="https://app.notion.com/p/1e53d28547268159a133c68149438a71" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-8159-a133-c68149438a71">
<example-discussions>
<discussion id="discussion://1e53d285-4726-8159-a133-c68149438a71/1e53d285-4726-8159-a133-c68149438a71/9603d285-4726-82e4-8ea1-038fdd4998c2" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2193d285-4726-80d4-8c98-001decea7146" url="https://app.notion.com/p/1e53d28547268159a133c68149438a71?d=9603d285472682e48ea1038fdd4998c2&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-21T14:32:24.676Z">存疑，和节点内部完全不一样</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d28547268159a133c68149438a71","分类":"Solver Pipeline（主流程）","名称":"Gas Curve Force","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<code>Gas Curve Force</code>的实质是一个在DOP内部执行的、高度封装的SOP流程。它接收一条曲线作为输入，在指定的体积范围（仿真容器）内生成速度场（<code>vel</code> field），为空间中的每个点计算具有方向和大小的速度矢量，从而影响流体的运动。

### 第0步：准备输入

1. 目标体积（Target Volume）：需要一个定义了栅格和范围的体积，这是我们创建速度场的"画布"。在DOPs中，这就是解算器的容器（Container）。在SOPs中，可以用<code>Volume</code>或<code>Box</code>来表示这个区域。
2. 引导曲线（Guide Curve）：这是<code>Gas Curve Force</code>节点的输入曲线。

### 第1步：遍历体积中的每一个点（Voxel）

为了生成速度场，我们需要为体积中的每一个Voxel（体素）计算速度向量。在SOPs中，实现这一步的核心节点是<code>Volume Wrangle</code>或<code>Volume VOP</code>。这两个节点会自动遍历所有Voxel并执行操作。在Wrangle中，<code>@P</code>表示当前计算的Voxel的中心位置。

### 第2步：信息查询（从曲线获取信息）

在<code>Volume Wrangle</code>内部，我们需要确定每个Voxel位置<code>@P</code>与引导曲线的关系。这里最关键的函数是<code>xyzdist()</code>。

代码段

```c++
// 在Volume Wrangle中执行
int prim_num;
vector uvw;

// 1. 查找@P在曲线(input 1)上的最近点信息
float dist = xyzdist(1, @P, prim_num, uvw);

// 2. 获取最近点的具体位置
vector near_pos = primuv(1, "P", prim_num, uvw);
```

通过<code>xyzdist()</code>，我们获得了对当前Voxel <code>P</code>至关重要的几个信息：

- <code>dist</code>：到曲线上最近点的距离。
- <code>near_pos</code>：曲线上最近点的世界坐标。
- <code>prim_num</code>, <code>uvw</code>：最近点所在的图元编号和UV坐标，用于后续采样曲线属性。

### 第3步：计算核心力分量

有了Voxel位置<code>@P</code>和曲线上最近点<code>near_pos</code>，我们就可以计算<code>Gas Curve Force</code>的各种力：

1. 吸力（Suction Force）：
   - 方向：从Voxel指向曲线上的最近点。
   - VEX实现：<code>vector suction_dir = normalize(near_pos - @P);</code>
2. 跟随力（Follow Force）：
   - 方向：沿着曲线在最近点处的切线方向。
   - VEX实现：我们可以用<code>primuv()</code>函数采样曲线预先计算好的切线属性（例如<code>N</code>或<code>tangentu</code>），或直接用<code>prim_attribute</code>获取。<br />代码段
     ```c++
     // 假设曲线上有N作为切线方向
     vector follow_dir = normalize(primuv(1, "N", prim_num, uvw));
     ```
3. 环绕力（Orbit Force）：
   - 方向：同时垂直于吸力方向和跟随方向，形成环绕轴线的力。通过两个向量的叉乘（Cross Product）实现。
   - VEX实现：<code>vector orbit_dir = cross(follow_dir, suction_dir);</code>
4. 继承速度（Inherit Velocity）：
   - 方向：直接采样曲线在最近点的<code>v</code>属性。
   - VEX实现：<code>vector inherited_vel = primuv(1, "v", prim_num, uvw);</code>

### 第4步：组合与衰减

最后，我们将所有计算出的力矢量组合起来，并应用相应的控制参数。

```c++
// 从UI获取的控制参数
float suction_scale = ch("suction_scale");
float follow_scale = ch("follow_scale");
float orbit_scale = ch("orbit_scale");
float max_influence_radius = ch("max_radius");

vector final_vel = {0,0,0};

// 只有在影响半径内才计算力
if (dist < max_influence_radius) {
    // 1. 根据距离计算一个0-1的衰减值 (Ramp)
    float falloff = fit(dist, 0, max_influence_radius, 1, 0); // 线性衰减

    // 2. 组合所有力
    final_vel += suction_dir * suction_scale;
    final_vel += follow_dir * follow_scale;
    final_vel += orbit_dir * orbit_scale;
    // ... 可以加上继承的速度

    // 3. 应用整体衰减
    final_vel *= falloff;
}

// 4. 将最终计算出的速度写入速度场
v@vel = final_vel;
```

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-8159-a133-c68149438a71/1e53d285-4726-8159-a133-c68149438a71/9603d285-4726-82e4-8ea1-038fdd4998c2" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2193d285-4726-80d4-8c98-001decea7146" url="https://app.notion.com/p/1e53d28547268159a133c68149438a71?d=9603d285472682e48ea1038fdd4998c2&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-21T14:32:24.676Z" by-you="true">存疑，和节点内部完全不一样</comment>
</discussion>
</discussions>
