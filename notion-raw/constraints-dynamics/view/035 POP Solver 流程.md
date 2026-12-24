<!-- notion-backup | exported 2026-12-22T22:05:00Z | id 2b43d285472680dba449cbcf12b40be0 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2b43d285472680dba449cbcf12b40be0 as of 2026-11-10T04:21:26.267Z:
<page url="https://app.notion.com/p/2b43d285472680dba449cbcf12b40be0">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2b43d285472680dba449cbcf12b40be0","主题分组":"POP与粒子","分类":"粒子","名称":"POP Solver 流程 ","求解器":"POP"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
- PreSolve & ExternalForces
- Force/Torque Integration
- Collision Predict
- Collision Response
- Position Integration
- Aging & Freeze

### 🟣 Pre-Solve：初始化 / 清理

在真正模拟之前，清理不需要参与本轮模拟的粒子，准备 force 槽位。

- <code>kill_dead_at_start</code>：
  <p>
  删除 life 已经结束、或者被标记为 <code>dead</code> 的粒子。
  </p>
- <code>gasexternalforces1</code>：
  <p>
  收集外部力场（重力、风、风场 VDB、POP Force 等）。
  </p>

### 🟣 Force Preparation：力的预处理

对即将用于积分的力做空间上的调整（投影、dragcenter 处理）。

- <code>project_forces_for_sliding</code>：
  <p>
  提前把力投影到碰撞表面切空间，让后面 sliding 决策时更合理。
  </p>
- <code>enable_if_dragcenter</code> / <code>integrate_forces</code>：
  <p>
  当粒子拥有 dragcenter（比如类似空气阻力中心、或者旋转中心）时，使用一套“会产生 torque 的力积分”。
  </p>
- <code>enable_if_not_dragcenter</code> / <code>integrate_forces_without_adding_torque</code>：
  <p>
  不产生 torque，只更新线速度。
  </p>
- <code>merge1</code>：
  <p>
  逻辑上就是“所有力求和”：
  </p>

$\mathbf{F}_{\text{total}} = \sum_i \mathbf{F}_i$

---

### 🟣 Linear Velocity Integration：线速度积分

对

$m\frac{d\mathbf{v}}{dt} = \mathbf{F}$

做一步时间积分，典型是显式欧拉：

$\mathbf{v}^{n+1} = \mathbf{v}^n + \frac{\mathbf{F}_{\text{total}}}{m}\Delta t$

- <code>integrate_forces*</code>：
  <p>
  实际上就是上式。
  </p>
- <code>wipe_force / wipe_airresist / wipe_targetv</code>：
  <p>
  这些只是数据清理：
  </p>

  - force 在本步已经用完
  - airresist / targetv 在本步的作用已经折算进 v
- <code>clamp_particle_speeds</code>：
  <p>
  为了数值稳定和艺术可控，对速度做上限截断。
  </p>

> 到这一步为止，我们已经得到了新的线速度 v，但 P 还没有更新。

---

### 🟣 Angular Velocity & Torque Integration：角速度与扭矩

对刚体/粒子的旋转自由度做积分：

1. <b>从扭矩 τ 到角速度 ω：</b>

$\frac{d\boldsymbol{\omega}}{dt} = I^{-1}\boldsymbol{\tau}$

1. <b>再对 ω 施加空气阻力 / 旋转阻尼：</b>

$\frac{d\omega}{dt} = -a\omega - b|\omega|\omega$

- <code>integrate_torques</code>：
  - 前半段：构造局部转动惯量 (I\_\\text\{local\})，变换到世界空间 (I\_\\text\{world\})，计算 (I\_\\text\{world\}\^\{-1\}\\tau)。
  - 后半段：使用你刚刚推的 ODE 解（implicit / explicit 两套）对 ω 做阻力积分。
- <code>wipe_spinresist / wipe_targetw / wipe_torque</code>：
  <p>
  和线速度那边一样，清掉本步已经用掉的阻力/目标角速度/扭矩信息。
  </p>
