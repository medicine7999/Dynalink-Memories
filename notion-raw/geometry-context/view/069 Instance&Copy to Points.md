<!-- notion-backup | exported 2026-12-23T06:42:00Z | id 1e03d285472680b2b9c0e6adf7b3fa06 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06 as of 2026-06-22T08:59:15.790Z:
<page url="https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06">
<page-discussions discussion-count="1" url="pageDiscussions://1e03d285-4726-80b2-b9c0-e6adf7b3fa06">
<example-discussions>
<discussion id="discussion://1e03d285-4726-80b2-b9c0-e6adf7b3fa06/1e03d285-4726-80b2-b9c0-e6adf7b3fa06/00e3d285-4726-826e-ba21-83c0d008c867" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40e3d285-4726-8084-80ae-001d6693a897" url="https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06?d=00e3d2854726826eba2183c0d008c867&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-04T03:27:13.346Z">其实就是packed object，复用几何体，不共用变换矩阵</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06","分类":"原理","名称":"Instance&Copy to Points","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
几何体只存一份顶点／索引缓冲区，所有实例都引用这份数据，只在各自的变换矩阵、材质参数等小量属性上有所区别。

减少 Draw Call：一次 instanced 绘制就能产生 N 个对象，避免对每个对象单独发起渲染调用。

是否是 instance 取决于 Pack and Instance 选项。

- 独立复制：几何数据全面复制到每个目标点，占用完整内存。
- instance：先封装为 Packed Geometry primitive，然后复制的是引用 + 变换矩阵,所有复制共享同一几何数据，节约内存
- <b>独立复制：</b> 是“显式表达”，数据冗余，秩（Rank）极高。
- <b>Instance：</b> 是“隐式表达”，利用\*\*基（Reference）<b>与</b>系数矩阵（Transform List）\*\*的乘积来构造结果。
- 在<b>面向对象编程</b>中，“instance” 指的是某个类（class）的一个具体对象。例如：<code>Car</code> 是一个类，而 <code>myCar = new Car()</code> 就是它的一个 <b>instance</b>。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e03d285-4726-80b2-b9c0-e6adf7b3fa06/1e03d285-4726-80b2-b9c0-e6adf7b3fa06/00e3d285-4726-826e-ba21-83c0d008c867" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40e3d285-4726-8084-80ae-001d6693a897" url="https://app.notion.com/p/1e03d285472680b2b9c0e6adf7b3fa06?d=00e3d2854726826eba2183c0d008c867&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-04T03:27:13.346Z" by-you="true">其实就是packed object，复用几何体，不共用变换矩阵</comment>
</discussion>
</discussions>
