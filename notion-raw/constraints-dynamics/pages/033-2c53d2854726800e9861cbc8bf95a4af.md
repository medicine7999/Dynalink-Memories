<!-- notion-backup | exported 2026-12-22T22:03:00Z | id 2c53d2854726800e9861cbc8bf95a4af -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2c53d2854726800e9861cbc8bf95a4af as of 2026-11-10T04:21:26.382Z:
<page url="https://app.notion.com/p/2c53d2854726800e9861cbc8bf95a4af">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2c53d2854726800e9861cbc8bf95a4af","主题分组":"POP与粒子","分类":"粒子","名称":"POP Steer","求解器":"POP","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
POP Steer 解决的是<b>方向控制问题</b>：

- 不直接写力，而是写<b>运动意图</b>
- 多规则共同决定<b>最终方向</b>
- 每条规则有<b>权重</b>，由 Crowd 或 Solver 仲裁

这让粒子趋近真实群体行为，而不是单点吸引。

| 节点 | 核心作用 |
| --- | --- |
| <b>POP Steer Seek</b> | 让粒子朝某个目标位置（pos/point/SDF）移动 |
| <b>POP Steer Avoid</b> | 让粒子避开目标区域或障碍物 |
| <b>POP Steer Cohesion</b> | 让粒子靠近邻域粒子中心，维持群体凝聚 |
| <b>POP Steer Separation</b> | 让粒子与邻域粒子保持距离，避免重叠 |
| <b>POP Steer Alignment</b> | 让粒子匹配邻域粒子的速度方向 |
| <b>POP Steer Wander</b> | 生成随机但连续的方向变化，使运动不死板 |
| <b>POP Steer Path</b> | 让粒子沿路径或曲线前进 |
| <b>POP Steer Obstacle Avoid</b> | 避开具有体积的几何障碍物（VDB/SDF） |
| <b>POP Steer Crowd</b> | 把多个 steer 规则组合为行为代理系统（人群、群体 AI） |

### <b>1. POP Steer Seek</b>

<b>作用</b>

驱动粒子向目标点或几何吸附。

<b>关键点</b>

- 求方向向量 <code>(goal - P)</code>
- 计算 steer velocity
- 支持多个目标与权重混合

<b>用途</b>

粒子靠近物体、吸附表面、形成结构。

---

### <b>2. POP Steer Avoid</b>

<b>作用</b>

从目标反方向施加 steer，让粒子避开区域。

<b>特点</b>

- 常对点集、体积、线段等对象生效
- 可设置距离阈值与衰减

<b>用途</b>

避免穿透、避开危险区域、保持轨道空间。

---

### <b>3. POP Steer Cohesion</b>

<b>作用</b>

让粒子向邻域粒子中心移动，维持群体聚集。

<b>算法</b>

- <code>pcfind</code> 查找邻域粒子
- 求邻域质心
- 生成指向质心的方向

<b>用途</b>

鸟群、鱼群、沙尘簇状结构等自组织行为。

---

### <b>4. POP Steer Separation</b>

<b>作用</b>

让粒子远离邻域粒子，避免重叠。

<b>逻辑</b>

- 避免 Cohesion 导致所有粒子堆积成点
- 通过距离阈值产生分离力

<b>用途</b>

群体空间分布均匀化。

---

### <b>5. POP Steer Alignment</b>

<b>作用</b>

让粒子匹配邻域粒子的运动方向。

<b>结果</b>

群体速度方向一致，避免轨迹混乱。

<b>用途</b>

队列式运动、群体航向一致性。

---

### <b>6. POP Steer Wander</b>

<b>作用</b>

生成平滑随机 steer，使方向变化非线性。

<b>参数重点</b>

- Wander Rate（变化频率）
- Strength（影响力度）

<b>用途</b>

烟尘、昆虫、随机游走的群体行为。

---

### <b>7. POP Steer Path</b>

<b>作用</b>

让粒子沿路径（曲线、轨迹）前进。

<b>原理</b>

- 曲线计算最近点
- 沿切线方向产生 steer

<b>用途</b>

轨道行走、粒子巡逻、路径动画。

---

### <b>8. POP Steer Obstacle Avoid</b>

<b>作用</b>

避开带体积的障碍物。

<b>必备输入</b>

- VDB 或 SDF 障碍场
- 内部对梯度计算方向反推

<b>用途</b>

人群绕行、粒子避让、复杂导航。

---

### <b>9. POP Steer Crowd</b>

<b>作用</b>

将多个 Steer 的结果合并构建行为代理。

<b>功能</b>

- rule blending（规则混合）
- group 权重分配
- 多节点权重 arbitration（仲裁）

<b>用途</b>

鸟群、鱼群、人群<b>群体智能</b>系统

---
</content>
</page>
