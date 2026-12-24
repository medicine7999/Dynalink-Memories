<!-- notion-backup | exported 2026-12-23T06:38:54Z | id 22e3d285472680b7bebefe74cac67f41 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/22e3d285472680b7bebefe74cac67f41 as of 2026-10-22T14:33:31.516Z:
<page url="https://app.notion.com/p/22e3d285472680b7bebefe74cac67f41" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/22e3d285472680b7bebefe74cac67f41","分类":"场运算与滤波","名称":"Speed Field","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
- <b>Speed（速率）是标量</b>：
  - 它只表示物体运动的快慢，即<b>大小，</b>不包含方向信息。
- <b>Velocity（速度）是矢量 </b>：
  - 它不仅表示物体运动的快慢，还包含<b>运动的方向</b>。

<code>speed</code> = <code>length(vel)</code>

填入各微求解器的 <b>Stencil Field</b>，体素值 > 0.5 才会被计算。

| 步骤 | 节点 | 关键设置 |
| --- | --- | --- |
| 1 | <b>Gas Analysis</b> | Source Field=<code>vel</code> ➜ Analysis=<code>Length</code> ➜ Dest Field=<code>speed</code> |
| 2 | （可选）<b>Gas Field Wrangle</b> | <code>speed = fit(clamp(speed, minv, maxv), minv, maxv, 0, 1);</code>把速度幅值拉到 0-1，方便阈值控制 |
| 3 | 目标微求解器（Turbulence、Advect Field…） | <b>Stencil Field</b>=<code>speed</code> |

Speed Field本质上是个阈值，Gas analysis计算vel的length，并作为stencil field参与后续vel场的激活范围

- <b>Speed Field</b>：vel 向量场在每个体素的欧几里得范数（即速度大小）。
- <b>Gas Analysis DOP</b>：官方提供的“多用途字段分析”微求解器，能够把 vel → speed，实现速度幅值的标量化。([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/gasanalysis.html))
- <b>Stencil Field</b>：许多微求解器（Advect Field、Turbulence、Disturb、Velocity Scale …）都带有 <i>Stencil Field</i> 参数；只有当对应体素的 <b>Stencil Field 值 > 0.5</b> 时，该体素才会被当前算子更新。([SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/gasadvectfield.html), [SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/gasturbulence.html))
  - 典型用途：用 speed 这种标量掩膜，把干扰、湍流、粘性等效果限制在“高速区”或“低速区”。

<p />
</content>
</page>
