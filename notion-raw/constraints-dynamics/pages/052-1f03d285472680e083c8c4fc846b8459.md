<!-- notion-backup | exported 2026-12-22T21:59:00Z | id 1f03d285472680e083c8c4fc846b8459 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f03d285472680e083c8c4fc846b8459 as of 2026-11-10T04:21:23.214Z:
<page url="https://app.notion.com/p/1f03d285472680e083c8c4fc846b8459">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1f03d285472680e083c8c4fc846b8459","主题分组":"Vellum约束","分类":"粒子","名称":"Stick-on-Collision / Sliding（Vellum）","求解器":"Vellum","约束层级":"位置"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
相关：FLIP 求解器里同名但不同机制的 <mention url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5">Stick on collsion（Flip）</mention>

下面把整段 VEX 逐行拆解，并说明它在粒子“滑动-贴附”逻辑中的作用。代码假定在 <b>POP Wrangle</b> 中运行，驱动的是 Stick-on-Collision / Sliding 那类行为。

---

## 1. 属性原型（prototype）

```c
int    @sliding = 0;   // 0 = 未粘附  1 = 正在滑动  2 = 本帧刚脱离
string @pospath = "";  // 记录被粘附目标的 SOP/DOP 路径
int    @posprim = -1;  // 目标几何的 primitive 编号
vector @posuv  = 0;    // 该 primitive 上的 (u,v) 参数

```

- 这些都是 <b>持久化的 per-particle 属性</b>；Solver 每帧都会检查它们来决定是否继续投影到表面。

---

## 2. 取出当前“锚点”信息

```c
string oppath = @pospath;
vector spos = primuv(oppath, "P", @posprim, @posuv); // 目标点位置
vector snml = primuv(oppath, "N", @posprim, @posuv); // 目标点法线
spos = ptransform(oppath, "space:current", spos);    // 转到当前空间
snml = ntransform(oppath, "space:current", snml);

```

- 假设粒子上一帧已经附着在 <code>oppath</code> 对应的几何体上；
- 先在 <b>几何本地空间</b> 通过 <code>primuv()</code> 取得 P/N，再用 <code>ptransform/ntransform</code> 把它们转换到当前 (POP) 空间（通常是 <b>world</b>）。

---

## 3. <b>是否正在“脱离”表面？</b>

```c
if (dot(snml, @v) > 0 &&
    dot(snml, @v) / length(@v) > 0.01)
```

- <code>dot(snml, @v) > 0</code> 说明粒子速度朝<b>法线正向</b>（冲出表面）。
- 二条件除以 <code>length(@v)</code> 得到 <b>法向速度分量 / 总速度</b>，阈值 0.01 ≈ 0.57°，避免数值噪声误判。
- 满足条件 ⇒ 粒子不再受贴附约束，本帧把 <code>@sliding</code> 设 2（刚刚释放，阻止 POP 碰撞在同一帧又重新贴回）。

```c
@sliding = 2;
@pospath = "";
@posprim = -1;
v@posuv  = 0;
return;

```

---

## 4. 重新投影到曲面（持续滑动）

若仍应贴在表面，需要把新位置投回到几何上，且沿切线方向滑动。

### 4-1. 备份基础数据

```c
vector iray, pos;
float  iu, iv;
iray  = -snml;                 // 初始射线方向 = 法线负向
float distancemoved = distance(@P, spos);
if (distancemoved < 1e-5)      // 几乎未移动 → 无需回投
    return;

```

### 4-2. 构造搜索射线

```c
iray *= 2 * distancemoved;     // 放大到 2× 已移动距离
vector istart = @P - iray;     // 把起点移到粒子位置的“背后”
iray *= 2;                     // 射线长度再翻倍 (≈ 4×dist)

```

- 这样可在曲面曲率较大时仍能击中目标；
- 为什么用 <code>@P - iray</code>？→ 起点在粒子前方，射线朝向曲面，避免硬碰到背面。

### 4-3. 把射线变换进目标几何空间

```c
istart = ptransform(oppath, istart);
iray   = vtransform(oppath, iray);

```

> intersect() 必须在 几何本地空间 调用，否则命中测试会错位。

### 4-4. 相交测试

```c
iprim = intersect(oppath, istart, iray, pos, iu, iv);

```

- 命中 (<code>iprim >= 0</code>) ⇒ 把 <code>pos, iu, iv</code> 作为新的贴附点。
- 未命中 ⇒ 彻底 “松手” (<code>@sliding = 0</code> …)。

### 4-5. 写回更新

```c
@posprim = iprim;          // 新 primitive
@posuv   = set(iu, iv, 0); // 新 UV
@P       = primuv(oppath, "P", iprim, @posuv);
@P       = ptransform(oppath, "space:current", @P);

```

- 实际位置强行吸回曲面；
- POP Solver 之后的节点再根据 <code>@sliding</code> 决定下一帧逻辑：
  - <code>0</code> = 普通粒子；
  - <code>1</code> = 继续滑动；
  - <code>2</code> = 本帧已脱离，下一帧自动降为 0。

---

## 5. 行为一览

<table>
<tr>
<td>
<code>@sliding</code>
</td>
<td>
含义
</td>
<td>
本段代码逻辑
</td>
</tr>
<tr>
<td>
<b>0</b>
</td>
<td>
未附着
</td>
<td>
代码不会运行（由外部逻辑跳过）
</td>
</tr>
<tr>
<td>
<b>1</b>
</td>
<td>
已附着并滑动
</td>
<td>
∙ 检查是否脱离∙ 重新投影到曲面
</td>
</tr>
<tr>
<td>
<b>2</b>
</td>
<td>
刚脱离
</td>
<td>
仅在当前帧置 2，阻止同帧再次附着，然后会变 0
</td>
</tr>
</table>

---

### 核心要点

1. <b>世界-几何空间转换</b>：<code>primuv</code> 从几何空间取数据 → 转到当前空间计算 → 交测试再转回几何空间。
2. <b>脱离判定</b>：用 <code>dot(N, V)</code> 的正值 + 最小角阈值防噪声；一旦脱离立即清空锚点数据。
3. <b>曲面再投影</b>：向法线反方向射线搜索，确保滑动贴紧曲面；搜索长度根据本帧位移做自适应放大，以适应曲率。
4. <b>状态机简洁</b>：利用 <code>@sliding</code> 3 种整数状态让 POP Solver 其它节点可快速判定该粒子的碰撞/摩擦处理分支。

这样整段 VEX 就完整实现了 <b>Stick-and-Slide</b> 的“保持附着、检测脱离、沿面投影”三步流程。
</content>
</page>
