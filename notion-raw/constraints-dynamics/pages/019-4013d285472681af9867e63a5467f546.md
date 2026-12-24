<!-- notion-backup | exported 2026-12-23T01:36:11Z | id 4013d285472681af9867e63a5467f546 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681af9867e63a5467f546 as of 2026-11-10T04:21:21.671Z:
<page url="https://app.notion.com/p/4013d285472681af9867e63a5467f546">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681af9867e63a5467f546","主题分组":"基础原理","分类":"约束","名称":"Degrees of Freedom","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在物理引擎（如 Bullet Physics）中，\*\*6自由度（6 DoF，6 Degrees of Freedom）<b>指的是一个刚体在三维空间中完全不受限制时，所拥有的</b>6个独立运动维度。

### 1. 位移自由度（Linear DoF / Position）

允许刚体沿三维坐标轴进行前后、左右、上下的直线移动：

- <b>X 轴位移</b>（Translation along X）：通常对应左右移动。
- <b>Y 轴位移</b>（Translation along Y）：通常对应上下移动。
- <b>Z 轴位移</b>（Translation along Z）：通常对应前后移动。

### 2. 旋转自由度（Angular DoF / Rotation）

允许刚体绕三维坐标轴进行转动（通常用欧拉角或四元数描述）：

- <b>绕 X 轴旋转</b>（Rotation around X）：俯仰角（Pitch）。
- <b>绕 Y 轴旋转</b>（Rotation around Y）：偏航角（Yaw）。
- <b>绕 Z 轴旋转</b>（Rotation around Z）：翻滚角（Roll）。

### 3. 草稿中的 "DoF Constraint Type" 是什么？

你圈起来的 <b>"DoF Constraint Type"（自由度约束类型）</b>，在 Bullet 中通常对应 <code>btGeneric6DofConstraint</code> 或 <code>btGeneric6DofSpringConstraint</code>。

物理引擎通过<b>配置这6个维度上的限制</b>，来模拟现实世界中各种复杂的机械结构。对每一个 DoF，你都可以设置以下三种状态：

- <b>完全锁定（Locked）</b>：该维度的运动范围被设为 0。例如，锁定了全部 3 个位移 DoF，物体就无法移动，只能原地旋转。
- <b>完全自由（Free）</b>：该维度没有任何限制，刚体可以无限移动或旋转。
- <b>区间限制（Limited）</b>：该维度可以在指定的最小值和最大值之间运动（<code>lowerLimit</code> 到 <code>upperLimit</code>）。

#### 常见约束的本质：

通过组合这6个 DoF 的锁定与自由状态，可以演化出几乎所有常规的关节（Constraint）：

| <b>关节类型 (Constraint Type)</b> | <b>位移 DoF 状态 (Linear)</b> | <b>旋转 DoF 状态 (Angular)</b> | <b>物理表现举例</b> |
| --- | --- | --- | --- |
| <b>点对点关节 (Point2Point / Ball Joint)</b> | 全部锁定 (0 DoF 自由) | 全部自由 (3 DoF 自由) | 人的肩关节、玩偶的眼珠 |
| <b>铰链关节 (Hinge / Revolve Joint)</b> | 全部锁定 (0 DoF 自由) | 锁定两个，留一个自由 (1 DoF 自由) | 开关的门扇、车轮轴 |
| <b>滑块关节 (Slider Joint)</b> | 留一个轴自由，其余锁定 (1 DoF 自由) | 全部锁定 (0 DoF 自由) | 针筒活塞、抽屉开合 |
| <b>固定关节 (Fixed Joint)</b> | 全部锁定 (0 DoF 自由) | 全部锁定 (0 DoF 自由) | 焊接在一起的两个物体 |

利用通用 6 DoF 约束，可以通过代码动态控制每一个轴向的线速度、角速度、弹簧阻尼（Spring）以及马达驱动（Motor），是物理仿真中极其灵活的通用底层工具。
</content>
</page>
