<!-- notion-backup | exported 2026-12-22T22:00:30Z | id 2553d2854726807d8ea7e90f50ca6577 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d2854726807d8ea7e90f50ca6577 as of 2026-10-26T05:06:39.514Z:
<page url="https://app.notion.com/p/2553d2854726807d8ea7e90f50ca6577" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-8032-8b5f-007a6f6064ec">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d2854726807d8ea7e90f50ca6577","分类":"原理","名称":"VDB Data Structure（配图重写） ","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-8032-8b5f-007a6f6064ec","name":"openvdb","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/bdea8e92-d164-4b5c-8928-2c1762dbcd26/openvdb.svg"}}</iconMetadata>
<content>
- <b>分层树（Hierarchical Tree）</b> 多级节点的层次化树结构，借鉴了八叉树的多层次空间细分，但并非严格意义上一层只能 8 个子节点的规则八叉树。每一层都有不同的分辨率，越靠近根节点体素块越大，越靠近叶节点体素块越精细。
- <b>非均匀分辨率和块状存储</b>      不同于八叉树每次只能划分 8 个子节点，OpenVDB 会把空间划分成8\^3或者其他大小的leaf node
- <b>哈希+ 层级索引</b>       在树状结构里对每个节点采用了块状（leaf node）存储，每个块内部又有不同的存储/压缩机制。为了高效地对体素块进行插值/访问/插入/删除操作，OpenVDB 会先通过哈希找到对应块在大尺度上的位置，然后才会往更深的层次做精细查找，加速对体素块的定位和访问。
- <b>稀疏存储</b>     OpenVDB 做了更多的内存布局和索引结构优化，在块状存储、空区跳过等方面针对大规模稀疏体素的优化

<p />

<p />
</content>
</page>
