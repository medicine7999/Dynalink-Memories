<!-- notion-backup | exported 2026-12-22T21:51:00Z | id 30c3d28547268001bafaca5fae966de7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/30c3d28547268001bafaca5fae966de7 as of 2026-04-13T15:18:36.717Z:
<page url="https://app.notion.com/p/30c3d28547268001bafaca5fae966de7">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/30c3d28547268001bafaca5fae966de7","分类":"原理","名称":"Dijkstra","来源":"","状态":"项目"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
最近在用Gemini对我的知识进行一次大清洗。

知乎上有个作者的文章具有一定参考价值，但他的这个文章结构，大概率是按他遇到问题和解决问题的脑回路来写的：

<p>
“我要做血管特效，查了一下算法是 Dijkstra 最短路径。” 
</p>

<p>
“在蓝图里写 Dijkstra，我得先建个图，也就是邻接矩阵。” 
</p>

“怎么生成矩阵？得用 KNN 找最近的点。”

“啊KNN 暴力算太卡了，我得搞个桶排序来优化！”

他先给出了想要用的算法，然后一步步往前倒推。

这种回溯型写作思路，读起来太混乱了，以图论的视角来排序如下：

1. 生成节点 (Nodes)： 生成表面均匀的点云。
2. 寻找关系 (Edges)： 通过桶排序优化 KNN，查找每个点周围的邻近点。
3. 构建图 (Graph)： 将这些邻居关系写入邻接矩阵。
4. 执行最短路径算法： 基于构建好的邻接矩阵，运行 Dijkstra 算法寻找主干道最短路径。

<p />

<p />
</content>
</page>
