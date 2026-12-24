<!-- notion-backup | exported 2026-12-23T06:37:02Z | id 4013d2854726813a82cfc43574a95bbe -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe as of 2026-11-03T16:26:52.827Z:
<page url="https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe","分类":"Solver Pipeline（主流程）","名称":"Gas Particle to Field & Gas Field to Particle（P2G / G2P）","状态":"插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
<callout color="gray_bg">
<b>一句话</b>：粒子和网格之间搬数据的一对算子。P2G 是“撒出去”（scatter），G2P 是“收回来”（gather）。这两个节点的参数组合，正好能拼出 PIC / FLIP / APIC 三种方法。
</callout>

理论视角见 <mention url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">PIC / FLIP / APIC</mention>；这一页是它在节点上的落地。

---

# 1. 数学

### P2G：两种完全不同的撒法

<b>归一化平均</b>（默认，按粒子半径取邻域）：

$$
q_i = \frac{\sum_p w_{ip}\,q_p}{\sum_p w_{ip}}
$$

<b>累加</b>（Accumulated，只撒到最近的 8 个体素中心，权重是三线性帐篷函数）：

$$
q_i = \sum_p w_{ip}\,q_p \qquad \Big(\text{再除以 } \Delta V \text{ 就是密度}\Big)
$$

<b>为什么要两种</b>：物理量分两类。

|  | 强度量（速度、温度） | 广延量（质量、体积） |
| --- | --- | --- |
| 含义 | “这里的值是多少” | “这里有多少东西” |
| 粒子变密时 | 值不应变大 | 总量应该变大 |
| 用哪种 | 归一化平均 | Accumulated + Add（守恒总和） |

广延量累加后除以体素体积就得到密度，正好是 <mention url="https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de">Mass/Density</mention> 里的 $m = \rho V$。

### G2P：插值采样

$$
q_p = \sum_i w_{ip}\,q_i
$$

就是在粒子位置做一次三线性插值。

### 一对伴随算子

权重一致时，P2G 和 G2P 只是求和的方向相反：一个对粒子求和，一个对格点求和。写成矩阵就是 $G = S^T$，总量守恒正是从这里来的。这要求 P2G 用 Accumulated 的累加写法；默认的归一化平均要除以权重和，邻域又按粒子半径取，所以和三线性 G2P 不是严格的转置关系。

但往返一次并不是恒等：$G \circ S \neq I$，每次都会丢信息。PIC / FLIP / APIC 就是对这个损失的三种处理。

---

# 2. 用节点参数拼出 PIC / FLIP / APIC（这页的核心）

| 方法 | 对应的节点设置 | 几何含义 |
| --- | --- | --- |
| <b>PIC</b> | G2P：Source Field = 投影后的速度，Calculation = <b>Copy</b> | 粒子速度被替换成网格能表示的部分 → 平滑但糊 |
| <b>FLIP</b> | 先算出增量场 $\Delta u = u_{new} - u_{old}$，再 G2P 用 Calculation = <b>Add</b> | 只取回变化量，网格表示不了的细节留在粒子上 → 细节多但嘈杂 |
| <b>混合</b> | PIC 和 FLIP 两种结果按比例混合 | 就是 <mention url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">PIC / FLIP / APIC</mention> 里的 $s$ 滑块 |
| <b>APIC</b> | G2P 打开 <b>Preserve Angular Momentum</b>，P2G 打开 <b>Use Angular Momentum</b> | 粒子多带一个局部仿射信息，线性变化的速度往返无损 |

<b>APIC 的工程化细节</b>：Preserve Angular Momentum 会在每个粒子上多写<b>三个向量属性</b>（每个轴一个）。三个向量拼起来恰好是一个 $3\times3$ 矩阵，对应 <mention url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">PIC / FLIP / APIC</mention> 里的仿射矩阵 $C_p$（这是按文档描述的对应关系，内部存放格式未验证）。

<callout color="yellow_bg">
说明：上表是“用这两个节点可以拼出来”。FLIP Solver 内部是否就是这样搭的，在 H22 里看不到内部网络，无法确认。
</callout>

---

# 3. 参数 ↔ 方法选项

