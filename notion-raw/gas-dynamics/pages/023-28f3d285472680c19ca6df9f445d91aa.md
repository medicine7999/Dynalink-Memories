<!-- notion-backup | exported 2026-12-23T11:37:50Z | id 28f3d285472680c19ca6df9f445d91aa -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/28f3d285472680c19ca6df9f445d91aa as of 2026-11-03T10:47:16.011Z:
<page url="https://app.notion.com/p/28f3d285472680c19ca6df9f445d91aa" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/28f3d285472680c19ca6df9f445d91aa","分类":"速度与力场","名称":"<b>Gas Disturb</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
工作机制：给速度场加随机力，打碎原本平滑的流动，在边缘制造起涡、卷动、破碎的小尺度细节。这些局部动量变化随时间相互抵消，所以不改变整体运动和宏观形态。小尺度局部形变归 Gas Disturb，低频的大尺度位移和翻滚归 Gas Turbulence。

核对修正：Gas Disturb 2.0 用的不是 curl noise。随机向量是分块常数的多层噪声（Block-Based）或每体素独立的随机向量（Continuous），本身不保证无散度，散度靠之后的压力投影去掉。

## 两种噪声模式

- <b>Continuous</b>：每个体素独立随机，细节在体素尺度，适合雪崩类效果；体素太小会显得很噪；图案每帧都变。对应 OpenCL 的 <code>cl_continuous</code>，遍历整个包围盒，容器空白多时浪费算力。
- <b>Block-Based</b>（默认）：多层分块常数噪声叠加。对应 <code>cl_blocks</code>，只在激活区块（8×8×8 或 16×16×16）里生成噪声，显存占用和速度都好得多。
- 两种模式都会按体素大小补偿力的大小，换分辨率效果接近。
- 想接近老版 Gas Disturb：Block-Based，Max Octaves 设 1，Strength 取老版 Disturbance 的 24 倍。

## 两种作用方式

- 默认线性：随机力直接加到 Disturb Field 上，改速度的大小和方向。
- <b>Rotational Force</b>：把速度向量转向随机方向，长度不变，相当于只改动量方向、保持动能。此时 Strength 表示旋转得多快。官方说明这种方式特别适合给火焰加性格。

## 参数

| 参数 | 说明 |
| --- | --- |
| <b>Strength</b> | 力的强度；开 Rotational Force 时是旋转速度 |
| <b>Threshold Range</b> | 把 Threshold Field 从这个范围映射到 0–1 作为强度乘数；低于范围第一个值的体素不施加扰动。取代旧版布尔截断的 Cutoff |
| <b>Base Block Size</b> | 最大一层块的尺寸（Block-Based） |
| <b>Lacunarity</b> | 相邻两层块大小之比，2 表示每层块缩小一半 |
| <b>Roughness</b> | 相邻两层幅度之比；低值保留块状结构，接近或超过 1 趋向白噪声 |
| <b>Max Octaves</b> | 最多叠加几层；块小于一个体素时自动截断并补偿 |
| <b>Pulse Length</b> | 噪声图案保持不变的秒数，只在 Block-Based 有效；小值抖动，大值平滑连续 |
| <b>Reference Scale</b> | Continuous 模式下的归一化尺度，按场景尺度设好后不动，用 Strength 微调 |
| <b>Control Field</b> | 用另一个场缩放强度，可 remap ramp |
| <b>Stencil Field</b> | 值大于 0.5 的体素才计算 |

内部结构上是用控制遮罩和阈值去调制程序化噪声，再作用到速度场。

## Pyro Solver (Sparse) 里的 Disturbance 和 Shredding

用 hython 在 Houdini 22.0.368 里拆开 Pyro Solver (Sparse) 核对：<code>disturb_vel</code> 和 <code>shred_vel</code> 都是 <code>gasdisturb::2.0</code>，老的 Gas Shred 节点还在，但内部已经不用。两者都在 Forces 合并里，顺序是 Disturbance → Shredding → Turbulence → density gravity → 用户接的 Forces 输入，然后做最终压力投影。

| 参数 | Disturbance | Shredding |
| --- | --- | --- |
| Rotational Force | 关（线性加速） | 开（只转方向） |
| Threshold Field | density | flame |
| Threshold Range | 0.05 到 0（反向，密度越低越强，作用在烟的边缘） | 0.1 到 1（flame 越大越强） |
| Max Octaves | 3 | 1 |

所以 Disturbance 适合打散光滑的烟帽；Shredding 随机改变流向但不加速也不减速，适合火焰，没有它火焰会被竖直的舌头主导。

