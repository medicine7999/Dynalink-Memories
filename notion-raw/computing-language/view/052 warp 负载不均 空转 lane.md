<!-- notion-backup | exported 2026-12-22T21:54:20Z | id 4013d2854726816eab3fc277e8d2e45b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726816eab3fc277e8d2e45b as of 2026-11-01T15:09:20.154Z:
<page url="https://app.notion.com/p/4013d2854726816eab3fc277e8d2e45b">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d2854726816eab3fc277e8d2e45b","分类":"硬件","名称":"warp 负载不均 空转 lane"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
warp 负载不均（空转 lane）。

- 一个 warp 有 32 个线程，锁步执行同一条指令。如果各线程的工作量不同，或者走了不同分支，先做完的 lane 只能等着，整个 warp 的耗时由最慢的那个线程决定。
- 在稀疏网格解算里会放大这个问题。活跃区域形状不规则，边界 tile 里只有一部分体素是活跃的，邻居查找也要判断存不存在。于是同一个 warp 里有的线程在算、有的在跳过，访存也不连续（无法 coalesce）。
</content>
</page>
