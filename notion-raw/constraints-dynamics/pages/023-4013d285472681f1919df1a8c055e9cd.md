<!-- notion-backup | exported 2026-12-22T21:51:00Z | id 4013d285472681f1919df1a8c055e9cd -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681f1919df1a8c055e9cd as of 2026-11-10T04:21:22.822Z:
<page url="https://app.notion.com/p/4013d285472681f1919df1a8c055e9cd">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681f1919df1a8c055e9cd","主题分组":"Bullet约束","分类":"约束","名称":"CFM 与 ERP","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
从纯数值线性代数的角度来看，CFM 与 ERP就是两个系数矩阵。

将它们理解为嵌入在刚体动力学求解矩阵中的<b>松弛系数</b>是最准确的，它们专门用于调控基础物理方程的刚性与数值稳定性。

在 Bullet 的线性互补问题（LCP）构建阶段，CFM 和 ERP 的本质是修改基础方程组，从而将严格的硬约束转化为弹簧阻尼物理模型。

### CFM（约束力混合参数）

- <b>数学形态</b>：CFM 通常作为一个标量矩阵（即常数乘以单位阵 $I$），被直接加到有效质量矩阵 $J M^{-1} J^T$ 的主对角线上。
- <b>物理意义</b>：它允许系统在受到冲量时产生一定程度的约束违反（Constraint Violation）。
- <b>数值作用</b>：通过在主对角线上增加正值，它等效于吉洪诺夫正则化（Tikhonov Regularization），强制降低了矩阵的条件数，使矩阵严格正定，从而保证求解器迭代的收敛性。

### ERP（误差减缓参数）

- <b>数学形态</b>：ERP 在方程中表现为一个缩放系数，直接乘在位置层的约束误差项 $\frac{C(\vec{x})}{\Delta t}$ 上。
- <b>物理意义</b>：它决定了在单个模拟时间步长内，系统应该纠正多少位置误差。
- <b>数值作用</b>：配合 CFM，ERP 共同定义了方程松弛后的弹簧-阻尼振子行为。

### 综合矩阵方程表示

将这两个系数代入到软化后的 LCP 方程中，其完整的矩阵组合形态如下：

$$
(J M^{-1} J^T + \text{CFM} \cdot I) \lambda = - \text{ERP} \cdot \frac{C(\vec{x})}{\Delta t} - J \vec{v}
$$
</content>
</page>
