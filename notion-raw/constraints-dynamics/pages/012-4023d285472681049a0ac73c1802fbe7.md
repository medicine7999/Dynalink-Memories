<!-- notion-backup | exported 2026-12-22T21:52:40Z | id 4023d285472681049a0ac73c1802fbe7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4023d285472681049a0ac73c1802fbe7 as of 2026-11-10T04:21:21.605Z:
<page url="https://app.notion.com/p/4023d285472681049a0ac73c1802fbe7">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4023d285472681049a0ac73c1802fbe7","主题分组":"基础原理","分类":"约束","名称":"位置约束与速度约束 Vellum 与 Bullet ","求解器":"通用"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
两个求解器都是“约束图 + 迭代求解”，区别在于约束写在哪一层。

|  | Vellum（XPBD） | Bullet（Sequential Impulse） |
| --- | --- | --- |
| 对象 | 粒子（点），只有位置 | 刚体，有位置 + 旋转（质量、惯性张量） |
| 约束写在哪一层 | <b>位置</b>：把预测位置投影回满足约束的地方 | <b>速度</b>：用冲量把相对速度修正到满足约束 |
| 速度怎么来 | 副产品：$v = (x_{new} - x_{old}) / \Delta t$ | 直接求解的量，位置再由速度积分 |
| 漂移怎么补 | 本来就是位置约束，没有漂移问题 | 只约束速度会让位置慢慢漂（关节拉开、穿插），用 ERP 把位置误差折算回速度，CFM 让约束变软 |
| 软硬怎么调 | compliance（stiffness 的倒数），与子步、迭代次数解耦 | CFM / ERP，Soft Constraint 的 stiffness / damping ratio |
| 并行方式 | 图着色：同色约束不共享点 | Islands（岛之间并行）或 Graph Coloring（岛内部着色） |
| 断裂 | 超过阈值删约束（@breakthreshold） | Glue 超过 strength 进 broken 组 |

### 共同骨架

- 约束图：谁和谁连（Vellum 的约束图元、Bullet 的 constraint network）。
- 迭代求解：都是 Gauss-Seidel 类，迭代次数越多越硬。
- 碰撞拆成检测（broad/narrow phase）加响应：Vellum 响应是位置投影，Bullet 是接触冲量。
- 都跑在 DOP 框架里。

### POP 在哪里

POP 大部分是无约束的 ODE 积分（力、阻尼、引导），只有碰撞响应（Collision Behavior、Sticking）是在速度上做修正。

### 怎么用这个库

- 「求解器」：Vellum / Bullet / POP / 通用（如 Threshold）。
- 「约束层级」：位置 / 速度 / 无约束。只给讨论约束或力本身的页面标了，工程技巧页留空。
</content>
</page>
