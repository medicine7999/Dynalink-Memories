<!-- notion-backup | exported 2026-12-23T11:37:33Z | id 1e53d285472681148ca4cd2745538183 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472681148ca4cd2745538183 as of 2026-10-31T09:57:16.373Z:
<page url="https://app.notion.com/p/1e53d285472681148ca4cd2745538183" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472681148ca4cd2745538183","主题":"求值与位移","分类":"ocean layer","名称":"ocean specturm","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
如何为每个体素（或点）生成波的角频率 <code>@frequency</code> 与初始相位 <code>@phase</code>。

这段代码就是 <b>为每个频谱格点生成对应的色散角频率 ω 与随机相位 φ</b>。它考虑了：

1. <b>网格物理尺寸</b> ⇒ 决定波向量大小；
2. <b>重力 / 水深</b> ⇒ 影响色散关系；
3. <b>随机种子</b> ⇒ 产生不同相位，使海面看起来自然；
4. <b>循环选项</b> ⇒ 保证动画无缝首尾衔接。

这些 <code>@frequency</code> 和 <code>@phase</code> 随后被 Ocean Evaluate 转换成位移、速度等空间域字段，驱动最终的海面动画。

---

## 设置参数

```c
float gridsize  = chf("gridsize");   // 海面网格的物理尺寸
float gravity   = chf("gravity");    // 重力常数
int   seed      = chi("seed");       // 随机种子
float depth     = chf("depth");      // 水深
int   loop      = chi("loop");       // 是否启用循环动画
float loopperiod= chf("loopperiod"); // 循环周期（秒）
```

---

## 选择采样平面并计算二维索引

```c
int plane = 2; // 固定在 XY 平面
vector2 voxidx = twod(@ix,  @iy,  @iz,  plane); // 体素的 2D 索引
vector2 res    = twod(@resx,@resy,@resz,plane); // 该平面的分辨率
```

- 设 <code>plane=2</code> 表示我们用 <b>XY</b> 作为频域网格，因此 <code>voxidx = (ix, iy)</code>，<code>res = (resx, resy)</code>。
- <code>@ix, @iy, @iz</code> 是当前体素/点在三维体积中的整型下标。
- <code>twod()</code> 将 <code>@ix, @iy, @iz</code> 投影到指定平面得到 2D 坐标 <code>voxidx</code>，同时返回该平面的分辨率 <code>res</code>。

---

## 调用核心函数wavefrequencyphase计算色散关系和随机初始相位

```c
float frequency, phase;
wavefrequencyphase(
    voxidx,       // 体素在 2D 频域网格中的坐标
    res,          // 分辨率
    gridsize,     // 物理网格尺寸 Δx
    gravity,      // g = 9.81
    depth,        // 水深 (∞ 表示深水)
    seed,         // 生成均匀分布的随机相位
    loop,         // 保证相位随时间循环周期一致
    loopperiod,   // 循环时长
    frequency,    // [输出] 角频率 ω (rad/s)
    phase         // [输出] 初始相位 φ (rad)
);
@frequency = frequency;
@phase     = phase;
```

---

## 振幅

```c
#include <ocean.h>

// 从 HDA 顶层读取参数
float  scale        = chf("ampscale");
float  gravity      = chf("gravity");
float  depth        = chf("depth");
int    seed         = chi("seed") * 457;   // 混合种子
int    spectype     = chi("spectrumtype");
float  windspeed    = max(chf("windspeed"), 1e-5);
float  dirmove      = chf("dirmove");
float  dirbias      = chf("dirbias");
float  winddir      = radians(chf("winddir"));
float  swell        = chf("swell");
float  fetch        = chf("fetch") * 1000; // km → m
float  gridsize     = chf("gridsize");
float  mink         = chf("mink");
int    distribution = chi("distribution");

int plane = 2;
vector2 idx = twod(@ix, @iy, @iz, plane);
vector2 res = twod(@resx, @resy, @resz, plane);

// 直接计算振幅（无高低频屏蔽）
float amplitude = waveamplitude(
    idx, res, gridsize, scale, gravity, depth, seed,
    spectype, windspeed, dirmove, dirbias,
    winddir, swell, fetch, mink, distribution
);

// 可选 remap
if (chi("remapamplitude"))
{
    int   maxremap = chi("maxmapres");
    float remap    = remapamplitude(idx, res, gridsize, maxremap);
    amplitude     *= chramp("../amplituderamp", remap);
}

// 输出
@amplitude = amplitude;
```

<p />

---

# Amplitude/Frequency/Phase 两个函数的参数分工

大部分情况下，<code>waveamplitude()</code> 和 <code>wavefrequencyphase()</code> 用的是同一套参数值，只是用途不同。

## 两者都用（物理条件）

- <code>gridsize</code>（Δx）：从频域索引算波数 k
- <code>gravity</code>（g）：色散关系和谱幅值都需要
- <code>depth</code>（h）：有限水深修正
- <code>seed</code>：幅值和相位的随机生成

## 只有振幅用（能量谱形状，与时间无关）

- <code>scale</code>（ampscale）
- <code>spectype</code>（Phillips / TMA 等）
- <code>windspeed</code>、<code>winddir</code>、<code>fetch</code>、<code>swell</code>、<code>mink</code>、<code>distribution</code>
- <code>dirmove</code>、<code>dirbias</code>（波向偏向）

## 只有频率/相位用（时间与循环控制）

- <code>loop</code>、<code>loopperiod</code>

### 直观理解

- <b>Amplitude</b>：决定波有多高（能量分布），不随时间变。
- <b>Frequency + Phase</b>：决定波怎么动（相速和初始位置），和时间、循环有关。
</content>
</page>
