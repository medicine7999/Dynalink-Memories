<!-- notion-backup | exported 2026-12-23T06:40:31Z | id 4013d2854726819fa9e7f65b57f62e71 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726819fa9e7f65b57f62e71 as of 2026-11-03T11:40:04.026Z:
<page url="https://app.notion.com/p/4013d2854726819fa9e7f65b57f62e71">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726819fa9e7f65b57f62e71","分类":"燃烧与发射源","名称":"flame作为火焰也作为发射源","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
燃料受热分解，释放出可燃气体。真正燃烧的是这些气体，而不是固体木头本身。

燃料 + 反应区 + 发光碳烟合并成一个 flame 场。

混合燃烧所需的时间: 燃料气体必须和周围卷进来的氧气混合才能燃烧，反应发生在一层很薄的反应面上。火焰有多高，主要取决于燃料要多久才能和足够的氧气混合完，这一点用 Houdini 里 flame 的 lifespan 来近似。

放热，气体膨胀：燃烧放出的热让气体温度升到一千多度，密度大幅下降、体积膨胀，于是往上升。这正对应 Houdini 里的 divergence 和浮力。gas burn的expansion参数和temperature

碳烟：黄橙色的光主要来自燃烧中生成的微小碳烟颗粒被加热后发出的热辐射，接近黑体辐射。蓝色部分则是化学反应本身发的光（化学发光），比如蜡烛火焰底部。对应原本就输入的density场，在LOP内作为VDF发生散射，制造不透明的感觉。

没烧完的碳烟：碳烟颗粒如果在火焰里被氧化，就消失了；如果还没烧完就离开了高温区、温度降下来，就会从火焰顶端逸出变成黑烟。燃烧产生的二氧化碳和水蒸气其实是看不见的。对应gasburn输出的那部分density场。

同一种碳烟颗粒在火里发光、冷却后变成吸光的黑烟。Houdini 把发光（flame、temperature）和吸光（density）拆成两个场，是为了控制和渲染的简化，所以火焰边缘要有一些 density 并被火光照亮，火和烟的交界才自然。

## 为什么有了 flame 还要 density

- 寿命不同：flame 是反应物剩余寿命，由 Flame Lifespan 控制，离开燃烧区很快耗尽；density 是烟和碳黑，被速度场带着上升扩散，火灭后还存在很久
- 渲染分工不同：flame 配合温度驱动自发光；density 驱动吸收和散射，烟挡火光、被火从下方照亮、边缘暗色碳黑轮廓都靠它
- 解算上：Reference Fields 设为 density 时，稀疏活跃区域集中在有碳黑的地方，所以要设 Clamp Below，否则低密度残留撑大活跃区域；只有 flame 没有初始 density 时，要确认参考场包含 flame
- 驱动上升的主要是 temperature，不是 flame 或 density
- density 不是必须：燃气灶、酒精火、无烟篝火这类可以只用 flame 和 temperature

## flame 生成烟：Gas Burn

Sparse Pyro 的 Flames 页签内部就是 Gas Burn（hython 在 H22.0.368 核对：Pyro Solver (Sparse) 里的 gasburn1 挂在 FLAMES 开关下，属于 Sourcing 合并）。反应物在不同寿命阶段输出烟（写 density）、温度、膨胀（写 divergence），按 flame range 加 ramp 分配：温度放在寿命前段，烟放在后段，就自然形成下面是火、上面冒烟。默认值：衰减模式 Lifespan；Smoke 的 Operation 默认 Maximum，另一个是 Add；温度的 Operation 默认 Pull，另一个是 Add。细节见 <mention url="https://app.notion.com/p/2923d285472680ca8920dad8b1466e01">Gas Burn</mention>。

燃料越"脏"、供氧越不足，碳烟越多：燃气灶几乎不冒烟，汽油火、橡胶、塑料冒浓黑烟。这时 Gas Burn 的烟输出要调多。

## 不经过火焰的烟

真实燃烧的烟有两类来源。第一类就是上面没烧完的碳烟，跟着火焰寿命走，从火焰尖端和外缘冒出，偏黑。第二类和火焰位置、寿命没有直接关系，用独立的 density 源来做：

- 热解：木头、塑料受热分解，放出焦油类气溶胶，白色或灰色；火焰还没蔓延到的区域先冒烟就是这个
- 阴燃：炭火、烟头、闷烧的木头，没有明火但烟量可以很大
- 水蒸气：湿木头、灭火时的白烟
- 扬起的灰烬和灰尘，火灭后物体继续冒的余烟

## 用法

- 普通火焰：只输入 flame 和 temperature，打开烟输出并放在寿命后段，火不会被烟挡住
- 需要独立控制的烟：额外输入 density 源，一般比火焰源稍大、稍往上偏，或在火焰外缘发射；密度从低起步。两种方式可以同时用
- 黑烟、白烟可以用额外的场标记来源，在 shader 里分开着色
</content>
</page>
