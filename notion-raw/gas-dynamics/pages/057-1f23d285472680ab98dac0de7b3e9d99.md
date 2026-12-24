<!-- notion-backup | exported 2026-12-23T06:42:03Z | id 1f23d285472680ab98dac0de7b3e9d99 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f23d285472680ab98dac0de7b3e9d99 as of 2026-10-27T06:37:08.753Z:
<page url="https://app.notion.com/p/1f23d285472680ab98dac0de7b3e9d99">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1f23d285472680ab98dac0de7b3e9d99","分类":"Solver Pipeline（主流程）","名称":"Rain Drops","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 1. 采样临近点

<p />

- <code>pts</code>：静态可被合并的点
- <code>pts_trail</code>：已有路径上的点，用来判断并沿着现有“水痕”流动。

<p />

```c++
int pts[]        = nearpoints(1, @P, @pscale,       10);   
int pts_trail[]  = nearpoints(2, @P, @pscale * 2, 500);
vector down      = set(0, -1, 0);                         
vector middle    = {0,0,0};                               
int    trail     = 0;                                     
```

## 2.与 <code>trail</code>相交检测

<p />

- 遍历每个 trail 点，比较 <code>source</code> 属性与当前点的 <code>i@source</code>  ，有其他 droplet 留下的点，则 <code>trail</code> 更新为 1。

<p />

```c++
foreach (int pt; pts_trail) {
    int src = point(2, "source", pt);
    if (i@source != src)
        trail = 1;
}
```

## 3. <code>trail</code>=1，则沿此<code>trail</code>下滑

<p />

```c++
if (trail) {
    int inc = 0;//仅处理 source 不同的点，排除自己之前留下的轨迹
    foreach (int pt; pts_trail) {
        int src = point(2, "source", pt);
        if (i@source != src) {
            vector pos = point(2, "P", pt);
            // 如果该 trail 点位于我们正下方（dot>0），累加位置
            if (dot(normalize(pos - @P), down) > 0) {
                middle += pos;
                inc++;
            }
            else if (inc == 0) {
                // 如果下面没有 trail 点，就给一个轻微的向下偏移
                middle = @P + down * 0.1;
                inc++;
            }
        }
    }
    // 计算平均位置middle，令速度向量@v指向该平均位置，放大 50 倍，模拟沿最小阻力路径飞快“滑落”。
    middle /= float(inc);
    vector dir = middle - @P;
    @v = dir * 50;
}
```

## 4. <code>trail</code>=0，则合并静态点并下坠

<p />

```c
else {
    // 1) 计算静态点的平均位置
    foreach (int pt; pts) {
        middle += point(1, "P", pt);
    }
    middle /= len(pts);
    vector dir = normalize(middle - @P);

    if (len(pts) > 0) {
        // 2) 半径变大
        @radius += 0.0025;

        // 3) 方向在“向下”和“汇聚”之间插值
        //    f@drag 越大，越倾向于原方向（重），越小越向下坠
        float eccen = fit(f@drag, 0, 0.9, 0.1, 1);
        dir = lerp(down, dir, f@drag);

        // 4) 速度逐渐向新方向过渡，并受拖拽影响
        @v = normalize(lerp(@v, @v + dir, eccen)) / f@drag;

        // 5) 随时间减小拖拽，让水滴越滚越快（质量增大）
        f@drag *= 0.995;
    }
}

```

- <b>平均位置</b>：先算出周围静态点的质心。
- <b>增大半径</b>：模拟合并点时水滴体积/质量增长。
- <b>方向插值</b>：<code>lerp(down, dir, f@drag)</code> 让方向在“垂直下落”与“朝向点群”之间平滑变化，<code>f@drag</code> 决定偏重哪一端。
- <b>速度过渡</b>：用 <code>lerp(@v, @v+dir, eccen)</code> 让速度逐渐转向新方向，再除以 <code>drag</code> 模拟阻力。
- <b>拖拽衰减</b>：每帧将 <code>drag</code> 乘以 0.995，使水滴随着质量增加而加速下坠。

<p />
</content>
</page>
