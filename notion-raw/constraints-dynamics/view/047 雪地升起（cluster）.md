<!-- notion-backup | exported 2026-12-22T21:54:00Z | id 1fd3d285472680f6aafff6166a6c60c8 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fd3d285472680f6aafff6166a6c60c8 as of 2026-11-10T04:21:25.479Z:
<page url="https://app.notion.com/p/1fd3d285472680f6aafff6166a6c60c8" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2843d285-4726-807e-ab4b-007a6247db47">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1fd3d285472680f6aafff6166a6c60c8","主题分组":"模拟案例与应用","分类":"技巧","名称":"雪地升起（cluster）","求解器":"Vellum"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2843d285-4726-807e-ab4b-007a6247db47","name":"vellumconstraints","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/a1cbd387-811d-4023-b7c8-e244c78ed50d/vellumconstraints.svg"}}</iconMetadata>
<content>
### 雪地升起

<image source="../assets/1fd3d285472680f6aafff6166a6c60c8/2-image.png" />

内部改动：使用体积（VDB/SDF）选中粒子并设置 <code>@stopped</code> 以冻结其运动。

<image source="../assets/1fd3d285472680f6aafff6166a6c60c8/2-2-image.png" />

<image source="../assets/1fd3d285472680f6aafff6166a6c60c8/屏幕截图_2025-05-29_225623.png" />

<image source="../assets/1fd3d285472680f6aafff6166a6c60c8/屏幕截图_2025-05-29_225656.png" />

<image source="../assets/1fd3d285472680f6aafff6166a6c60c8/image.png" />

<code>@constraint_tag</code>：每条约束自动带上的字符串属性，默认等于生成该批约束的 Vellum Constraints SOP 的节点名。

Glue 相关：

- Cluster Glue：将同一 cluster 内粒子粘结为刚性块。
- Connection Glue：跨 cluster 的较弱粘结，用于整体连贯性。

要点：是否启用 Glue Search 决定粘结方式与邻接关系的构建。
</content>
</page>
