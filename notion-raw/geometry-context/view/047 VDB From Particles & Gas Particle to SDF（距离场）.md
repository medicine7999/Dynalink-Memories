<!-- notion-backup | exported 2026-12-23T01:35:08Z | id 2553d285472680d5a43af4acd67f04af -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d285472680d5a43af4acd67f04af as of 2026-11-04T04:18:02.582Z:
<page url="https://app.notion.com/p/2553d285472680d5a43af4acd67f04af" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-8032-8b5f-007a6f6064ec">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d285472680d5a43af4acd67f04af","分类":"原理","名称":"VDB From Particles & Gas Particle to SDF（距离场）","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-8032-8b5f-007a6f6064ec","name":"openvdb","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/bdea8e92-d164-4b5c-8928-2c1762dbcd26/openvdb.svg"}}</iconMetadata>
<content>
粒子到体积的第二条主线：体素里存到粒子的距离，用它定义表面。第一条主线存属性值或总量，见 <mention url="https://app.notion.com/p/2553d28547268030a9b5fa6fff62ae78">Volume Rasterization & Particle to Field（权重插值）（溅射）</mention>。

基于 $\phi(x)=\min_i (|x-p_i|-r_i)$，用最近点距离和粒子半径核构造一个 SDF。

每个粒子会根据其半径生成一个局部距离场。

例如，距离粒子中心越近，SDF值越小。

VDB 体素的值由周围粒子的距离场合并决定，如取最小值或加权平均。<br />所有粒子的局部场会被合并为全局场，最终通过阈值提取体积表面。

粒子半径  +  (bandwidth × 体素尺寸)  ≥  ½ × 体素尺寸

Point Radius Scale	把粒子画成多大的球	球的真正半径 r<br />Interior / Exterior Bandwidth	给这颗球再套几层 决定算法往外多扩几格体素<br />Weight Factor	只影响每格体素权重，不扩大搜索半径

<p />

### VDB From Particles 的输出

- Distance VDB：每个体素记录到最近粒子的距离，可以是有符号（SDF）或无符号。
- Fog VDB：以 <code>pscale</code> 为半径的球内为 1、球外为 0，不是权重累加。
- Mask VDB：最大半径和最小半径两个 level set 表面做 CSG 差得到的 fog，用来约束后续平滑，防止表面细节被抹掉。
- Point Attributes：另外生成属性 VDB，只写粒子附近的体素。
- Minimum Radius in Voxels：小于这个半径的粒子被忽略；文档建议不要低于 1.5，否则容易锯齿。

文档核对（H21）：外扩格数的参数叫 Half-Band Voxels，未见 Interior / Exterior Bandwidth 和 Weight Factor。上面那几行是原笔记，具体以你当前版本的节点为准。

### Gas Particle to SDF

| Method | 体素的值 |
| --- | --- |
| Average Position | 半径覆盖到该位置的所有粒子的加权平均距离 |
| Closest Particle | 到最近粒子的距离 |
| Closest Particle Uniform Radius | 同上，但假设半径一致，换用更快的空间查询，能扩展到数百万点 |

- Surface Index：Closest 两种模式下，记录每个体素用的是哪个点的点号。Gas Particle to Field 的 Extrapolation Index 可以直接用它。
- Rebuild SDF：默认输出是到最近点的距离，开启后重建成有效 SDF，只在 Closest Particle Uniform Radius 下有效。

所以这条线的共同点是存距离，不全是取 min：Average Position 是加权平均距离。

Rebuild 这一步在 FLIP 流程中的位置见 <mention url="https://app.notion.com/p/1df3d285472680f7917bc3f6ec560ab3">Rebuild （Gas Particle to SDF）& Advect （Gas Advect Field）</mention>。
</content>
</page>
