<!-- notion-backup | exported 2026-12-23T06:39:37Z | id 4013d28547268106a541e6e68a6d07b6 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268106a541e6e68a6d07b6 as of 2026-10-22T14:33:13.321Z:
<page url="https://app.notion.com/p/4013d28547268106a541e6e68a6d07b6">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d28547268106a541e6e68a6d07b6","分类":"解算框架与DOP结构","名称":"TimeInc","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
可以把它看成一条流水线，每一级在上一级的基础上再乘或除一次。下面用具体数字走一遍。

<b>第 1 级：FPS 决定"一帧多长"</b>

```javascript
1 / 24 = 0.04167 秒
```

在普通 SOP 里（不在任何求解器中），@TimeInc 就停在这一级，永远等于 1/\$FPS。

<b>第 2 级：DOP Network 的 Substeps 把一帧切成 N 份</b>

Timestep 的默认表达式是 <code>1/($FPS × Substeps)</code>：

```javascript
Substeps = 2  →  0.04167 / 2 = 0.02083 秒
```

<b>第 3 级：求解器内部可能再切一次</b>

FLIP 的 Min/Max Substeps（按 CFL 自适应）、Pyro 的 Substeps、GasSubstep 节点等，会在 DOP 步长的基础上继续细分。自适应的情况下，每一步的长度可能都不一样：

```javascript
FLIP 这一步再切 2 份  →  0.02083 / 2 = 0.01042 秒
```

<b>第 4 级：节点上的 Time Scale 做最后的缩放</b>

在 Geometry Wrangle、Gas 微解算器上（Pyro Solver 的 Time Scale 最终也作用在这一级）：

```javascript
Use Timestep 开，Time Scale = 0.5  →  0.01042 × 0.5 = 0.00521 秒   ← 这就是你读到的 @TimeInc
Use Timestep 关，Time Scale = 0.5  →  @TimeInc = 0.5 秒（前面三级全被忽略）
```

<b>合起来的公式（Use Timestep 开）</b>

```javascript
@TimeInc = 1 / ($FPS × DOP Substeps × 求解器内部细分) × Time Scale
```

<b>DOP Network 的 Scale Time 为什么不在公式里</b>

它不改变每一步的长度，改的是<b>每帧要推进多少仿真时间</b>：

```javascript
每帧仿真时间 = Scale Time / $FPS
```

Scale Time = 0.5 时，每帧只推进 0.02083 秒的仿真时间。步长不变，每帧需要走的步数就减半了。所以前面说用它做慢动作时通常要加 substeps，才能保持每帧的步数足够。

<b>总结</b>

| 设置 | 影响的是什么 |
| --- | --- |
| \$FPS | 起点：一帧的秒数 |
| DOP Substeps | 步长 ÷ N |
| 求解器内部 substeps / CFL | 步长再 ÷ M（可能自适应变化） |
| 节点 Time Scale | 步长 × scale（或在 Use Timestep 关时直接替换） |
| DOP Scale Time | 不改步长，只改每帧推进的仿真时间 |
</content>
</page>
