<!-- notion-backup | exported 2026-12-23T01:36:36Z | id 25a3d285472680a5873cce44c5302fd1 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/25a3d285472680a5873cce44c5302fd1 as of 2026-11-26T17:33:50.348Z:
<page url="https://app.notion.com/p/25a3d285472680a5873cce44c5302fd1">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/25a3d285472680a5873cce44c5302fd1","名称":"<b>Whitewater Shader</b>","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 核心思路（新旧通用）

- 白水粒子先<b>栅格化成 density 体积</b>，再按体积渲染。<b>不是粒子一套 shader、体积一套 shader</b>
- 同一个体积采样点上叠加两层：
  - <b>体积层</b>：散射 + 吸收 → 雾状、透光、厚度感
  - <b>反射层</b>：用 <b>gradient 当法线</b> 的光泽反射 → 泡沫表面的高光
- <b>Density</b> → 控制体积的不透明度和厚度（主导雾化感）
- <b>Gradient</b> → 体积里本来没有表面法线，用 density（或 SDF）的梯度方向充当法线，反射层才有高光

## 旧版：Basic Whitewater（VEX，Mantra / Karma CPU）

- <code>volumeshadercore1</code>（Volume Shader Core）负责体积层：density 控制雾化与不透明度
- <code>pbrreflect1</code>（PBR Non-Metallic）负责反射层：法线接 gradient
- Karma XPU 不能用

## 新版：Karma Whitewater VOP（H21 起，MaterialX）

- 一个节点把体积层和反射层合在一起，输出 <code>volumeshader</code>，接 volume material
- Karma CPU 和 XPU 都能用；有 <b>Karma Whitewater Material</b> 预设可一键生成
- 输入：
  - <b>Absorption / Scattering</b>：物理系数（单位 m⁻¹），可按 RGB 分别设；<b>density 不再直接接入，要自己乘到这两个系数上</b>
  - <b>Anisotropy</b>：-1～1，负值后向散射，正值前向散射，0 均匀；超过 ±0.8 容易出 fireflies
  - <b>Reflect Color / Reflect Roughness</b>：反射层染色和粗糙度（没有旧版 PBR Non-Metallic 的 IOR / Fresnel 等参数）
  - <b>Gradient</b>：世界空间法线，只给反射层用

## 新旧对比

|  | 旧 Basic Whitewater | 新 Karma Whitewater |
| --- | --- | --- |
| 体系 | VEX | MaterialX |
| 渲染器 | Mantra / Karma CPU | Karma CPU / XPU |
| 体积参数 | density × opacity/scale | absorption / scattering 系数 + anisotropy |
| 反射层 | PBR Non-Metallic（参数多） | 只有 reflect color / roughness |
| 法线来源 | gradient | gradient（不变） |

## 搭建要点

- SOP 里准备好两个场：density（标量 VDB）和 gradient（矢量 VDB，可用 VDB Analysis 对 density 或 SDF 求梯度）
- 材质里读入 density 乘到 scattering / absorption 上，gradient 接到 Gradient 输入
</content>
</page>