<!-- notion-backup | exported 2026-12-23T11:37:12Z | id 2923d285472680ca8920dad8b1466e01 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2923d285472680ca8920dad8b1466e01 as of 2026-11-03T11:09:57.087Z:
<page url="https://app.notion.com/p/2923d285472680ca8920dad8b1466e01" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2923d285472680ca8920dad8b1466e01","分类":"燃烧与发射源","名称":"<b>Gas Burn</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
Gas Burn 是 Sparse Pyro 的燃烧节点（Pyro Solver 的 Flames 页签内部就是它）：读取燃烧场，按燃烧场的剩余寿命把它转化为烟（density）、温度（temperature）、膨胀（divergence）三种输出，同时把燃烧场本身消耗掉。

## 燃烧场用什么：官方推荐 flame

- 燃烧场就是 <b>flame</b>：它存的是反应物（燃料）的剩余寿命，被速度场平流，靠 sourcing 补充，由解算器按 Flame Lifespan 消耗并产生输出。Gas Burn 的 Source 绑定默认就是 flame
- H18 以前用 fuel 场：燃料在高温处点燃，产生瞬时 burn 场，再刷新 heat。这套已经被取代
- 现在的推荐流程：瞬时的 burn 在 SOP 里做好，作为 sourcing 带进来，合并到 flame 和 divergence 上（例子是 Sparse Fireball 工具架：burn 体积作为初始爆炸的源）。好处是可预测、可控，比如想让燃料上升，直接按想要的速度去动画 burn 源
- 蔓延的火：用 Pyro Source Spread SOP 在点云上模拟蔓延，对应 Spreading Fire 工具架
- 往 flame 里 source 时，Volume Source 的合并方式推荐 <b>Maximum</b>：源处的 flame 被刷新，又不会像 Add 那样过度累积
- Flame Lifespan 越大反应越慢：Lifespan 为 2 时，flame 值 1 要 2 秒才耗尽
- flame 也可以直接作为渲染的发光场

在 SOP 里燃烧场、温度场可以随便命名和绘制，在 Volume Source 里映射到对应名字即可。温度是数值模拟的核心，驱动浮力和平流，让整个模拟动起来。

核对修正：说 flame 只用于渲染、从温度场插值得来、不影响数值模拟，这是老版 Pyro 的情况。Sparse Pyro 里 flame 会通过 Gas Burn 产生温度、膨胀和烟，所以会影响模拟。

## 烟从燃烧场产生（Smoke 输出 → density）

这是燃烧重要的视觉效果之一：火焰顶部、外缘逸出的黑烟，就是反应物快耗尽时生成的碳烟。

- <b>按寿命阶段分配</b>：flame 值先从 Flame Range 映射到 0–1，再可选经过 Flame Ramp，乘以 Emission Amount。把烟的 Flame Range 放在寿命后段（比如 flame 以 1 发射时设 0.1–0.4，配一个山形 ramp），反应物年轻时只放热，快用完时才冒烟，就形成下面是火、上面是烟，烟也不会挡住火焰根部
- ramp 端点不为 0 时，范围外那一侧的 flame 值也会产生输出；想只在范围内冒烟，两端要为 0
- <b>Emission Amount</b> 决定烟看起来有多厚
- <b>合并方式</b>：Maximum（默认）只在还没饱和的地方补烟，防止 density 无限增长；Add 不管已有多少直接累加，按时间步归一化，Emission Amount 表示每个标准帧（1/24 秒）加多少，适合重型爆炸、大烟柱
- 燃料越"脏"、供氧越不足，碳烟越多（汽油、橡胶、塑料）：观察真实火焰后，把烟输出调多

## 温度输出（Temperature → temperature）

模拟放热反应，让火球保持高温、持续上升，爆炸里特别有用。Temperature Amount 控制总量。

- Pull（默认）：按时间步无关的方式向输出值靠拢，只在输出高于当前温度的地方起作用，只加热、不降温，最多把气体加热到反应温度。Strength 越大靠得越紧
- Add：按时间步累加

## 膨胀输出（Expansion → divergence）

产生向外的速度，让爆炸在初始爆轰之后继续膨胀；上升火球加一点会有"翻滚"感，并且可控地持续膨胀。Expansion Rate 越大膨胀越快。

## 燃烧场的消耗方式（Mode）

| 模式 | 行为 |
| --- | --- |
| Dissipation Rate | 按比例蒸发，指数衰减 |
| Subtraction Rate | 每秒减固定量，线性 |
| Lifespan（默认） | 按寿命耗尽 |
| Half-Life | 半衰期衰减 |

还可以用 Control Field（比如密度、温度）和 Bound（沿某个轴的范围）限制燃烧的强度和区域，各输出也都有自己的控制场。

## 理论背景

把燃烧简化成"燃尽时间（flame lifespan）+ 燃烧阶段（flame range）+ ramp"的思路来自图形学常用的反应-扩散模型。原型来自《Physically Based Modeling and Animation of Fire》，后来 Bridson 和 Fedkiw 用简化的 reaction-diffusion 加 progress variable 进一步强化。核心是不做复杂化学反应链，只用一个随时间衰减的标量场驱动升温、生烟、膨胀。

- flame lifespan 对应 reaction progress variable 的衰减时间常数
- flame range 加 ramp 对应论文里的输出函数，把 0–1 映射到烟、温度、膨胀量
- 几种消耗模式对应反应速率的不同近似（线性、指数、比例）

<toggle>
内部实现（VEX）

<image source="../assets/2923d285472680ca8920dad8b1466e01/image.png">
默认的field绑定关系
</image>

```mermaid
graph LR
A[(燃料源)] --> B[🧊 Cooling 衰减计算]
B -->|tmod 修正| C[☁️ Smoke 烟雾生成]
B -->|tmod 修正| D[🌡 Temperature 温度提升]
B -->|tmod 修正| E[💨 Expansion 膨胀推力]
```

初始化与消耗：

```c
float timestep = @TimeInc;
float dt = timestep;
float tmod = 1;           // 时间缩放系数，用于衰减后的通道修正
float source = f@source;  // 默认 flame 场
// ...按 Mode 算出 decay
source -= decay;
f@source = source;
dt = (rate == 0.0f) ? 0.0f : decay / rate;  // 实际燃烧时间步长
tmod = dt / timestep;
```

烟：

```c
float drate = fit(source, chf("smoke_sourcerangemin"), chf("smoke_sourcerangemax"), 0, 1);
if (ch("smoke_remapsource"))
    drate = chramp("smoke_sourceramp", drate);
// Add:     f@density += drate * dt * 24;
// Maximum: f@density = max(f@density, drate);
```

温度：

```c
float trate = fit(source, chf("temperature_sourcerangemin"), chf("temperature_sourcerangemax"), 0, 1);
if (ch("temperature_remapsource"))
    trate = chramp("temperature_sourceramp", trate);
// Add:  f@temperature += trate * dt * 24;
// Pull: f@temperature = lerp(trate, f@temperature, exp(-strength * dt));
```

膨胀：

```c
float erate = fit(source, chf("div_sourcerangemin"), chf("div_sourcerangemax"), 0, 1);
if (ch("div_remapsource"))
    erate = chramp("div_sourceramp", erate);
erate *= chf("div_amount");
if (ch("docooling")) erate *= tmod;
f@divergence += erate;
```
</toggle>
</content>
</page>
