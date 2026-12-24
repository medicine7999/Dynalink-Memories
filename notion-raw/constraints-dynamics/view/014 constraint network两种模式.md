<!-- notion-backup | exported 2026-12-22T21:53:10Z | id 4013d2854726812fa2dcf648f13fc7f3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726812fa2dcf648f13fc7f3 as of 2026-11-10T04:21:23.060Z:
<page url="https://app.notion.com/p/4013d2854726812fa2dcf648f13fc7f3">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d2854726812fa2dcf648f13fc7f3","主题分组":"约束网络与DOP","分类":"技巧","名称":"constraint network两种模式","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<p>
是把约束建立成独立的关系连接，还是直接把约束数据打包塞进对象名为 <code>ConstraintGeometry</code> 
</p>

<image source="../assets/4013d2854726812fa2dcf648f13fc7f3/fd0b487b-7e25-4436-ae36-473236de7c2f.png" />

这个 Switch 会根据Constraint Network 节点上的参数设置，来决定使用哪一种内部机制来构建约束。

以下是左右分支以及 <code>Geometry</code> 与 <code>ConstraintGeometry</code> 的详细区别：

### 左侧基于关系（Relationship）

- <b>流程</b>：输入 2 -> <code>SOP Geometry</code> (<code>geometry</code>) -> <code>Constraint Network Relationship</code> (<code>relationship</code>) -> Switch 左侧。
- 将输入的约束线段（SOP 几何体）读取到 DOP 中，然后通过 <code>relationship</code> 节点，在 DOP 层面创建明确的\*\*“关系实体（Relationship Entities）。约束在这个模式下是作为独立的实体存在于动力学世界中的，连接着不同的模拟对象。

### 右侧基于附加数据（Data）

- <b>流程</b>：输入 2 -> <code>SOP Geometry</code> (<code>constraint_geo</code>) -> <code>Modify Data</code> (<code>set_parms</code>) -> Switch 右侧。
- 这是目前处理 RBD 打包碎片（Packed Primitives）约束时主流高效的方式。它不创建独立的关系实体，而是<b>将输入的约束几何体（那些线段和点属性）直接作为一种“数据包”，挂载（Attach）到当前正在模拟的对象的数据树上</b>。约束数据依附于解算对象本身，计算效率通常更高，非常适合海量碎片的刚体解算。

---

### <code>Geometry</code> 和 <code>ConstraintGeometry</code> 的根本区别

这两者在 DOP 面板里被称为 <b>Data Name（数据名称）</b>。在 Houdini 的 DOP 数据树（Data Tree）中，不同的名称代表了解算器去哪里寻找特定类型的信息。

- <b><code>Geometry</code></b><b> (通常用于左侧)</b>：
  <p>
  这通常用来存放物体实际的三维形态。在左侧分支的语境下，它将约束的线段直接当作一种名为 <code>Geometry</code> 的普通几何数据读取进来，然后交给下方的 <code>relationship</code> 节点去解析成关系。
  </p>
- <b><code>ConstraintGeometry</code></b><b> (用于右侧)</b>：
  <p>
  这是一个对于 Bullet 解算器等具有特殊意义的<b>保留数据名称（Reserved Data Name）</b>。当你把数据命名为 <code>ConstraintGeometry</code> 并附加到对象上时，Bullet 解算器在每一帧都会自动去对象的底层寻找这个名字的数据夹。一旦找到，解算器就会提取里面的多边形线、<code>name</code>（如 glue, soft）、<code>stiffness</code> 等属性，将其转换为物理引擎底层的弹簧或刚性连接。
  </p>
</content>
</page>
