# OpenUSD 场景图：数据层、合成运算、语义层
<!-- refs: 4 -->

USD 其实就是从左到右三步：左边是 Layer，纯纯的数据；中间是合成运算，把不同的 Layer 组合起来，是针对 Layer 数据的运算；右边是合成出来的 Stage，给里面的东西贴上标签，这是 car、那是 body，它就有了语义。kind 是用来遍历 Stage 的，遍历搜索时搜到哪一级就停在哪一级。

原笔记里那条式子说的就是左边加中间等于右边：“Scene Graph Layers（磁盘文件堆叠） ＋ Prim 与 Layer 合成运算 ＝ Scene Graph Tree”。这棵 Scene Graph Tree 就是 Stage，在 Solaris 的场景图面板里看到的就是它。

## 左边：Layer，纯数据

一个 Layer 就是磁盘上的一个 .usd / .usda 文件，里面只记“哪个路径上的哪个属性写了什么值”，比如 /World/Street/Car/Body/Shell 的 displayColor 写成红色。一个 Layer 不管别的 Layer 写了什么，也不管这个值最后用不用得上，它只是存着。一个镜头的场景通常是好几层摞在一起：镜头一层、布景一层、资产本身一层、重几何又单独一层，这就是“磁盘文件堆叠”。

## 中间：合成运算（LIVRPS）

合成运算拿这摞 Layer 当输入，对每个 prim 的每个属性算出一个最终值。Layer 之间怎么接起来有六种方式，叫合成弧（Composition Arcs）。

OpenUSD 中六种合成规则，其排列顺序同时代表了属性覆盖的优先级顺序：在 OpenUSD 的合成引擎计算某个属性的最终值时，会按照 L ➔ I ➔ V ➔ R ➔ P ➔ S 的顺序向下查找，排在前面的规则编写的数值会覆盖排在后面的规则。

- Local & Sublayers：优先级最高。包含当前激活层 `Root Layer` 中直接编写的属性数值，以及通过 Sublayers 引入的同一个 Layer Stack 中的所有层。
- Inherits：次高优先级。使当前 Prim 继承指定 Class Prim 的属性或结构，常用于对场景中所有同类对象进行全局批量修改。
- Variant Sets：挂载在 Prim 上的多分支选择开关（如切换不同的模型细节、材质方案或损坏状态）。
- References：将外部 `.usd` 文件中的 Prim 挂载到目标 Prim 上，本身不包含被引用对象的数据，只存引用路径。
- Payload：可以看作一种特殊的 References，作用机制与 References 相同，但允许延迟加载数据，避免一次性加载高面数几何体等重资产。
- Specializes：优先级最低，机制类似 Inherits。但由于处于合成顺序的末端，基础 Prim 的修改只会在下游没有任何其他覆盖（Local、Inherits、Variants、References 等）的情况下生效，常用于定义基础材质模板与派生材质的关系。

所以在根层里改一个颜色能盖掉 reference 进来的资产颜色，而 Specializes 模板里的颜色只是兜底值，下游任何一层写了它，它就不起作用。Payload 不加载时，它带来的重几何干脆不进运算，场景照样能打开，只是那部分没有（补写）。

原来写在 OpenPBR 页的一段也放在这里：从 OpenUSD 的代码来看，它是一种纯粹的声明式语言，同时包含面向对象语言的全部操作：schema 就是一个类，variant 就是变体，并具备封装、继承和多态等特性（原文写作 scheme，这里改正）。对到六条规则上，Inherits 和 Specializes 是继承，Variant Sets 是同一个 prim 的几种变体，References 和 Payload 把别处定义好的东西封装成一条引用路径（补写）。

Flatten 也是这一步里的运算，作用对象是 Layer：

```txt
Layer 1   Layer 2   Layer 3
   ↘      ↓      ↙
       Flatten
          ↓
  Layer (Flattened)
          ↓
     Integrated
```

“flatten 的作用单位是 layer”。它把合成运算的结果直接写进一个新 Layer，每个属性只剩最终值，原来的合成弧都解掉了；压平以后再去开关原来某一层就没有意义了，结果已经写死在那一层里。也可以只压一个 layer stack（根层加它的 sublayers），references、variants 这些合成弧原样留着（补写）。

## 右边：Stage，贴了标签的场景树

合成算完得到 Stage，也就是那棵场景树。到这一步，树上的东西才“是什么”：这是 car、那是 body、那是一块 mesh。标签有两种，管的事不同。

一种是 Schema，管“它是什么东西”。Schema 决定了某种类型的 Prim 拥有哪些默认字段（Property），这些字段包括 Attribute 和 Relationship。Schema 将数据层赋予了语义。同一堆属性，标成 Mesh 就是几何，标成 Camera 就是相机，渲染器按 Schema 规定的名字去读。例如 UsdGeomCamera 规定相机 prim 有 focalLength、horizontalAperture、focusDistance、fStop、clippingRange 这些 attribute，见 [USD 相机与 Lens Model](camera.md)；UsdRenderSettings 规定 /Render 下的设置 prim 有 resolution 这样的 attribute，以及 camera、products 这样的 relationship（它们不存值，只存指向另一个 prim 的路径），见 [渲染设置](render-settings.md)（补写）。

另一种是 kind，管“它在资产层级里是哪一级”：assembly（整个场景或一大片布景）→ group（一组东西，如一条街）→ component（一个完整资产，如一辆车）→ subcomponent（资产里的部件，如车身）；再往下的 mesh 不标 kind。kind 的用处就是遍历：从根往下搜，搜到要的那一级就停，不再钻进它下面成百上千个 mesh，比如只想列出场景里有哪些资产，就搜到 component 停（补写）。

Stage 和单纯一棵树的区别只有一点：它还记着每个值是从哪个 Layer 合出来的。所以在 Stage 上改一个值，改动其实写回某一个 Layer（当前的编辑目标层，默认是根层），然后整棵树重新合成一遍。树是结果，Layer 才是真正存东西的地方（补写）。渲染设置、相机、材质参数也都只是往 Stage 上写带标签的 prim 和属性，合成规则对它们一视同仁。

> 原笔记：Scene Graph Tree、Composition Arcs、Flatten、Schema
