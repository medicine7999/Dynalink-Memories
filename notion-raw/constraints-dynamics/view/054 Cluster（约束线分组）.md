<!-- notion-backup | exported 2026-12-22T22:01:00Z | id 1e43d285472680d698f5e48686cf6070 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e43d285472680d698f5e48686cf6070 as of 2026-11-10T04:21:24.197Z:
<page url="https://app.notion.com/p/1e43d285472680d698f5e48686cf6070">
<page-discussions discussion-count="1" url="pageDiscussions://1e43d285-4726-80d6-98f5-e48686cf6070">
<example-discussions>
<discussion id="discussion://1e43d285-4726-80d6-98f5-e48686cf6070/1e43d285-4726-80d6-98f5-e48686cf6070/2223d285-4726-8295-9533-833126d7ebac" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-8046-8e0b-001d2d1a1c24" url="https://app.notion.com/p/1e43d285472680d698f5e48686cf6070?d=2223d285472682959533833126d7ebac&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T18:41:05.674Z">关联雪地升起那一篇</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1e43d285472680d698f5e48686cf6070","主题分组":"约束生成与编辑","分类":"技巧","名称":"Cluster（约束线分组）"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<code>RBD Cluster</code> 用 Voronoi 噪声在空间里分出了 20 个大块，它最后处理约束线时，<b>不会</b>分出 20 种不同强度的组，而是只把这 1000 根线归为 <b>2 类</b>。

第一类叫<b>簇内约束（intracluster）</b>。不管这根线是在第 1 大块内部，还是在第 20 大块内部，只要它连接的两个点属于同一个大块，就统统归入这一类。我们通常会给这一类线统一设置一个高强度（比如 10000），保证这 20 个大块各自的内部能紧紧抱团。

第二类叫<b>簇间约束（clustertocluster）</b>。也就是所有处于这 20 个大块交界缝隙上的线，统统归入这一类。我们会给这一类线统一设置一个低强度（比如 100），让大块与大块之间的接缝变脆，一撞就先沿着大块的边界裂开。

所以它本质上只做了一个“块内部”和“块边界”的二选一划分，只有两种基础强度。如果你想要让不同区域的约束线真的有几十种强弱不同的梯度变化，只需要在后面的 <code>RBD Constraint Properties</code> 节点里把强度噪声（Strength Noise）勾上，让它在高强度和低强度的基础上再叠加一层随机变化就可以了。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e43d285-4726-80d6-98f5-e48686cf6070/1e43d285-4726-80d6-98f5-e48686cf6070/2223d285-4726-8295-9533-833126d7ebac" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-8046-8e0b-001d2d1a1c24" url="https://app.notion.com/p/1e43d285472680d698f5e48686cf6070?d=2223d285472682959533833126d7ebac&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T18:41:05.674Z" by-you="true">关联雪地升起那一篇</comment>
</discussion>
</discussions>
