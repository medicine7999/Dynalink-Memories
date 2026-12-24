<!-- notion-backup | exported 2026-12-23T11:37:17Z | id 6cc3d28547268344a7a7016172283660 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/6cc3d28547268344a7a7016172283660 as of 2026-11-17T08:30:09.841Z:
<page url="https://app.notion.com/p/6cc3d28547268344a7a7016172283660">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/6cc3d28547268344a7a7016172283660","分类":"Solver Pipeline（主流程）","名称":"FLIP 自由液面：Surface SDF、窄带与自适应（总览）","状态":"文章"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 核心结论

这不是一个单独的“Surface SDF 自适应”功能，而是一条以自由液面 SDF 为核心、被多个模块消费的数据链：

- <code>surface</code> SDF 描述自由液面几何。
- <code>surfaceweights</code> 把液面附近的部分占据关系转成压力投影可用的权重。
- 压力自适应改变求解网格的分辨率分布。
- 窄带截断与速度带宽清理主要减少稀疏体积或缓存中的数据量。

它们有关联，但各自解决的问题不同；文中出现的不同 bandwidth 不应默认视为同一条带。

## 1. 基础：Surface SDF 描述自由液面

<code>surface</code> 是表示液体与空气界面的有符号距离场，$\phi=0$ 对应界面，符号区分界面两侧。压力投影等模块读取这个场，以确定液体区域和自由液面边界。

粒子可以用于重建 <code>surface</code>，也可以从外部输入或引导场得到。无论来源如何，SDF 都是几何表示；它本身不等于压力解，也不等于自适应网格。

参见：<mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>、<mention url="https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14">输出Surface Field（SDF）</mention>。

## 2. Surface Weights：把界面几何转成投影权重

<code>surfaceweights</code> 从自由液面 <code>surface</code> SDF 派生，表示压力采样关系附近的流体体积分数。它为 Variational / Adaptive 这类考虑亚体素界面的压力投影提供权重，帮助表达被自由液面切过的单元。

它不是 SDF，也不是速度或压力；而且不能与来自碰撞体 SDF 的 <code>collisionweights</code> 混为一谈。前者处理液体—空气自由面，后者处理液体—固体边界。

参见：<mention url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e">Surface Weights</mention>。

## 3. 压力自适应：改变求解网格，不是截断 SDF

FLIP 的压力自适应在自由液面附近保留细网格，向液体内部逐渐粗化；压力在自适应网格上求解后，再插值回细网格并平滑。<code>Fine-cell Bandwidth</code> 控制液面附近保留细网格的范围。

这里的“细网格带”是空间分辨率策略。它不同于把 SDF 数值限制在某个距离范围内的 SDF 窄带，也不能据此推断压力只在 SDF 窄带内存在或求解。压力解的覆盖范围和表示方式应按具体 solver 配置理解。

参见：<mention url="https://app.notion.com/p/20a3d28547268039a561e5236a369991">Gas Project Non Divergent Adaptive</mention>。

## 4. 几种“带宽”要分开看

| 名称 | 主要对象 | 目的 | 不应混淆为 |
| --- | --- | --- | --- |
| SDF 窄带 / SDF bandwidth | <code>surface</code> 的距离值与稀疏存储 | 限制远离界面的 SDF 值，利于稀疏存储和缓存 | 压力自适应的细网格范围 |
| Fine-cell Bandwidth | 自适应压力求解网格 | 决定液面附近保留细网格的宽度 | SDF 数值的截断范围 |
| Velocity bandwidth | 缓存或速度场清理 | 筛选与液面演化相关的速度数据 | 所有 FLIP 求解字段共同的有效域 |

特别是 <code>vel</code>、<code>pressure</code>、<code>surfaceweights</code> 的有效或激活范围，不能只凭一个 <code>surface</code> 带宽就一概而论：它们由各自模块、求解器配置、外推和存储方式决定。带外存储为 background / inactive，也不必然等于物理意义上的零。

## 5. Fluid Compress：面向缓存的数据清理

缓存压缩流程可以截断远离液面的 SDF 值，并通过逆向追踪筛除与液面演化无关的远场速度。它的目标是减少写盘和稀疏体积数据，不是压力投影的自适应离散本身。

参见：<mention url="https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4">Fluid Compress</mention>。

## 6. 相关但独立的表面模块

表面张力可通过自由液面上的 <code>surfacepressure</code> 进入压力投影；这是边界压力条件的用途，不等同于 <code>surfaceweights</code> 或自适应网格。

参见：<mention url="https://app.notion.com/p/1e63d2854726804f8ceef9c78f58dd8f">Surface Pressure 与表面张力</mention>。

## 7. 阅读与排查顺序

1. 先确认 <code>surface</code> SDF 从哪里来、它描述的界面是什么。
2. 再确认压力投影如何使用 <code>surface</code>，以及是否需要 <code>surfaceweights</code>。
3. 若开启压力自适应，单独检查 <code>Fine-cell Bandwidth</code> 和内部粗化策略。
4. 最后再看缓存压缩是否对 SDF 或 velocity 做了窄带截断与清理。

排查时先问：当前讨论的是<b>几何表示、压力边界权重、求解网格分辨率，还是缓存优化</b>？明确这一点，通常就能避免把多个“带宽”混成同一个功能。

## 相关笔记

- <mention url="https://app.notion.com/p/b4f3d28547268365afec81d5b906a9c7">FLIP 窄带字段的有效域</mention>：截图中的窄带有效域说法与适用范围
- <mention url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e">Surface Weights</mention>：权重含义、生成与接线
- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：压力投影与自由液面边界
- <mention url="https://app.notion.com/p/20a3d28547268039a561e5236a369991">Gas Project Non Divergent Adaptive</mention>：自适应压力网格
- <mention url="https://app.notion.com/p/3523d2854726808bbfaec78c3fc642e4">Fluid Compress</mention>：SDF 与速度缓存带宽清理
</content>
</page>
