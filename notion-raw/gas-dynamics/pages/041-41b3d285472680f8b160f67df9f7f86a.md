<!-- notion-backup | exported 2026-12-23T11:36:34Z | id 41b3d285472680f8b160f67df9f7f86a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41b3d285472680f8b160f67df9f7f86a as of 2026-11-17T12:31:24.645Z:
<page url="https://app.notion.com/p/41b3d285472680f8b160f67df9f7f86a">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/41b3d285472680f8b160f67df9f7f86a","分类":"稀疏·GPU·性能","名称":"gassubstep","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### reflection（gassubstep）是做什么的

<code>gassubstep</code> 有两个作用：

1. <b>按顺序执行</b>：从输入 1 开始，依次执行接进来的微解算器。
2. <b>把一帧切成几个子步</b>：每个子步把这一串完整跑一遍。

现在有两层 gassubstep：

- <b>外层 </b><b><code>substep</code></b>：真正的子步。它的子步数来自 <code>CONTROLS</code> 上的 <code>substeps</code> 和 <code>cflcond</code>，会根据 vel 场按 CFL 条件决定一帧切几步。这一层必须保留。
- <b>内层 </b><b><code>reflection</code></b>：SideFX 是为 advection reflection 的 double 模式准备的。double 模式下它把每个子步再切成 2 遍：第一遍对流 + 投影，第二遍再反射、对流、投影一次，靠 <code>update_pass</code> 翻转一个开关来区分是第几遍。single 模式和关闭时它只跑 1 遍。
</content>
</page>
