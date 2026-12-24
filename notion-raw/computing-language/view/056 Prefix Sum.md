<!-- notion-backup | exported 2026-12-22T21:57:40Z | id 4013d285472681a89748c5f3b8c6981a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681a89748c5f3b8c6981a as of 2026-11-05T15:46:49.066Z:
<page url="https://app.notion.com/p/4013d285472681a89748c5f3b8c6981a">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681a89748c5f3b8c6981a","分类":"硬件","名称":"Prefix Sum"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
数据依赖图的拓扑重构 算法能否成功进行这种映射，取决于其内部的数据依赖（Data Dependency）。

在串行逻辑中，强依赖表现为 $x_i = g(x_{i-1})$，在图论中这是一个严格的线性有向无环图（DAG）。

打破这种“本性串行”的错觉，就是对这个 DAG 进行拓扑重排。

并行前缀和（Parallel Prefix Sum / Scan）算法，就是将线性的依赖链通过树状结构重新映射。这就好比在流形上找到了无数个可以独立处理的局部坐标系（Local Patches），在这些局部空间内进行并发计算，最后再在宏观尺度上进行归约（Reduction）拼接。
</content>
</page>
