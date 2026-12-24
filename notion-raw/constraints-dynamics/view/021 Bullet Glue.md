<!-- notion-backup | exported 2026-12-22T21:49:00Z | id 4013d285472681e9acceefde8742bdd8 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681e9acceefde8742bdd8 as of 2026-11-10T05:56:51.382Z:
<page url="https://app.notion.com/p/4013d285472681e9acceefde8742bdd8">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681e9acceefde8742bdd8","主题分组":"Bullet约束","分类":"约束","名称":"Bullet Glue","求解器":"Bullet","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<mention url="https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33">Threshold</mention> 判定逻辑与 Bullet 物理引擎中 Glue（胶合）约束的核心运算机制一致：测量冲量，超过阈值就断开。

## 整体运动

被 glue 粘住的碎块作为一个整体运动（相当于一个用复合碰撞形状表示的刚体），而不是每步在速度层逐对求解约束。因此 glue 的关键不在速度层求解，而在冲量判据。

## 断裂

- Glue 只能被碰撞产生的冲击打断，重力或拉扯不会让它断。
- 累积：粘住的物体每被击中一次就累积冲量，写到约束图元的 impact 上。
- 传播：撞击先记在物体（约束网络的点）上，再按 Propagation Rate 加权平均分给相邻物体，最后转到约束的 impact 上。
  - Propagation Rate 取值 0–1，物体对自身权重固定为 1。
  - Propagation Iterations 是传播轮数，每个解算步冲量最多传这么多条键；设为负值时用全局的 propagate\_iteration。
  - 效果：远处较弱的键可能比近处较强的键先断。
- 断开：累积冲量超过约束图元上的 strength 就断开，约束进入 broken 组；strength = −1 表示永不断。
- 衰减：half-life 是累积冲量衰减一半所需的秒数。衰减的是累积冲量，不是 strength 本身。
- 目前 Bullet 在解算步内只会打断 glue 约束。

相关：<mention url="https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33">Threshold</mention>、<mention url="https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70">Vellum 约束断裂</mention>
</content>
</page>
