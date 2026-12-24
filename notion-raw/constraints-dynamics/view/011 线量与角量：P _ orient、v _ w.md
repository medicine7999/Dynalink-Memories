<!-- notion-backup | exported 2026-12-22T21:52:30Z | id 40d3d285472681278651d3d2c1e36858 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40d3d285472681278651d3d2c1e36858 as of 2026-11-10T04:21:21.791Z:
<page url="https://app.notion.com/p/40d3d285472681278651d3d2c1e36858">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/40d3d285472681278651d3d2c1e36858","主题分组":"基础原理","分类":"原理","名称":"线量与角量：P / orient、v / w","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
平移和旋转是同一套结构：状态、变化率、一步的变化量一一对应。差别只在最后一步：位置用加法更新，朝向用四元数乘法更新。

|  | 线（平移） | 角（旋转） |
| --- | --- | --- |
| 状态 | <code>@P</code> 位置 | <code>p@orient</code> 朝向 |
| 变化率 | <code>@v</code>，单位/秒 | <code>v@w</code>，弧度/秒；方向是转轴，长度是转速 |
| 一步的变化量 | <code>@v * dt</code>，位移 | <code>v@w * dt</code>，旋转向量；方向是 axis，长度是 angle |
| 更新 | <code>P = P + v * dt</code> | <code>orient = exp(w * dt) * orient</code> |
| 惯性 | <code>mass</code> | 惯性张量 I |
| 驱动 | 力 F | 力矩 T |
| 在 r 处受冲量 J | <code>Δv = J / m</code> | <code>Δw = I⁻¹ (r × J)</code> |

图上的「旋转量 = axis + angle」是两个量合成一个向量：w \* dt 的方向是 axis，长度是 angle。它是向量，不是轴和角相加。

### Bullet 一步里 v 和 w 的位置

1. 读 <code>P</code> <code>orient</code> <code>v</code> <code>w</code>。
2. 力和力矩改 <code>v</code> <code>w</code>。
3. 约束和碰撞用冲量改 <code>v</code> <code>w</code>。冲量打在偏离质心的点上时，同时改线速度和角速度，这就是雅可比 J 里有角速度列的原因。
4. 用修正后的 <code>v</code> <code>w</code> 积分出新的 <code>P</code> <code>orient</code>。

所以 Bullet 的 <code>w</code> 是求解量，和 <code>v</code> 同级：先解 <code>w</code>，再由 <code>w</code> 得到 <code>orient</code>。第 4 步的旋转写成 VEX：

```c
vector4 dq = quaternion(v@w * @TimeInc);  // 旋转向量 -> 四元数，弧度
p@orient = qmultiply(dq, p@orient);       // w 在世界空间，所以 dq 左乘
```

这段只说明积分在做什么，Bullet 内部已经做了，不需要自己写。

### Houdini 里的注意点

- <code>v@w</code> 的单位是弧度/秒（RBD Packed Object 文档）。RBD Point Object 的 Angular Velocity 参数用度/秒，两者不要混。
- <code>orient</code> 是绕 <code>pivot</code> 的朝向；直接改 <code>orient</code> 不用同步 packed transform，Bullet 在时间步结束时更新。
- SOP 里的 <code>v</code> <code>w</code> 要 <code>inheritvelocity</code> 非零才覆盖初速度。
- 休眠同样分线、角两个阈值：<code>bullet_linear_sleep_threshold</code>、<code>bullet_angular_sleep_threshold</code>。

### 和 Vellum 对比

|  | Bullet | Vellum 头发 | Vellum 布料等 |
| --- | --- | --- | --- |
| 旋转状态 | 每个刚体都有 <code>orient</code> | 点上有 <code>orient</code> | 不需要 |
| 角速度 | <code>w</code> 是求解量 | 有 <code>w</code>，但属于约束解完之后的结果 | 不需要 |
| 求解什么 | 用冲量解 <code>v</code> <code>w</code>，再积分 | 把 <code>orient</code> 投影到满足约束，再反推 <code>w</code> | 只投影 <code>P</code>，再反推 <code>v</code> |

Vellum 不是完全不管角速度。头发需要点朝向和对应的角速度，还带 <code>orientprevious</code>、<code>orientlast</code>、<code>wprevious</code>、<code>wlast</code>，<code>inertia</code> 是点抵抗头发旋转约束的能力，为 0 时点不旋转。反推的关系和 <code>v = (x_new - x_old) / dt</code> 同构：<code>w ≈ 2 * Im(q_new * conj(q_old)) / dt</code>（小角度近似，这是通用 XPBD 写法，未核对 Vellum 内部实现）。

相关：<mention url="https://app.notion.com/p/4023d285472681049a0ac73c1802fbe7">位置约束与速度约束 Vellum 与 Bullet </mention>、<mention url="https://app.notion.com/p/2783d2854726807cbadbd05a787ef290">Bullet Solver 流程图</mention>、<mention url="https://app.notion.com/p/4013d285472681b58f10ce2e1fd2c60b">旋转的导数：李群与李代数</mention>
</content>
</page>
