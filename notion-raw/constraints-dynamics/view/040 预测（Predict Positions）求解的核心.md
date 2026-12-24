<!-- notion-backup | exported 2026-12-22T21:48:30Z | id 2123d285472680b1a83fc43be9b1fc6f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2123d285472680b1a83fc43be9b1fc6f as of 2026-11-10T04:21:22.850Z:
<page url="https://app.notion.com/p/2123d285472680b1a83fc43be9b1fc6f">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2123d285472680b1a83fc43be9b1fc6f","主题分组":"Vellum约束","分类":"原理","名称":"预测（Predict Positions）求解的核心","求解器":"Vellum","约束层级":"位置"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### Predict Positions（预测位置）核心步骤

旧位置：$f{x}^n$

旧速度：$f{v}^n$

预测位置：$f{x}^*$

时间步长：$Delta t$

预测：

$$
\mathbf{x}^* = \mathbf{x}^n + \Delta t\, \mathbf{v}^n.
$$

这是半显式欧拉的预测步骤，仅推进位置，不更新速度。

在 XPBD 完整流程中：

1. 用旧速度得到 $f{x}^*$
2. 对 $\mathbf{x}^*$ 进行多轮约束投影，得到 $f{x}_{text{new}}$
3. 速度更新将投影产生的"隐式冲量"累积到速度：

$$
\mathbf{v}_{\text{new}} = \frac{\mathbf{x}_{\text{new}}-\mathbf{x}_{\text{old}}}{\Delta t}.
$$

下一帧用 $\mathbf{v}_{\text{new}}$ 继续预测，更好反映受力与约束后的运动趋势。

<p />
</content>
</page>
