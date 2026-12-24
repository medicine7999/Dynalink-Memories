<!-- notion-backup | exported 2026-12-22T21:56:00Z | id 1fc3d285472680989b33ec268d50b40d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fc3d285472680989b33ec268d50b40d as of 2026-11-10T04:21:22.912Z:
<page url="https://app.notion.com/p/1fc3d285472680989b33ec268d50b40d" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2843d285-4726-807e-ab4b-007a6247db47">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1fc3d285472680989b33ec268d50b40d","主题分组":"Vellum约束","分类":"约束","名称":"Vellum碰撞约束","求解器":"Vellum","约束层级":"位置"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2843d285-4726-807e-ab4b-007a6247db47","name":"vellumconstraints","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/a1cbd387-811d-4023-b7c8-e244c78ed50d/vellumconstraints.svg"}}</iconMetadata>
<content>
XPBD 通过将碰撞抽象为动态生成的约束函数，实现了碰撞响应与物理系统约束的统一数学框架。碰撞与物理约束共享同一求解流程，简化代码架构。

### XPBD 基础框架

XPBD 的核心思想是将物理系统的约束建模为能量最小化问题（拉格朗日力学视角），通过隐式积分与约束投影迭代求解。基本流程：

1. 预测位置：根据速度和外力预测下一时刻的位置。
2. 约束投影：迭代修正位置，使约束条件满足。
3. 更新速度：根据修正后的位置更新速度。

数学上，约束函数 \$ C(boldsymbol\{x\}) = 0 \$ 定义系统允许状态，通过拉格朗日乘子法求解约束力。

---

### 碰撞作为动态约束

在 XPBD 中，碰撞被视为一种非穿透约束，其数学形式与其他物理约束（如刚体连接、布料缝合）一致。

- 约束函数：对表面两点 \$ boldsymbol\{x\}\_1 \$ 与 \$ boldsymbol\{x\}\_2 \$，若发生穿透，定义

$$
C_{\text{collision}}(\boldsymbol{x}_1,\boldsymbol{x}_2)=(\boldsymbol{x}_1-\boldsymbol{x}_2)\cdot \boldsymbol{n}-d\ge 0,
$$

其中 \$ boldsymbol\{n\} \$ 为接触法向，\$ d \$ 为安全距离（常取 0）。

- 约束刚度：通过拉格朗日乘子 \$ lambda \$ 控制"软硬度"，等价于碰撞的弹性或阻尼特性。

---

### 碰撞约束的动态修正

XPBD 在约束投影阶段动态完成碰撞处理：

1. 碰撞检测：在预测位置后检测穿透。
2. 生成约束：对每对穿透点动态创建 \$ C\_\{text\{collision\}\} \$。
3. 统一求解：与其他物理约束一同迭代投影修正位置。

关键特性：

- 隐式接触处理：无需显式区分接触与碰撞，穿透由约束统一处理。
- 减少人工参数：约束刚度由材料与时间步推导，避免惩罚力中的"刚度-时间步耦合"。

---

### 数学等价性与投影更新

对任一约束 \$ C(boldsymbol\{x\}) \$，投影更新形式常写作

$$
\Delta \boldsymbol{x}=-\frac{\lambda}{w}\,\nabla C(\boldsymbol{x}),
$$

其中 \$ w \$ 为质量权重，\$ lambda \$ 为拉格朗日乘子。对碰撞约束，\$ Delta boldsymbol\{x\} \$ 直接沿法向把穿透点推离，逻辑与距离或弹簧约束一致。

---

### 优势与物理意义

1. 稳定性：隐式积分允许较大时间步下稳定仿真。
2. 统一性：碰撞与其他约束共享同一求解流程，代码更简洁。
3. 能量控制：通过乘子间接控制能量变化，避免惩罚力的能量爆炸。

物理直观：

碰撞响应在 XPBD 中等价于瞬时位置修正，其效果如同施加冲量使物体脱离穿透；该过程在数学上与"满足约束"等价，因此无需显式计算碰撞力。

---

### 实例：布料自碰撞

以布料自碰撞为例：

1. 检测顶点与三角面片穿透。
2. 对每个穿透点生成顶点-面片约束：

$$
C(\boldsymbol{x}_v,\boldsymbol{x}_t)=(\boldsymbol{x}_v-\boldsymbol{x}_t)\cdot \boldsymbol{n}\ge 0,
$$

其中 \$ boldsymbol\{x\}\_v \$ 为顶点位置，\$ boldsymbol\{x\}\_t \$ 为三角形面上最近点。

1. 在约束投影阶段，通过 3-5 次迭代同时满足缝合、弯曲与碰撞等约束。

- 约束投影的普适性：所有约束（含碰撞）均以位置修正实现。
- 隐式能量控制：乘子编码能量变化，避免显式冲量计算的数值不稳。

<p />
</content>
</page>
