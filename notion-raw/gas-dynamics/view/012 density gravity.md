<!-- notion-backup | exported 2026-12-23T06:41:20Z | id 4013d285472681e48786f2c408e621cb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681e48786f2c408e621cb as of 2026-10-22T14:33:20.487Z:
<page url="https://app.notion.com/p/4013d285472681e48786f2c408e621cb">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681e48786f2c408e621cb","分类":"速度与力场","名称":"density gravity","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
该 <code>density_gravity</code> 节点（Gas Field Wrangle）的作用是：<b>基于流体的空间密度（density）动态计算局部的重力加速度，并将其积分到速度场（vel）中，同时提供基于物理的终端速度（Terminal Velocity）阈值限制。</b>

关联gas buoyancy

在高端影视特效的流体社区（如 Odforce、各大 Houdini 生产管线中），这种“基于密度驱动重力”的底层逻辑被认为是<b>制作重型流体不可或缺的秘诀</b>。

以下是社区对这种逻辑的评价及其核心应用价值：

### 1. 核心定位：打破标准烟雾的“漂浮感”

标准 Pyro 流体往往看起来像“没有重量的云雾”。这种节点的作用就是给流体注入“体积重量感”（Mass/Weight）。它让解算器不仅能向上飘，还能根据材质的厚重程度往下砸。

应用场景

- 火山碎屑流与雪崩：浓厚的火山灰或雪浪不应该往天上飘，而是应该在重力作用下贴着地形轰然下坠、向前翻滚。<code>density_gravity</code> 让高密度区域（流体核心）具有极强的向下动量，从而推开底部的空气形成标志性的翻滚形态。
- 沙尘暴与泥石流：模拟沙土颗粒混合在空气中的沉重感。底部的沙尘浓度高，受重力影响大，移动缓慢且贴地；顶部的细微粉尘浓度低，随风飘扬。
- 大规模建筑倒塌与爆炸沉降：爆炸结束后，利用这个逻辑可以让浓烈的粉尘（高密度）迅速沉降到地面，而轻烟（低密度）继续悬浮，瞬间拉开画面的物理层次感。
- 弥补了默认 Buoyancy（浮力）的不足： Houdini 默认的 Pyro 浮力主要依赖 <code>Temperature</code>（温度）来产生向上的力。虽然可以通过给浮力一个负值来模拟重力，但它是全局的。而 <code>density_gravity</code> 是<b>空间差异化</b>的——它只让“实在的物质”（密度高的地方）掉落，完美模拟了空气动力学中的阻力效应（低密度物质由于空气阻力而悬浮）。
- Terminal Velocity（终端速度）是救命稻草： 在流体解算中，如果不加限制地一直施加重力，流体速度会无限叠加，导致下一帧的速度场过大（打破 CFL 条件），整个解算瞬间“爆炸”（网格飞散、出现方块状错误）。这串代码中内置的终端速度判定，被社区认为是极具工程经验的写法，它保证了流体无论下落多高、解算多少帧，都能保持极端的稳定性。
</content>
</page>