- <code>clamp_particle_spin / spinlimit</code>：
  <p>
  限制角速度上限。
  </p>

<quote>
到这一步结束：

- 线速度 v 和 角速度 ω 都已经更新完毕；
- 还没动 P；
- 所有临时 force/torque/阻力参数都已清空。
</quote>

---

### 🟣 Collision Prediction：碰撞预测

不立刻把 P 移动过去，而是先“试着走一步”，看看会不会撞到碰撞体，从而给 sliding / sticking 选择提供信息。

- <code>stash_current_pos</code>：缓存当前位置 P\_old。
- <code>preroll_velocity</code>：用当前 v 预测一次位移。
- <code>predetect_collisions</code>：在预测位置上检测是否与碰撞物相交（SDF、几何等）。
- <code>restore_position</code>：把 P 恢复成原始的（预测只是为了检测，不是真正移动）。
- <code>project_hit_uvs</code>：如果会撞，记录撞到碰撞体表面的 UV / 属性索引。
- <code>enable_collision_attributes1</code>：
  <p>
  将“会撞 / 不会撞”、“碰撞法线、深度”等信息写到粒子属性上。
  </p>

> 物理上，这一步是在建立 collision constraint 的候选集合。

---

### 🟣 Collision Response：滑动 / 粘附 / 反弹

根据上一步的 collision 信息，决定粒子在这一帧到底是：

- 继续飞行（反弹或穿过去）
- 在面上滑动
- 粘附在面上（sticking）

关键节点：

- <code>compute_total / update_total</code>：
  <p>
  整合所有 collision 贡献（多个 collider 时）。
  </p>
- <code>start_sliding_particles</code>：
  <p>
  确定哪些粒子从“普通运动”切换到“滑动模式”。
  </p>
- <code>switchtoslide</code>：
  <p>
  标志位切换。
  </p>
- <code>project_velocity_for_sliding</code>：
  <p>
  把 v 投影到切平面方向，去掉法线方向速度 ⇒ 只沿切线运动。
  </p>
- <code>do_sliding</code>：
  <p>
  更新滑动粒子的位置/状态。
  </p>
- <code>do_sticking</code>：
  <p>
  把粒子锁在碰撞点附近，并对子弹/布料这类情况维持粘附。
  </p>

> 这里你可以理解为：对位置积分施加一个“约束层”，决定粒子是否受碰撞约束。

---

### 🟣 Position Integration：位置积分

真正对

$\frac{d\mathbf{P}}{dt} = \mathbf{v}$

做积分（一般就是显式欧拉）：

$\mathbf{P}^{n+1} = \mathbf{P}^n + \mathbf{v}^{n+1}\Delta t$

- <code>integrate_positions (Gas Integrator)</code>
  <p>
  根据刚刚已经修改完毕的 v（包含碰撞后的调整）更新 P。
  </p>
- <code>enable_integrate_positions</code>：这个阶段的开关。

---

### 🟣 Aging & Auto Freeze：寿命和自动冻结

1. 控制粒子“活多久”；
2. 对已经几乎不动的粒子进行冻结，节省计算和保持静止效果。

- <code>age_particles1</code>：
  - <code>age += dt</code>
  - <code>if (age > life) -> dead</code>
- <code>gaslinearcombination1 / reset_ispbd</code>：
  <p>
  和 ISPBD 模式有关的重置，确保冻结/解冻状态一致。
  </p>
- <code>freeze_initial_particles</code>：
  <p>
  某些场景下初始帧即冻结。
  </p>
- <code>autofreeze POP VOP</code>：
  <p>
  如果速度、加速度都低于某阈值，标记粒子为“冻结”（velocity 归零、不再参与大部分求解）。
  </p>

---

### 🟣 Final Cleanup：结束清理

把所有已死亡或不再需要的粒子在解算结束时删掉。

- <code>kill_dead_at_end</code>：
  <p>
  对 life\<=0、被标记 dead 的粒子做最终删除。
  </p>
</content>
</page>
