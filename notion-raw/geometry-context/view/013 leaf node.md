<!-- notion-backup | exported 2026-12-22T21:52:53Z | id 4013d28547268122aef4f6cb52ee0840 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268122aef4f6cb52ee0840 as of 2026-10-26T05:11:40.815Z:
<page url="https://app.notion.com/p/4013d28547268122aef4f6cb52ee0840" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-8032-8b5f-007a6f6064ec">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d28547268122aef4f6cb52ee0840","分类":"原理","名称":"leaf node","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-8032-8b5f-007a6f6064ec","name":"openvdb","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/bdea8e92-d164-4b5c-8928-2c1762dbcd26/openvdb.svg"}}</iconMetadata>
<content>
LeafNode 在 OpenVDB 里是精确定义的专有名词：它是树深度固定的第 0 层，每个 LeafNode 装 8×8×8 = 512 个体素，配置 (5,4,3) 从叶往上读，上层的 InternalNode 分别索引 16³ 和 32³，RootNode 用 hash map、子节点数不受限；

LeafNode 只有 ValueMask，InternalNode 有 ChildMask + ValueMask 两套掩码。这是一整套有严格语义的东西。

tile 也一样是 OpenVDB 的术语——tile value 指内部节点上不分配子节点、直接存一个常量来代表整个子块。
</content>
</page>
