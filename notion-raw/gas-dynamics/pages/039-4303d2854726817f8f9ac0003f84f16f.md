<!-- notion-backup | exported 2026-12-23T11:36:00Z | id 4303d2854726817f8f9ac0003f84f16f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4303d2854726817f8f9ac0003f84f16f as of 2026-12-08T14:10:38.016Z:
<page url="https://app.notion.com/p/4303d2854726817f8f9ac0003f84f16f" icon="🫧">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"date:日期:start":"2026-12-08","url":"https://app.notion.com/p/4303d2854726817f8f9ac0003f84f16f","分类":"燃烧与发射源","名称":"变密度 FLIP 气泡：把一部分水粒子变轻，让压力解算自己翻滚","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"🫧"}</iconMetadata>
<content>
## 一句话原理

气和水放在同一套 FLIP 里，让一部分粒子变轻（水 1000，气 30），打开解算器的 Density。压力投影时轻的部分被周围的水往上顶，边上升边卷成团，和瑞利–泰勒不稳定性是一回事。翻滚形状由解算器算出，没有加噪波或涡度。

## 做法（bullet time 工程的药片起泡）

- 气不是新发射的粒子，而是把药片上方小球内的水粒子密度改成 30。总粒子数不变。
- 每帧只释放一次（按子步释放会连成一根气柱）。
- 位置和半径每帧随机（半径 1.3–2.8 毫米），气泡点从 1 个增加到 4 个左右，越接近起爆冒得越凶。
- 气体粒子升到水面下 2.5 毫米内，密度改回 1000，相当于破泡。
- 解算器：Density 开，最少 2 个子步，Reseed 关；粒子间距 0.4 毫米。

节点：<code>/obj/chain_preview/tablet/tablet_flip/gas_from_tablet</code>（POP Wrangle）。

```c
float T = ch("../../burst_frame"), E = T - ch("../../entry_lead");
float wy = ch("../../water_y"), gas = ch("../../bubble_density");
float F = @Frame;
if (f@density <= 0) f@density = 1000;     // 水粒子一开始没有这个属性
if (f@density < 500 && @P.y > wy - 0.0025) f@density = 1000;   // 到水面破掉
if (F < E + 1 || F - floor(F) > 0.01) return;   // 每帧释放一次
float late = clamp((F - E) / (T - E), 0, 1);
float ty = 0.0192 + (wy - 0.0192) * exp(-(F - E) / 9.0);   // 药片下沉高度
int step = int(floor(F));
int sites = int(1 + 3.5 * pow(late, 1.5));
for (int i = 0; i < sites; i++)
{
    float seed = step * 37 + i;
    float a = rand(seed) * 2 * M_PI, rr = sqrt(rand(seed + 0.37)) * 0.011;
    vector c = set(-0.4 + cos(a) * rr, ty + 0.0045, -0.08 + sin(a) * rr);
    float r = lerp(0.0013, 0.0028, pow(rand(seed + 0.71), 2)) * lerp(0.85, 1.25, late);
    if (distance2(@P, c) < r * r) f@density = gas;
}
```

## 最小练习

建一缸水的 FLIP，FLIP Solver 打开 Density，加一个 POP Wrangle：

```c
if (f@density <= 0) f@density = 1000;
if (@Frame < 10 && distance(@P, chv("center")) < chf("radius")) f@density = 30;
```

<code>center</code> 放在水底附近，<code>radius</code> 给几个粒子间距以上。改密度、半径和释放帧数，观察气团形状。

## 踩过的坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 气泡不往上走 | DOP 里没加 Gravity | 加 Gravity |
| 水从瓶子里漏光 | 薄玻璃壳当碰撞体兜不住水 | 用瓶子内腔做 SDF，碰撞体开 Invert |
| 密度不对 | 水粒子的 density 初始是 0 | Wrangle 里先赋 1000 |
| 气泡连成气柱 | 每个子步都释放 | 每帧只释放一次 |
| 起始粒子排成格子 | FLIP Object 默认网格填充 | 体积内 Scatter，Input Type 设 Particle Field |

## 局限

- 没开表面张力，所以是翻腾的气团，不是一颗颗圆气泡。
- 破泡只是改密度，水面没有鼓包和溅射。
- 拍屏里水的前半边是切掉的，正式渲染要用完整的水。
</content>
</page>
