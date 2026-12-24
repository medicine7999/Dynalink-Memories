<!-- notion-backup | exported 2026-12-22T21:58:00Z | id 3543d28547268060bf03c5dc623d1f2c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3543d28547268060bf03c5dc623d1f2c as of 2026-11-10T04:21:24.528Z:
<page url="https://app.notion.com/p/3543d28547268060bf03c5dc623d1f2c">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/3543d28547268060bf03c5dc623d1f2c","主题分组":"模拟案例与应用","分类":"原理","名称":"Voronoi fracture & Boolean fracture（可以重写了）","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 预切割阶段 Voronoi fracture & Boolean fracture

- connectivity为每个pieces在primitive层级创建分组（声明class属性）
- <span discussion-urls="discussion://3543d285-4726-8060-bf03-c5dc623d1f2c/5b65f8ef-b4e0-42c6-b0cf-5c05a93ba44f/4113d285-4726-8064-b268-001c95637c5f">packed将pieces打包并计算质心属性（point attributes）</span>
- <span discussion-urls="discussion://3543d285-4726-8060-bf03-c5dc623d1f2c/35b58722-45d2-44ed-8b75-b616a043c222/4113d285-4726-8064-b268-001c95637c5f">Assemble为以上步骤二合一节点为assemble</span>
- 打包的几何体中保存了对象的变换矩阵、点的位置和拓扑等信息。
- 这些几何体被用于dop中的<code>RBD Packed Object</code>
- 两个节点在前面的内外面标记（group），和后期的分组处理都是一样的

<image source="../assets/3543d28547268060bf03c5dc623d1f2c/image.png" />

实际上还是做一个Delaunay 三角剖分，Delaunay 三角剖分是连接 Voronoi 图中相邻生成点的直线图，两者在计算几何和拓扑学上互为对偶图。

<image source="../assets/3543d28547268060bf03c5dc623d1f2c/2-image.png" />

<image source="../assets/3543d28547268060bf03c5dc623d1f2c/2-2-image.png" />

pack前后usagememory降低了
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://3543d285-4726-8060-bf03-c5dc623d1f2c/35b58722-45d2-44ed-8b75-b616a043c222/4113d285-4726-8064-b268-001c95637c5f" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="inline" text-context="packed将pie...点为assemble">
<comment id="4113d285-4726-80c5-be59-001d364d7493" url="https://app.notion.com/p/3543d28547268060bf03c5dc623d1f2c?d=4113d28547268064b268001c95637c5f&amp;pvs=42#35b5872245d244ed8b75b616a043c222" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-07T21:37:07.978Z" by-you="true">其实没写清楚这是打包成点属性（位移变换）和凹面体</comment>
</discussion>
</discussions>
