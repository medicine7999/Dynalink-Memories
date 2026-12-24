<!-- notion-backup | exported 2026-12-23T06:39:26Z | id 1e53d285472681418a4ecade1f007625 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472681418a4ecade1f007625 as of 2026-10-22T14:33:04.681Z:
<page url="https://app.notion.com/p/1e53d285472681418a4ecade1f007625" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472681418a4ecade1f007625","分类":"燃烧与发射源","名称":"<b>Temperature Cooling Rate</b><br />","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
- <b>Temperature Cooling Rate</b> 和 <b>Flame Life Span</b> 都直接决定 Pyro 消散速度。
- <b>Temperature Cooling Rate</b> 作用于 <b>temperature</b> 场；<b>Flame Life Span</b> 仅影响 <b>flame</b> 值。
  - temperature 场经 <code>gas advect</code> 驱动 <b>vel</b> 场，也会对后续 <b>Pyro Bake Volume</b> 产生影响。
- <b>Velocity Voxel Scale</b> 用来控制 <b>vel</b> 场分辨率；在不牺牲小细节的前提下，可提升模拟速度。

<image source="../assets/1e53d285472681418a4ecade1f007625/image.png" />

实际上是一个binding了temperature场的gas dissipate

<image source="../assets/1e53d285472681418a4ecade1f007625/image.png" />

这好像被作为一种替代方法来替代这个就是冷却的一个速度，就来替代刚刚那个节点。毕竟它只是一个数值衰减，完全可以用 linear combination 再加一个 Gaussian blur 就可以解决。
</content>
</page>
