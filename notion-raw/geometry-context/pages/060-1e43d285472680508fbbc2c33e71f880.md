<!-- notion-backup | exported 2026-12-23T06:39:40Z | id 1e43d285472680508fbbc2c33e71f880 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e43d285472680508fbbc2c33e71f880 as of 2026-02-12T07:19:10.781Z:
<page url="https://app.notion.com/p/1e43d285472680508fbbc2c33e71f880">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"date:日期:start":"2025-04-30","url":"https://app.notion.com/p/1e43d285472680508fbbc2c33e71f880","分类":"原理","名称":"Ray/Intersect","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
- <code>intersect()</code> 函数与 Ray SOP 相同，都通过 <b>GU\_RayIntersect</b> 类进行射线查询。发送射线的核心调用是 <code>sendRay()</code> / <code>intersectPrim()</code>，它们共用同一套 BVH 遍历逻辑([sidefx.com](https://www.sidefx.com/docs/hdk/class_g_u___ray_intersect.html))。
- BVH 不会在创建 polygon 时立即生成，而是在第一次需要射线查询时才懒加载，构建完成后这个加速结构会被缓存，直到几何体发生修改（增删点或拓扑变化）时才失效。
- Houdini 里“投影”最标准的定义沿法线 / 固定方向 / 最近距离，把点 投影到另一几何表面

<p />
</content>
</page>
