<!-- notion-backup | exported 2026-12-23T11:40:53Z | id 1e03d2854726806896ccf261d0f80add -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e03d2854726806896ccf261d0f80add as of 2026-11-04T04:17:58.542Z:
<page url="https://app.notion.com/p/1e03d2854726806896ccf261d0f80add" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e03d2854726806896ccf261d0f80add","分类":"场运算与滤波","名称":"Gas Linear Combination & Gas Calculate & Volume Mix","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
### Gas Calculate

- <b>二元算子</b>：对Dest Field <code>A</code> 和Source Field <code>B</code> 执行 <code>Copy、Add、Subtract、Multiply、Divide、Maximum、Minimum、Average</code> 等运算。
- <b>混合方式</b>：提供多种"Blend Method"（No Blending、Weighted Average、Weighted Sum、Net New Source、Net New Volume）用于原始值和计算结果的加权混合。
- <b>预／后处理</b>：支持对 <code>A</code> 和 <code>B</code> 进行 Pre-Mul/Pre-Add，对结果 <code>D</code> 进行 Post-Mul/Post-Add；可将 SDF 转换为 Fog、Surface 等形式，并支持按长度/面积/体积进行尺度缩放。
- <b>索引取值</b>：通过 Index Field + Source Property 从其他对象数据中检索运算值。
- <b>时间控制</b>：通过"Use Timestep"和"Time Scale"设置，实现独立于主仿真的时间步长控制。
- <b>适用场景</b>：适用于非线性运算（如 SDF 求交并）、复杂混合（密度融合）、物体属性查找，以及需要精细控制预/后处理和时间尺度的场景。

### Gas Linear Combination

- <b>定位</b>：一个专门用于"快速线性组合"多个场或点属性的微求解器。
- <b>主要功能</b>：可同时接收最多 <b>3 个源</b>（Source 1/2/3）和一个常量，按用户指定的"Combine Operation"（Add、Subtract、Multiply、Divide等）依次进行运算
- <b>界面简洁</b>：只需设置目标场（Destination）、组合源及其对应系数，还可选用"Stencil Field"进行MASK。系数支持按时间步或体素尺寸动态缩放。
- <b>适用场景</b>：当需要对多个向量场进行加权求和、相减、相乘等简单线性组合时，此工具最为直观高效。

<p />

### Volume Mix 与 VDB Combine（SOP 端）

SOP 端的线性组合是 Volume Mix 和 VDB Combine，Gas 端是 <code>GAS_LinearCombination</code>。两边数值上是同一类运算，共用数据容器，内核各写各的：<code>GAS_LinearCombination</code> 用自己的 <code>THREADED_METHOD9</code> 定义 <code>linearCombinePartial</code>，操作对象是 <code>SIM_RawField</code>。依据见 <mention url="https://app.notion.com/p/40d3d28547268188826ff1e3d6e0e0e0">数据栈：模拟状态 → 字节</mention> 第 10 节。

VDB Combine 的线性运算：

- <b>加法/减法</b>
- <b>数乘 (Scalar Multiplication)</b>
- <b>线性组合 (Linear Combination)</b>

SDF 布尔属于非线性运算，留在 <mention url="https://app.notion.com/p/2553d2854726803887fbf1e5b55657ed">vdb combine （SDF boolean）</mention>。

### 和矩阵笔记的关联

<b>线性与否只看值，不看几何结构。</b>

把一个 volume 的 N 个体素摊平，它就是一个 N 维向量。mesh 上的一个点属性也是 N 维向量。Volume Mix 是逐体素运算，每个体素只和对面同位置的体素算，所以它的"矩阵"只有对角线上有数。比如：

- Add：<code>result = [I  I] · [A; B]</code>
- Blend：<code>[(1-t)I  tI]</code>
- Invert：<code>[-I  0]</code>

这种对角矩阵从来不需要存下来，wrangle 逐元素算一遍就等于乘了这个矩阵。所以同一套 operator 搬到 mesh 的点属性上（Attribute Mix、wrangle）完全成立。

<b>数据结构开始起作用，是在运算需要用到邻居的时候。</b> 按这个标准可以分三层：

1. <b>逐点运算</b>：矩阵是对角的，和数据结构无关。Volume Mix 属于这一层。
2. <b>邻域运算</b>：blur、梯度、拉普拉斯也是线性的，但矩阵在对角线旁边多了几条带，带的位置就是"邻居是谁"。volume 的邻居是固定的 ±1 偏移，所以 stencil 处处一样；mesh 的邻居来自拓扑连接，每个点的权重都不同，比如 cotan 拉普拉斯。
3. <b>求逆</b>：压力投影就是解 <code>Lp = b</code>，L 是第 2 层的那个稀疏矩阵，用 CG 之类的迭代法求解。

Volume Mix 自己其实也藏着一个第 2 层的矩阵。<b>B 会按 A 的分辨率和朝向重新采样</b>。三线性插值就是一个稀疏矩阵 R，每行 8 个权重，所以 Copy 实际上是 <code>result = R·B</code>，而不是简单的 <code>B</code>。这正好对应矩阵笔记里"查找表 + 插值"那一节。

### Volume Mix 各模式是否线性

| 模式 | 公式 | 线性？ | 矩阵形式 |
| --- | --- | --- | --- |
| Copy | B | ✅ | <code>[0 R]</code>（R = 重采样插值矩阵） |
| Add / Subtract | A ± B | ✅ | <code>[I ±R]</code> |
| Invert | −A | ✅ | <code>[−I 0]</code> |
| Blend | (1−t)A + tB | ✅ | <code>[(1−t)I tR]</code> |
| Multiply | A·B | 对 A 线性，整体双线性 | B 固定时为 <code>diag(B)</code> |
| Divide | A / B | 对 A 线性，对 B 非线性 | B 固定时为 <code>diag(1/B)</code> |
| Diff / Max / Min / Clamp | — | ❌ 分段线性 | — |
| User | 表达式 | 看表达式 | — |

- Multiply：B 固定时，它对 A 是线性的，相当于乘以一个以 B 为对角的矩阵，用 mask 做遮罩就是这种情况；把 A 和 B 一起看，它是双线性的，整体不线性。Divide 也一样：对 A 线性，对 B 非线性。
- Pre-Mul 和 Post-Mul 仍然是线性的。<b>Pre-Add 和 Post-Add 会把结果变成仿射</b>，不再是线性。加上常数以后原点就不再映射到原点，和矩阵笔记里"平移不是线性"是同一件事。

相关：<mention url="https://app.notion.com/p/4063d28547268119bf60cc8ed65ade6e">矩阵：由线性映射规则推出的结构与变换编码</mention>
</content>
</page>
