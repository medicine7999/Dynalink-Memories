<!-- notion-backup | exported 2026-12-22T21:50:58Z | id 4103d2854726804eaf85e28b2a034d88 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4103d2854726804eaf85e28b2a034d88 as of 2026-11-07T18:16:51.883Z:
<page url="https://app.notion.com/p/4103d2854726804eaf85e28b2a034d88">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenUSD","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4103d2854726804eaf85e28b2a034d88","名称":"Composition Arcs","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
OpenUSD中六种合成规则，其排列顺序同时代表了属性覆盖的<b>优先级顺序</b>：

在OpenUSD 的合成引擎计算某个属性的最终值时，会按照 L ➔ I ➔ V ➔ R ➔ P ➔ S 的顺序向下查找，排在前面的规则编写的数值会覆盖排在后面的规则。

- Local & Sublayers： 优先级最高。包含当前激活层<code>Root Layer</code>中直接编写的属性数值，以及通过 Sublayers 引入的同一个 Layer Stack中的所有层。
- Inherits： 次高优先级。使当前 Prim 继承指定 Class Prim 的属性或结构，常用于对场景中所有同类对象进行全局批量修改。
- Variant Sets： 挂载在 Prim 上的多分支选择开关（如切换不同的模型细节、材质方案或损坏状态）。
- References： 将外部 <code>.usd</code> 文件中的 Prim 挂载到目标 Prim 上，本身不包含被引用对象的数据，只存引用路径。
- Payload： 可以看作一种特殊的 References ，作用机制与 References 相同，但允许延迟加载数据，避免一次性加载高面数几何体等重资产。
- Specializes： 优先级最低，机制类似 Inherits。但由于处于合成顺序的末端，基础 Prim 的修改只会在下游没有任何其他覆盖（Local、Inherits、Variants、References 等）的情况下生效，常用于定义基础材质模板与派生材质的关系。

<p />
</content>
</page>
