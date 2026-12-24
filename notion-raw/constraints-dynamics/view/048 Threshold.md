<!-- notion-backup | exported 2026-12-22T21:55:00Z | id 1fd3d285472680c7ad8feeb4f3d73d33 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33 as of 2026-11-10T05:56:51.328Z:
<page url="https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1fd3d285472680c7ad8feeb4f3d73d33","主题分组":"约束生成与编辑","分类":"约束","名称":"Threshold","求解器":"通用"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Threshold 即设定一个临界值，当某参数超过或低于它时触发特定行为，用于控制约束的激活或失效。

## 测什么量

- 距离（断裂触发）：若两点距离 $\ell$ 超过阈值 $\tau_\ell$，自动断开约束，模拟断裂。
- 伸长率（比例触发）：以伸长率 $r = \tfrac{\ell-\ell_0}{\ell_0}$ 与阈值 $\tau_r$ 比较决定状态。
- 应力或等效力（应力触发）：若应力 $\sigma$ 超过阈值 $\tau_\sigma$，降低刚度或断裂。
- 冲量：碰撞或约束冲量超过阈值。

前三种是位置层的形变量，冲量是速度层的量；测哪一层取决于约束本身写在哪一层。

## 越界后做什么

- 断开：移除约束，模拟断裂。
- 软化：降低刚度或提高阻尼比，可按阈值分段进行，而不是直接断裂。
- 塑性：把静止长度 $\ell_0$ 更新为当前形态，物体保留新形状。
- 切换状态：激活/休眠约束，或把它切换为另一种约束类型。

## 何时、怎么判

- 判定时机：解算前，或每轮迭代 / 每个子步后。越细响应越及时，开销越大。
- 瞬时值还是累积值：只看当前一步的量，还是把历史叠加。
- 有没有衰减：累积值可随时间衰减（如半衰期），避免很久以前的小冲击一直叠加。
- 有没有传播：一处受到的量是否沿约束网络分给邻居。

## 使用它的笔记

- <mention url="https://app.notion.com/p/4013d285472681e9acceefde8742bdd8">Bullet Glue</mention>：冲量、累积、衰减、传播
- <mention url="https://app.notion.com/p/74dc8e05e09c4ca9826f0c506f8d8c70">Vellum 约束断裂</mention>：形变或应力、瞬时值
- （待补：塑性等）
</content>
</page>
