<!-- notion-backup | exported 2026-12-22T21:49:40Z | id 41d3d28547268130819bf08fdc1066b5 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41d3d28547268130819bf08fdc1066b5 as of 2026-11-19T15:39:54.851Z:
<page url="https://app.notion.com/p/41d3d28547268130819bf08fdc1066b5">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/41d3d28547268130819bf08fdc1066b5","主题分组":"基础原理","分类":"原理","名称":"Wire vs Vellum Hair：解力 vs 解约束","求解器":"通用","约束层级":"位置"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
两者对 hair 的建模很接近（都带朝向、都算扭转），最大区别在求解方式：Wire 解力，Vellum 解约束。

```javascript
Wire:
力/力矩 = f(p, q, v, angvel)        # 弹簧、阻尼
(v, angvel) = integrate(力/力矩, dt)
(p, q) = advance(v, angvel, dt)

Vellum（XPBD）:
(p*, q*) = predict(p, q, v, angvel, dt)   # 先按惯性走
repeat N 次:
    (p*, q*) = project(p*, q*, 约束)       # 逐个约束直接改位置（即时回写式约束迭代）
(v, angvel) = ((p*, q*) - 旧状态) / dt     # 速度由位移反推
```

Wire 的刚度由弹簧系数决定，改位置要经过力 → 速度 → 位置。Vellum 每次迭代直接把点挪到满足约束的地方，速度是挪完后算出来的；迭代或 substep 不够时约束没解到位，材料看起来变软。

朝向这层没有本质差别：Vellum Hair 维持长度和朝向、包含扭转（扭力会屈曲），需要 orient 属性。把带朝向杆放进 XPBD 的论文：“Position and orientation based Cosserat rods”（给 XPBD 加入四元数旋转）。Wire 里的 couple 在这种做法里对应 stretch-shear 约束（限制线段端点与旋转之间的剪切）；Blender XPBD Solver 是这样实现的，Vellum 内部写法未确认。Vellum String 类型不处理扭转，是不带朝向的绳子。

选择：默认用 Vellum（布料/毛发/软体统一一套约束，碰撞和自碰撞好调，接 groom 工作流）。Wire 适合要速度的弯曲弹性效果、可断裂的梁结构（倒塌脚手架）、大片草等细长物体。

参考：[https://www.sidefx.com/docs/houdini/shelf/vellumhair](https://www.sidefx.com/docs/houdini/shelf/vellumhair) ｜ [https://developer.blender.org/docs/features/nodes/xpbd\_solver/xpbd\_method/](https://developer.blender.org/docs/features/nodes/xpbd_solver/xpbd_method/)
</content>
</page>
