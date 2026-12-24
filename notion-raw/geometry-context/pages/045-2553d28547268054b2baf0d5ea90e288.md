<!-- notion-backup | exported 2026-12-22T22:07:30Z | id 2553d28547268054b2baf0d5ea90e288 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d28547268054b2baf0d5ea90e288 as of 2026-06-19T19:55:47.446Z:
<page url="https://app.notion.com/p/2553d28547268054b2baf0d5ea90e288" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-8032-8b5f-007a6f6064ec">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d28547268054b2baf0d5ea90e288","分类":"原理","名称":"SDF Gradient ","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-8032-8b5f-007a6f6064ec","name":"openvdb","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/bdea8e92-d164-4b5c-8928-2c1762dbcd26/openvdb.svg"}}</iconMetadata>
<content>
SDF的梯度就是对 SDF 函数做空间上的偏导数

设 SDF 是一个函数

$φ(x, y, z)$

那么它的梯度是

$$
∇φ(x, y, z) = (∂φ/∂x, ∂φ/∂y, ∂φ/∂z)
$$

- 梯度指出距离变化最快的方向
- 对于 SDF 而言，这个方向就是指向最近表面的方向
- 并且在理想的 SDF 中，这个梯度是一个单位向量（即法线方向<b>）</b>，即$∇φ ≈ N$

<p />
</content>
</page>
