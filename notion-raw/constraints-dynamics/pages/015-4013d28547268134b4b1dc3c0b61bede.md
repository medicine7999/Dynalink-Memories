<!-- notion-backup | exported 2026-12-22T21:53:25Z | id 4013d28547268134b4b1dc3c0b61bede -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268134b4b1dc3c0b61bede as of 2026-11-10T04:21:21.637Z:
<page url="https://app.notion.com/p/4013d28547268134b4b1dc3c0b61bede">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d28547268134b4b1dc3c0b61bede","主题分组":"Bullet约束","分类":"约束","名称":"bullet constraint properties","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### 1. Hard

当你选择 <b>Hard</b> 时，底层直接映射为 Bullet 经典的线性互补问题（LCP）约束。你会发现它的核心调节参数直接就是 Bullet 引擎最底层、最原生的两个术语：

- <b>Constraint Force Mixing (CFM，约束力混合参数)</b>：
  - <b>默认值：0</b>。
  - <b>物理意义</b>：代表约束的“可压缩性”。在底层矩阵解算时，它被加到系统矩阵的对角线上。如果为 0，说明约束是<b>绝对刚性</b>的，不允许任何违规位移；如果大于 0，则允许约束在受到巨大撞击时产生轻微的渗透或软化，防止数值解算爆炸。
- <b>Error Reduction Parameter (ERP，误差削减参数)</b>：
  - <b>默认值：0.2</b>。
  - <b>物理意义</b>：决定了“在下一帧中，当前的约束位置误差会被修正多少”。因为数值计算存在舍入误差，碎块在剧烈运动时往往会轻微脱节。ERP = 0.2 意味着每一帧解算器会把物体往正确位置“拉回” 20%。值越高，拉回越硬越快，但太高（比如接近 1）会导致关节剧烈抖动。

### 2. Glue（胶水/断裂约束面板）

<b>Glue</b> 的底层逻辑最为特殊，它在解算时是一个“全或无（All or Nothing）”的剔除机制。

- <b>Strength（强度 / 断裂阈值）</b>：
  - 这是你纸上写的 <code>threshold</code>。
- <b>Propagation Rate / Iterations（裂纹传播率 / 迭代次）</b>：
  - 这是 Houdini 特有的高级封装。

### 3. Soft（软约束面板）

我们在前一轮讨论过，<b>Soft</b> 在底层映射的是原生的 <code>btGeneric6DofSpring2Constraint</code>。

- <b>Stiffness（10） & Damping Ratio（1）</b>：
  - 底层直接转换为弹簧系统的回复力。
  - 注意看它与 Hard 面板的区别：Hard 面板让你通过控制 CFM/ERP 来被动调整硬度，而 Soft 面板则把这个复杂的底层转化锁在了后台，让你可以直接用符合人类直觉的“刚度”和“阻尼比（1 对应临界阻尼）”来调车速、悬挂或者金属弯曲。
</content>
</page>
