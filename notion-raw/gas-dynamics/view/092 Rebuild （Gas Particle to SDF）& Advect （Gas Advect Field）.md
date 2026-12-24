<!-- notion-backup | exported 2026-12-23T11:41:17Z | id 1df3d285472680f7917bc3f6ec560ab3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3 as of 2026-11-04T04:18:03.665Z:
<page url="https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3","分类":"Solver Pipeline（主流程）","名称":"Rebuild （<b>Gas Particle to SDF）</b>& Advect （<b>Gas Advect Field）</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
## Rebuild

<image source="../assets/1df3d285472680f7917bc3f6ec560ab3/image.png" />

Rebuild 这一步用 Gas Particle to SDF 从粒子重建液面 SDF。节点方法和公式见 <mention url="https://app.notion.com/p/2553d285472680d5a43af4acd67f04af">VDB From Particles & Gas Particle to SDF（距离场）</mention>。

Advect则是时间积分对SDF位置的更新。

Advect 的完整笔记已拆成独立页面：<mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>

<p />
</content>
</page>
