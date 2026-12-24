<!-- notion-backup | exported 2026-12-23T06:36:52Z | id 1e63d285472680219517e8d4b80d73e4 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d285472680219517e8d4b80d73e4 as of 2026-09-02T03:06:32.546Z:
<page url="https://app.notion.com/p/1e63d285472680219517e8d4b80d73e4" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d285472680219517e8d4b80d73e4","分类":"Solver Pipeline（主流程）","名称":"Under-Resolved Particles","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
Particle Motion 面板下，Under-Resolved Particles 用于控制两类粒子的处理方式：一类是离开网格狭窄带（narrow-band）的粒子，另一类是在速度网格上无法采样到有效速度的粒子。

- No Detection：不做检测或标记，under-resolved 粒子将按自身速度继续运动，不采样网格速度也不会被删除，这可能导致粒子在边界处穿透几何体。
- Detect Only：仅标记 <code>underresolved</code> 属性。
- Treat as Ballistic：将粒子视为抛射体，仅使用粒子自身速度运动，不参与网格速度采样即不参与压力解算。
- Use Extrapolated Velocity：当启用 Gas Extrapolate microsolver 时，让 under-resolved 粒子从网格读取外推速度场来更新位置，能有效减少高速喷溅产生的"细丝"状尾迹，使边界外的粒子运动更自然流畅。
- Kill：直接删除所有 under-resolved 粒子。
</content>
</page>
