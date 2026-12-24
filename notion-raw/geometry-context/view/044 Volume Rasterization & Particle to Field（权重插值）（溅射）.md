<!-- notion-backup | exported 2026-12-22T22:06:30Z | id 2553d28547268030a9b5fa6fff62ae78 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d28547268030a9b5fa6fff62ae78 as of 2026-11-04T04:23:38.509Z:
<page url="https://app.notion.com/p/2553d28547268030a9b5fa6fff62ae78" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-809b-9740-007a2ac87d54">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d28547268030a9b5fa6fff62ae78","分类":"原理","名称":"Volume Rasterization & Particle to Field（权重插值）（溅射）","来源":"","标签":["权重插值"],"状态":"Volume"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-809b-9740-007a2ac87d54","name":"volume","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/7c03e04d-43a7-42ca-8c5e-7efc52fb6d5e/volume.svg"}}</iconMetadata>
<content>
粒子到体积的第一条主线：体素里存属性值或总量。第二条主线存距离，见 <mention url="https://app.notion.com/p/2553d285472680d5a43af4acd67f04af">VDB From Particles & Gas Particle to SDF（距离场）</mention>。

对每一个体素中心点，累加周围粒子对它的贡献

Volume Rasterization / Gas Particle to Field 本质上都是：<br />插值函数 + 权重累计的方式，把粒子上的离散属性映射到体素网格（field / volume / VDB）上。

### 两种写法

| 写法 | 计算 | 用在 |
| --- | --- | --- |
| 累加 | <code>q_i = Σ_p w_ip q_p</code> | 广延量（质量、体积）：粒子变密时总量应该变大 |
| 归一化平均 | <code>q_i = Σ_p w_ip q_p / Σ_p w_ip</code> | 强度量（速度、温度）：粒子变密时值不应变大 |

### 节点对照

|  | Volume Rasterize Attributes | Gas Particle to Field |
| --- | --- | --- |
| 用途 | 把点云的 float / vector 属性烘焙成 VDB，内部用 Volume Rasterize Particles | 每个子步把粒子转到网格上 |
| 输出 | 稀疏 OpenVDB | DOP 场；FLIP 速度场为稠密 MAC 格 |
| 邻域与权重 | Filter 选 Gaussian 或 Box。Gaussian 边缘平滑，粒子大时有用；粒子小于体素时 Box 更快，结果相近 | 默认按粒子半径取邻域；Accumulated 只写最近 8 个体素，权重是三线性 |
| 写法 | Weighted Average / Covered Average / Accumulated / Stochastic | 默认归一化平均；Accumulated 配 Add 累加 |
| 总量 | Accumulated 是简单相加；Coverage Attribute 总是用 Accumulated 写入 | Accumulated + Add 保住总和；默认的归一化平均不保总和 |

Gas Particle to Field 的完整参数和 PIC / FLIP / APIC 见 <mention url="https://app.notion.com/p/4013d2854726813a82cfc43574a95bbe">Gas Particle to Field & Gas Field to Particle（P2G / G2P）</mention>。
</content>
</page>
