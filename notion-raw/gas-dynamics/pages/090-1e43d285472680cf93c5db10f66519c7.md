<!-- notion-backup | exported 2026-12-23T11:40:24Z | id 1e43d285472680cf93c5db10f66519c7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e43d285472680cf93c5db10f66519c7 as of 2026-09-02T03:06:32.546Z:
<page url="https://app.notion.com/p/1e43d285472680cf93c5db10f66519c7" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2923d285-4726-80e9-aa21-007a43aebfc8">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e43d285472680cf93c5db10f66519c7","分类":"Solver Pipeline（主流程）","名称":"Volume Loss","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2923d285-4726-80e9-aa21-007a43aebfc8","name":"gaserror","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/d6df7386-6fb3-4748-99f8-538f613ea8ca/gaserror.svg"}}</iconMetadata>
<content>
如何解决小体积高速移动的水造成的volumeloss

| 方法 | 对 CFL 的影响 | 对 Froude 数的影响 | 对 Volume Loss 的趋势 |
| --- | --- | --- | --- |
| 放大流体比例（物理长度 L ↑） | 间接降低 CFL（网格分辨率相对变粗） | 降低 Fr | 减小 |
| 降低 CFL 数（Δt ↓ 或 Δx ↑） | 直接降低 CFL | 不一定影响 Fr | 减小 |
| 增加 substep | 直接降低单步 CFL | 不影响 Fr | 减小 |

放大流体比例、增加子步、降低 CFL 数，本质上都是<b>降低速度相对于网格/时间步的无量纲比值</b>，这能减少 FLIP 粒子-网格交换过程中的数值耗散，从而缓解 volume loss。

## 缩放放大流体框对无量纲数的影响

在流体模拟里，常用的无量纲数之一是 <b>Froude 数</b>：

$$
Fr = \frac{U}{\sqrt{g L}}
$$

- U：特征速度（m/s）
- g：重力加速度
- L：特征长度（通常取网格尺寸或物理特征尺度）

在 FLIP 里：

- <b>放大流体域的比例</b>（保持物理参数不变）会让<b>同一数值网格对应的物理长度 LL 变大</b>。
- LL 变大 → 分母 gL\\sqrt\{g L\} 变大 → FrFr 变小。
- 这等于<b>相对速度变慢</b>，惯性效应减弱，重力效应相对增强 → CFL 条件下相对稳定，数值耗散（volume loss）倾向变小。

---

## 降低 CFL 数

CFL 数（Courant–Friedrichs–Lewy 条件）：

$$
CFL = \frac{U \, \Delta t}{\Delta x}
$$

- UU：速度尺度
- Δt\\Delta t：时间步长
- Δx\\Delta x：空间步长（体素大小）

降低 CFL 数的方法：

- 减小 Δt\\Delta t（更小的时间步）
- 增大 Δx\\Delta x（更粗的网格）

数值意义：

- <b>小 CFL</b> → 每步粒子移动更少的体素 → 粒子/网格交换更精确 → advection 误差减少 → volume loss 变小。
- 所以降低 CFL，确实和<b>放大流体比例</b>一样，都会降低数值上“速度的无量纲比值”，让流动更稳定。

---

## <b>增加子步（substep）数量</b>

<b>增加子步（substep）数量</b>，在同一模拟时长里做更多求解迭代。

- 增加 substep → 相当于<b>隐式降低 CFL 数</b>（每子步的 Δt\\Delta t 更小）
- 效果同样是减少 advection 误差 → 缓解 volume loss。
</content>
</page>
