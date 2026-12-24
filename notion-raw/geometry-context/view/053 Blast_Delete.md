<!-- notion-backup | exported 2026-12-23T06:37:45Z | id 2243d28547268070ae89e4feea1a1fc3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2243d28547268070ae89e4feea1a1fc3 as of 2025-07-26T14:41:24.823Z:
<page url="https://app.notion.com/p/2243d28547268070ae89e4feea1a1fc3">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2243d28547268070ae89e4feea1a1fc3","分类":"原理","名称":"Blast/Delete","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<ul>
<li>
Blast/Delete 节点不会在 <code>GA_Detail</code> 上逐个删除数组，而是先创建一个新的空 <code>GA_Detail</code>，然后一次性将需要保留的数组整块复制过去，最后用结果替换原 <code>GA_Detail</code>
</li>
<li>
 <code>removepoint()</code> 则是高频率随机删除，每删除一个点都会触发一次对 GA 索引的延迟删除标记。
</li>
</ul>
</content>
</page>
