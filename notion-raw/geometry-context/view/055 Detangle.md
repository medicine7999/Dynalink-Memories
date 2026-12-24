<!-- notion-backup | exported 2026-12-23T06:38:09Z | id 2133d285472680e2b112cbebc9661c58 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2133d285472680e2b112cbebc9661c58 as of 2026-10-26T12:20:06.284Z:
<page url="https://app.notion.com/p/2133d285472680e2b112cbebc9661c58" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2fe3d285-4726-804a-a2ea-007a7bef8556">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2133d285472680e2b112cbebc9661c58","分类":"Vellum","名称":"Detangle","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2fe3d285-4726-804a-a2ea-007a7bef8556","name":"detangle","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/26ddc98f-fa56-4595-a9b7-33165ea0044b/detangle.svg"}}</iconMetadata>
<content>
这是一个能量最小化问题。

Detangle SOP 没有时间状态，但具备完整约束与迭代的几何求解器，相当于一个foreach循环构造的iteration。

该算法通过计算使穿透与重叠最小化的位移向量，将相互穿透的部分分离开来。

它通常在约束求解之后作为后处理步骤运行。

在具体计算中，Detangle 会检测线段与线段、曲线与曲线之间的纠缠程度，其核心目标是求解如何移动点的位置，从而使几何交叉数量与缠绕能量有效下降。

<p />
</content>
</page>
