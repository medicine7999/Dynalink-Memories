<!-- notion-backup | exported 2026-12-22T21:52:00Z | id 3f73d2854726803dbb70db7070de96d3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3 as of 2026-11-10T04:21:24.073Z:
<page url="https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3">
<page-discussions discussion-count="1" url="pageDiscussions://3f73d285-4726-803d-bb70-db7070de96d3">
<example-discussions>
<discussion id="discussion://3f73d285-4726-803d-bb70-db7070de96d3/3f73d285-4726-803d-bb70-db7070de96d3/4ff3d285-4726-82ed-b948-031e47bac44d" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-804f-b338-001d9a106f5b" url="https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3?d=4ff3d285472682edb948031e47bac44d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T21:37:39.440Z"><code>GU_DetailHandle</code> 的引用计数与深浅拷贝；一份 sim data 被多个 sim object 引用以节约内存。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3","主题分组":"约束网络与DOP","分类":"技巧","名称":"关于constraints attach","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
dop的geometry spreadsheet面板直接对应了HDK的封装引用sim object→sim data，所以说从dop中读取缓存，选中例如pop object等路径的时候，实际在读取sim object下的sim data。

为什么要这么做呢？实际上一份sim data数据可以被多个sim object引用，这样复用了数据以节约内存。

rbdbulletsolver淘汰了constraint relationship network这个节点，而用attach的方式，使得dop的geometry spreadsheet面板内不会出现constraint的sim object，而是附着在geometry上，等价于创建了邻接矩阵以存储约束属性
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://3f73d285-4726-803d-bb70-db7070de96d3/3f73d285-4726-803d-bb70-db7070de96d3/4ff3d285-4726-82ed-b948-031e47bac44d" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-804f-b338-001d9a106f5b" url="https://app.notion.com/p/3f73d2854726803dbb70db7070de96d3?d=4ff3d285472682edb948031e47bac44d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T21:37:39.440Z" by-you="true"><code>GU_DetailHandle</code> 的引用计数与深浅拷贝；一份 sim data 被多个 sim object 引用以节约内存。</comment>
</discussion>
</discussions>