### Gas Particle to Field（P2G）

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Destination Field</b> | 写入的场，维度要和粒子属性一致 |
| <b>Particles / Particle Group</b> | 来源粒子及其子集 |
| <b>Use Attribute / Attribute</b> | 搬哪个属性；不用属性时每个粒子当作值为 1（于是得到粒子密度） |
| <b>Accumulated</b> | 广延量模式：只撒 8 个最近体素，配合 Add 守恒总和 |
| <b>Extrapolated</b> | 不在任何粒子半径内的体素，取最近粒子的值（可能很贵） |
| <b>Max Extrapolate Cells / Distance</b> | 限制外推范围，只补洞不填满整个域 |
| <b>Threshold</b> | 权重和低于阈值时不做归一化，值直接落向 0 |
| <b>Bandwidth</b> | 关闭外推时，把所有粒子半径放大若干格，保证小粒子与分辨率无关地被采到 |
| <b>Assume Uniform Radius</b> | 假设所有粒子半径相同，换用更快的空间查询，能扩展到百万级粒子 |
| <b>Extrapolation Index</b> | 配合均匀半径使用的点号索引场（可用 Gas Particle to SDF 输出的 Surface Index），保证面采样场不漏粒子 |
| <b>Use Angular Momentum</b> | APIC 的 P2G 半边；开启后传输半径固定为体素大小，不再用 pscale |
| <b>Scale by Voxel Volume</b> | 除以体素体积，让粒子贡献的总量与分辨率无关 |
| <b>Calculation</b> | 写入方式：Copy / Add / Subtract / Multiply / Divide / Max / Min / Average |

### Gas Field to Particle（G2P）

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Particles / Particle Group</b> | 要写入的粒子 |
| <b>Attribute / Create Missing Attribute</b> | 写入的点属性；标量场对 float，向量场对 vector，矩阵场对 9 float |
| <b>Source Field</b> | 采样哪个场；多个场依次应用 |
| <b>Preserve Angular Momentum</b> | APIC 的 G2P 半边：多写三个向量属性记录局部角动量 |
| <b>Angular Momentum Prefix</b> | 这三个属性的名字前缀，要和 P2G 一致 |
| <b>Calculation</b> | Copy = PIC；Add（源为增量场）= FLIP |

两个节点共用一套通用运算参数：Dest / Source / Post 的 Pre-Add、Pre-Mul，以及 Time Scale。

---

# 4. 工程补丁：教科书没讲、但离不开的部分

- <b>Threshold 防噪</b>：归一化平均是除以权重和。边缘体素只被一两个粒子擦到时权重和很小，除出来的值很不可信。低于阈值就不归一化、让它自然衰减到 0。
- <b>外推补洞</b>：粒子稀疏处体素会没有值，外推用最近粒子填上。但离粒子越远越贵，所以要用 Max Cells / Distance 封顶。这和 Gas Extrapolate 的思路一致，只是一个从粒子外推、一个沿 SDF 外推。
- <b>分辨率无关</b>：Bandwidth（按格数放大半径）和 Scale by Voxel Volume（除以体素体积）都是为了改分辨率时结果不跳。
- <b>百万级粒子的加速</b>：Assume Uniform Radius 允许用更简单的空间查询；代价是小半径粒子可能不覆盖采样点，所以配一个 Extrapolation Index 兜底。
- <b>APIC 的半径被锁死</b>：开启 Use Angular Momentum 后半径固定为体素大小。一种解释（我的推断）：仿射展开是一阶泰勒，只在一个格子尺度内可信。
- <b>与帧率无关的衰减</b>：Time Scale 选 Multiply 时乘数变成 $m^{t}$（文档写作 $e^{\ln(m)\,t}$）。指数形式保证“每秒衰减多少”和子步切成几块无关，这是对 $dq/dt = (\ln m)\,q$ 的精确积分。

---

# 5. 在 Pyro 和 FLIP 里

- <b>FLIP</b>：每个子步都走一次 P2G → 投影 → G2P，这对节点是整个解算器的骨架。
- <b>Pyro</b>：速度一直在网格上，主流程不需要 P2G / G2P。这就是两个 solver 在速度存放位置上的分歧。
- <b>当作通用采样工具</b>：G2P 不只搬速度，任何场都能采到粒子上。例如把 surface SDF 采样成每个粒子到液面的距离，用来控制速度，见 <mention url="https://app.notion.com/p/1e63d2854726807d92a1c9cc0bdbd3cf">(Trick)waterfall Gas Field to Particle</mention>。

---

# 6. 相关页面

- <mention url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">PIC / FLIP / APIC</mention>：三种方法的理论、仿射矩阵和 PIC / FLIP 混合比例
- <mention url="https://app.notion.com/p/1fc3d2854726805a8f8accd5cd7f3158">数值耗散问题</mention>：P2G / G2P 往返带来的耗散
- <mention url="https://app.notion.com/p/1e63d285472680b9a9f5c5675e44371d">Particle Radius Scale</mention>：粒子半径如何影响 P2G 的邻域
- <mention url="https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de">Mass/Density</mention>：广延量与密度
- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：P2G 和 G2P 之间做的那一步
</content>
</page>
