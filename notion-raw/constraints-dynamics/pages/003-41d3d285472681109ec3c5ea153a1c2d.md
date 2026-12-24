<!-- notion-backup | exported 2026-12-22T21:49:30Z | id 41d3d285472681109ec3c5ea153a1c2d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41d3d285472681109ec3c5ea153a1c2d as of 2026-11-19T15:39:54.846Z:
<page url="https://app.notion.com/p/41d3d285472681109ec3c5ea153a1c2d">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/41d3d285472681109ec3c5ea153a1c2d","主题分组":"基础原理","分类":"原理","名称":"Wire Solver 原理：带朝向杆","求解器":"通用","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Wire Solver 可以看成一串带朝向的小刚体：每个点除了位置 P 和速度 v，还维护朝向 orient（四元数）和角速度 angvel，相邻点之间用一根拉伸弹簧加一根旋转弹簧连起来。力学上叫带朝向杆模型（Cosserat rod）。注意 SideFX 没公开内部算法，这是根据它维护的属性和参数推断的。

离散步骤（概念示意，非源码）：

```javascript
stretch_force(p[i], p[i+1], rest_len)  → 线性力（Linear spring constant，抗拉伸）
bend_torque(q[i], q[i+1], rest_rel_q)  → 力矩（Angular spring constant，抗弯）
couple(p, q)                           → 段方向与点朝向对齐
damping(v, angvel)                     → 阻尼力/力矩
(v, angvel) = integrate(力, 力矩, m, I, dt)
(p, q) = advance(p, q, v, angvel, dt)
```

关键是 couple：线段方向和点朝向不一致时互相拉回，力矩才能转化成位置移动，线才会弹直。因为每个点自带坐标轴，扭转可以直接表示；普通质点弹簧链只有位置，弯曲扭转只能间接表达。

Angular spring constant = 0 可做松软绳子，但必须给 Angular damping；两者都为 0 时朝向自由度完全无约束，wire 会发疯。

来源：这个模型不是图形学提出的，出自力学，Cosserat 兄弟 1909《Théorie des corps déformables》。引入图形学：Pai 2002 “STRANDS”（Eurographics）。离散实现最接近 couple 思路的：Spillmann & Teschner 2007 “CoRdE”（SCA）。另一路线 Bergou 2008 “Discrete Elastic Rods”（SIGGRAPH）用中心线 + 扭转角、不给每点独立朝向、不可剪切，通常不算带朝向杆；Bertails 2006 “Super-Helices” 用分段螺旋表示。

文档：[https://www.sidefx.com/docs/houdini/dyno/wire.html](https://www.sidefx.com/docs/houdini/dyno/wire.html)
</content>
</page>
