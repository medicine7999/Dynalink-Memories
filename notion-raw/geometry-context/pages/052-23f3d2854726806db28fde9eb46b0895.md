<!-- notion-backup | exported 2026-12-23T06:37:37Z | id 23f3d2854726806db28fde9eb46b0895 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/23f3d2854726806db28fde9eb46b0895 as of 2025-08-02T20:58:23.435Z:
<page url="https://app.notion.com/p/23f3d2854726806db28fde9eb46b0895">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/23f3d2854726806db28fde9eb46b0895","分类":"原理","名称":"<code>Polybridge</code>","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
根据两组边的<b>点序匹配关系</b>，在它们之间创建一个<b>四边形网格带（quad strip）或三角形连接面</b>。

- 两组边（Group A 和 Group B），本质上是两组<b>连续点序列</b>，记作：
  - <code>A = [a₀, a₁, ..., aₙ]</code>
  - <code>B = [b₀, b₁, ..., bₘ]</code>
- 根据点数相等（或插值处理）后，生成如下面片：
  - 对于每对 <code>(aᵢ, aᵢ₊₁)</code> 和 <code>(bᵢ, bᵢ₊₁)</code>：
    - 生成一个面片：<code>[aᵢ, aᵢ₊₁, bᵢ₊₁, bᵢ]</code> （四边形，右手顺序）
- 如果点数不一致，会自动重采样或插值插点。
</content>
</page>
