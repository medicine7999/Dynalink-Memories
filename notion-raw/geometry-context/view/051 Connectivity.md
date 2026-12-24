<!-- notion-backup | exported 2026-12-23T06:37:28Z | id 24a3d2854726804d827ceb0bba405066 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/24a3d2854726804d827ceb0bba405066 as of 2026-02-05T13:05:12.343Z:
<page url="https://app.notion.com/p/24a3d2854726804d827ceb0bba405066">
<page-discussions discussion-count="1" url="pageDiscussions://24a3d285-4726-804d-827c-eb0bba405066">
<example-discussions>
<discussion id="discussion://24a3d285-4726-804d-827c-eb0bba405066/24a3d285-4726-804d-827c-eb0bba405066/57e3d285-4726-8358-9c5b-03ef7b4f105f" comment-count="1" resolved="false" type="comment" context="page">
<comment id="3c23d285-4726-80e2-876b-001dfb11adec" url="https://app.notion.com/p/24a3d2854726804d827ceb0bba405066?d=57e3d285472683589c5b03ef7b4f105f&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-08-20T22:46:10.905Z">分岛算法</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/24a3d2854726804d827ceb0bba405066","分类":"原理","名称":"<b>Connectivity</b>","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
判断几何的 拓扑连通性，本质上就是把几何看作一个 图，然后在这个图里做 连通分量搜索

Point Connectivity：如果两个面（Primitive）共享同一个点，就认为它们相邻。

Primitive Connectivity：如果两个面共享一条完整的边（而不仅仅是点），就认为它们相邻。

建图：从几何数据结构抽取邻接关系。

遍历：用 BFS 或 DFS 遍历未访问过的节点。

划分：每遍历到的一组节点就是一个连通分量。

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://24a3d285-4726-804d-827c-eb0bba405066/24a3d285-4726-804d-827c-eb0bba405066/57e3d285-4726-8358-9c5b-03ef7b4f105f" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="3c23d285-4726-80e2-876b-001dfb11adec" url="https://app.notion.com/p/24a3d2854726804d827ceb0bba405066?d=57e3d285472683589c5b03ef7b4f105f&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-08-20T22:46:10.905Z" by-you="true">分岛算法</comment>
</discussion>
</discussions>
