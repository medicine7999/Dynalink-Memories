<!-- notion-backup | exported 2026-12-22T21:48:34Z | id 41d3d28547268140ac15dde8a9c62dfd -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41d3d28547268140ac15dde8a9c62dfd as of 2026-11-19T15:46:43.458Z:
<page url="https://app.notion.com/p/41d3d28547268140ac15dde8a9c62dfd">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/41d3d28547268140ac15dde8a9c62dfd","主题分组":"约束网络与DOP","分类":"原理","名称":"DOP 的 record 与 Impacts 数据","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
相关：<mention url="https://app.notion.com/p/1e43d285472680c3b01fccb41b45dd64">DOP Import Records & Impulse</mention> · <mention url="https://app.notion.com/p/4013d285472681eeb7c2e5448b0eefed">DOP Details View</mention>

record 是 DOP 数据的通用存储格式，不是“事件”，也不和“状态数据”对立。DOP 对象下挂着多个子数据（Geometry、Position、Physical、Solver 参数、Impacts……），每个子数据内部的值以表格存放：一张表 = 一种 record type，一行 = 一条 record，一列 = 一个 field。Geometry Spreadsheet 的 DOP 视图（Details View）看到的就是这些表。例：求解器节点参数存在其 Options data 的 Basic record 里；老式 RBD 对象的位置/朝向/速度存在 Position data 的 record 里。

Notion AI 说 record 是“事件记录、区别于状态数据”——错在把 Impacts 这个特例当成了定义。Impacts 只是恰好像事件日志：每次碰撞多一行，字段有位置、法线、冲量、对方 objid / primnum 等。

Impacts 不是属性，是 data，和 Geometry 平级挂在对象下，不在 Geometry 里面。DOP Import 或直接取几何体只读 Geometry 子数据，所以看不到 Impacts，需要 DOP Import Records 把那张表按行转成点。Bullet 要先开 Add Impact Data，否则表是空的。

位置字段名待核对：笔记里写的 impactpos，印象中实际叫 position，以 Details View 里 Impacts 的列名为准。

Impacts 每个时间步重新生成，DOP Import Records 在第 N 帧只拿到当帧（当步）的碰撞。要整段模拟的全部碰撞点：逐帧导出后缓存再合并，或在 SOP 里用 Solver SOP 逐帧累加。也可以在 VEX 里用 dopnumrecords / dopfield 按对象、data 名、record 类型、字段直接读，但一般导成点后接 wrangle 最直接。

DOP Import Records 本身是通用节点，任何以 record 存储的 DOP 数据都能导（老式 RBD 的 Position、Wire / 老 RBD / 布料等求解器的 Impacts 或 Feedback，甚至 Options）。现在 FLIP、Pyro、POP、Vellum 以及 Bullet packed 的状态和碰撞信息都直接是几何属性，所以实际工作流里它的主要用途缩小到读 Bullet 的 Impacts。笔记里写“主要用于读 Bullet 的 Impacts”，不要写成“只用于 Bullet”。

你在 dopfield 里写的那串路径，比如 Forces/Gravity 这种一层层往下的写法，是在 DOP 数据树里定位：从 object 出发，找到下面的某个子数据，再往下找它的子子数据。路径走到的那个 data 节点，就是拥有那张 record 表的那个 data。

路径只负责找到这个节点，后面还要给 record type 来选表，给 record 编号来选行，给 field 名来选列，这样才定位到一个具体的值。dopfield 读的是一个格子，DOP Import Records 读的是整张表、每一行变成一个点，两者寻址的方式完全一样。
</content>
</page>
