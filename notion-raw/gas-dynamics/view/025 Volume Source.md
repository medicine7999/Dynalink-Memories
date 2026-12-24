<!-- notion-backup | exported 2026-12-23T06:38:01Z | id 26c3d285472680cfad6dc62aeaebb9c3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/26c3d285472680cfad6dc62aeaebb9c3 as of 2026-10-22T14:33:10.537Z:
<page url="https://app.notion.com/p/26c3d285472680cfad6dc62aeaebb9c3" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/26c3d285472680cfad6dc62aeaebb9c3","分类":"燃烧与发射源","名称":"Volume Source","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<code>Volume Source</code> 节点的 Source Mode 决定了输入的体积场到目标模拟场的数值操作。

实际上是打包了sop merge field 导入sop的volume数据，打包了gas calculate/gas linear combination计算

- <b>Copy</b>
  - 直接用 source 值覆盖 target 值。
  - 常见于初始化场景，例如初始温度场、初始燃料分布。
- <b>Add</b>
  - target = target + source
  - 把源场累加到目标场。
  - 常见于持续注入燃料、速度、密度，形成累积效果。
- <b>Pull</b>
  - target = lerp(target, source, scale)
  - 相当于<b>插值拉向 source 值</b>，scale 就像 blending 权重。
  - 典型用法：让流体逐渐收敛到一个速度场，或者让密度场慢慢匹配某个外部场。
  - 数学上是：<code>target += scale * (source - target)</code>。
- <b>Multiply</b>
  - target = target × source
  - 常见于用遮罩控制，比如用体积源当作“开关”，在特定区域调节强度。
- <b>Minimum / Maximum</b>
  - target = min(target, source) 或 target = max(target, source)
  - 用于限制场的上下限，比如阻止温度过低/过高。
</content>
</page>