## 老版 Shredding 与为什么换掉

老 Gas Shred 沿温度梯度推拉速度：低于阈值拉伸，高于阈值挤压，作用在冷热交界处，形成条纹和火舌。老 Disturbance 是随机噪声"微雕"，老 Shredding 是确定性梯度"硬推拉"，两者底层原本完全不同构。

老 Shredding 的问题：

- 依赖温度扩散和分辨率，扩散越低越明显、分辨率越高梯度细节越多，换分辨率就要重调
- 推拉会改变速度大小，相当于注入或抽走能量，容易产生大散度、发散爆炸或碎渣
- 要算全场梯度，和稀疏 tile 配合不好

H18 引入 Sparse Pyro 时在底层去掉了这套逻辑，所有边缘高频细节统一服从 gasdisturb 2.0 的掩码架构：控制场和阈值场决定哪里作用、多强，随机向量决定怎么动，Shredding 变成旋转。好处是稳定、和分辨率及温度扩散解耦、复用块大小和 Pulse Length、控制接口统一、只维护一个稀疏 OpenCL 内核。

## 得失与业内反馈

失去的是老版的结构耦合：老版的作用位置跟着温度梯度走，火舌自然出现在冷热交界；新版只靠控制场（默认 flame）限定范围，用不好容易有均匀噪声感、火舌缺方向和层次。H18 初期也有人不知道怎么复现以前两个不同尺度 Gas Disturb 叠加的做法。

论坛印象（不是统计结论）：Sparse 的性能和可控性普遍认可；对特写火焰挑剔的人会 Shredding、Disturbance、Turbulence 分尺度组合，用自定义控制场找回结构感，或把老 Gas Shred 接回去。Sharpening 和 Shredding 同时开容易出 hash。

## 用温度梯度复现老 Shredding

思路：温度梯度大小作为 Shredding 的控制场，让新 Shredding 只在冷热交界处起作用。全部用节点，接在 Pyro Solver 的 <b>Sourcing</b> 输入上。

1. Gas Match Field：建标量场 tempgrad 和向量场 tempgradv，参考场 temperature
2. Gas Analysis，Analysis 选 Gradient：temperature → tempgradv
3. Gas Analysis，Analysis 选 Length：tempgradv → tempgrad

为什么接 Sourcing：Sparse 只有 Objects、Advection、Sourcing、Forces 四个输入（没有 Pre-Solve）。接在 Forces 上的节点排在内置 Shredding 之后，梯度会晚一个子步；Sourcing 在 Forces 之前运行。

Pyro Solver 的 Shredding 页签：

- Control Field 设 tempgrad；Control Range 下限取内部平缓区的数值，上限取边界最强处的数值，先打开场的可视化看范围（数值和温度范围、体素大小有关）；ramp 偏上凸让效果集中在边界
- Threshold Field 保留 flame，两者相乘，只在火焰内的边界起作用
- Block Size 设小、接近体素尺寸；Pulse Length 设短
- 温度扩散越低梯度越锐利，越接近老版

## 可选：补回挤压、拉伸

新版只旋转，没有方向性。在 <b>Forces</b> 输入接一个 Gas Field Wrangle（绑定 vel、temperature、tempgradv、flame），它排在内置 Shredding 之后、最终压力投影之前：

```c
float thr  = chf("threshold");
float k    = chf("strength");   // 从很小开始，如 0.1
vector g   = v@tempgradv;
float glen = length(g);
if (glen > 1e-6 && f@flame > 0.05) {
    vector n = g / glen;
    float vn = dot(v@vel, n);                  // 速度在梯度方向的分量
    float s  = (f@temperature < thr) ? 1 : -1; // 低温拉伸，高温挤压
    v@vel += n * vn * s * k * f@TimeInc * 24;  // 按时间步缩放
}
```

只是近似，会改变速度大小，把老版的不稳定也带回一部分，强度要小。调试顺序：先只做控制场，对比无控制场版本，火舌应集中在外缘和冷热交界；缺方向性时再小剂量加这一步。要原汁原味，可以直接把老 Gas Shred 接进 Forces，但会失去新版的稳定性。

## 已知问题

- 流体速度趋近于零或方向剧烈反转时，单靠 Gas Disturb 会出现明显的十字形网格伪影，加子步或提分辨率都消不掉。建议对流改用 BFECC、最高精度的 Trace Method，并设很小的 Blend 来平滑。
</content>
</page>
