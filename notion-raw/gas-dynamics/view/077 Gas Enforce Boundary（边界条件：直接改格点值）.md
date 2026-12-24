<!-- notion-backup | exported 2026-12-23T06:41:43Z | id 1e53d285472680279da0e9e2d079dfd2 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2 as of 2026-10-23T14:48:04.774Z:
<page url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-8027-9da0-e9e2d079dfd2">
<example-discussions>
<discussion id="discussion://1e53d285-4726-8027-9da0-e9e2d079dfd2/1e53d285-4726-8027-9da0-e9e2d079dfd2/2ab3d285-4726-8010-b87d-001cfba930e2" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2ab3d285-4726-802c-989b-001d784f9258" url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2?d=2ab3d28547268010b87d001cfba930e2&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-14T02:54:56.773Z">其实就是boundary condition</comment>
</discussion>
<discussion id="discussion://1e53d285-4726-8027-9da0-e9e2d079dfd2/1e53d285-4726-8027-9da0-e9e2d079dfd2/f0d3d285-4726-82b9-8792-0330f92ca4cc" comment-count="1" resolved="true" type="comment" context="page">
<comment id="1e73d285-4726-807f-8d12-001d9ea66ac5" url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2?d=f0d3d285472682b987920330f92ca4cc&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-05-02T21:01:47.864Z">Gas Enforce Boundary = “一次显式 Dirichlet/半 Dirichlet 投影 + 网格域裁剪”。<br />它先在欧拉网格层把值改到合法区间，再交给后续压力投影等全局步骤；对应的理论基础就是嵌入式有限差分与一侧投影（free‑slip）边界条件。这样既简单高效，又能与任意 Poisson 或 VOF / FLIP 求解器解耦。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver","Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2","分类":"边界与碰撞约束","名称":"Gas Enforce Boundary（边界条件：直接改格点值）","状态":"边界、粒子与代码实现"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
<callout color="gray_bg">
<b>一句话</b>：边界条件有两种落地方式。一种是<b>写进方程</b>（投影节点用 collision weights 构建矩阵），一种是<b>直接改格点上的值</b>。Gas Enforce Boundary 是后一种，它不解任何方程，只是把碰撞体里和域边界上的体素强行设成指定值。
</callout>

<callout color="red_bg">
<b>旧笔记校正</b>：旧版说本节点会“修改压力系数矩阵的边界行”，是“投影前的预处理”。文档里没有这个说法。它只改 <b>Field</b> 里的值；压力矩阵由 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention> 根据 Collision Field 和 collision weights 自己构建。两者都在实现边界条件，但分工不同，见第 2 节。
</callout>

本组锚点。相关参数页：<mention url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5">Stick on collsion（Flip）</mention>、<mention url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e">Surface Weights</mention>、<mention url="https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7">Collision Pipleline</mention>

---

# 1. 方程：固体边界上有哪几种条件

设 $\mathbf u_s$ 是固体表面的速度，$\mathbf n$ 是固体表面法线。把速度拆成相对固体的法向和切向两部分，就能把所有常见条件放在一张表里：

| 条件 | 法向 $(\mathbf u - \mathbf u_s)\cdot\mathbf n$ | 切向 | 直观效果 |
| --- | --- | --- | --- |
| <b>No-penetration / Free-slip</b> | $= 0$ | 不管 | 不穿墙，但沿墙自由滑 |
| <b>No-slip</b> | $= 0$ | $= 0$ | 贴墙的流体跟墙一起动 |
| <b>Separating（单侧）</b> | $\ge 0$ | 不管 | 能离开墙，不能钻进墙 |

几何上看：法向条件管“能不能穿”，切向条件管“粘不粘”。所有碰撞相关参数都只是在调这两个旋钮。

- <b>法向</b>：能不能穿墙。分为等于 0（不穿透）和大于等于 0（能离开、不能钻进）。
- <b>切向</b>：粘不粘。不管就是自由滑（Free-slip），归零就是粘墙（No-slip）。

### 数学上的三类边界条件（合并自原「Boundry Condition」页，已校正）

| 类型 | 规定的是什么 | 在流体求解器里的例子 |
| --- | --- | --- |
| <b>Dirichlet</b> | 场的<b>值</b>：$u = g$ | 自由面 $p = 0$；Enforce Boundary 把碰撞体素设成 Collision Value；固体上 $\mathbf u\cdot\mathbf n = \mathbf u_s\cdot\mathbf n$ 对<b>速度</b>来说也是 Dirichlet |
| <b>Neumann</b> | 场的<b>法向导数</b>：$\partial u/\partial n = g$ | 固体边界上的<b>压力</b>条件（见下一小节）；开放边界上常用的“零梯度” |
| <b>Robin（混合）</b> | 值与导数的线性组合：$\alpha u + \beta\,\partial u/\partial n = g$ | 部分滑移、半透明边界之类；Collisions 页签的 Transparency 在效果上接近，但文档没有这样表述 |

<b>两处校正</b>：原页把 Velocity Enforcement 归为 Neumann 不对，它是一个<b>不等式</b>（$\ge 0$），三类都装不下，属于“单侧约束”；原页说混合条件由 Pyro 的 Boundary Mask 实现，找不到文档依据，已删除。

<b>常见误区</b>：本节点不负责检测碰撞，也不产生作用在物体上的反作用力。反作用力由 <mention url="https://app.notion.com/p/21e3d28547268033b824c11c9673df04">Gas Feedback</mention> 负责。

### 速度条件和压力条件是同一件事的两面

速度的 $\mathbf u\cdot\mathbf n = 0$，代入压力修正 $\mathbf u^{new} = \mathbf u^* - \tfrac{\Delta t}{\rho}\nabla p$，就变成压力的 Neumann 条件：

$$
\frac{\partial p}{\partial n} = \frac{\rho}{\Delta t}\,(\mathbf u^* - \mathbf u_s)\cdot\mathbf n
$$

所以“不穿墙”可以在投影里通过压力实现，也可以在投影前后直接改速度实现。

---

# 2. 离散化：谁负责哪一条

| 机制 | 落地方式 | 实现的条件 |
| --- | --- | --- |
| 压力投影 + collision weights | 写进矩阵（Neumann） | No-penetration，<b>主力</b> |
| <b>Gas Enforce Boundary</b>（默认） | 碰撞体素直接赋值为 Collision Value（默认 0） | 碰撞体内部整个速度向量被固定：类似 No-slip 的 Dirichlet |
| <b>Gas Enforce Boundary</b>（Velocity Enforcement） | 只拦“流入”，允许“流出” | Separating 单侧条件 |
| Stick on Collision | 按比例把相对速度拉向 0 | 在 Free-slip 和 No-slip 之间连续可调 |
| Slip on Collision（黏度） | 让碰撞速度贴合流体切向速度 | 抵消黏度带来的 No-slip |
| Surface Weights | 自由面体积分数进矩阵 | 不是固体边界，而是空气侧的 $p = 0$（Dirichlet） |

<b>Enforce Boundary 具体改哪些体素</b>：文档说，紧邻碰撞体内部体素的那些体素也算碰撞，值会被强制。原因是 MAC 网格上速度存在面上，流体格和固体格之间的那个面也需要一个确定的值。

<b>Velocity Enforcement 为什么重要</b>：如果把碰撞体附近的速度全部固定，液面会被“钉”在碰撞体上，看起来粘。单侧条件只禁止钻进去，不禁止离开，文档明确说这样可以避免被追踪的表面粘在碰撞体上。旧笔记里的伪代码就是这个意思：

```txt
n   = normalize(grad φ_collision)
rel = u - u_solid
if dot(rel, n) < 0:          # 正在钻进固体
    u = u - dot(rel, n) * n  # 去掉指向内部的那部分
```

---

# 3. 参数 ↔ 方法选项

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Field</b> | 要施加边界条件的场，不限于速度 |
| <b>Collision Field</b> | 碰撞 SDF；内部体素及其相邻体素被视为碰撞 |
| <b>Collision Value</b> | 碰撞体素要设成的值（与 Field 同类型）；不给就是 0 |
| <b>Boundary Value</b> | 域边界体素要设成的值；不给就用场的默认值 |
| <b>Collision Index</b> | 体素属于哪个碰撞物体，用于逐物体算局部速度；只在 Velocity Enforcement 下用 |
| <b>Velocity Enforcement</b> | 切换到单侧条件：可以流出，不能流入 |
| <b>Velocity Type</b> | 物体速度怎么算：Rigid（刚体，不考虑形变）/ Point（点数不变，用点差或 <code>v</code>）/ Volume（看 SDF 随时间的变化） |
| <b>Use Waterline</b> | 封闭边界在水线以上改为开放边界 |

### 两类边界

- <b>侧边界</b>：场创建时就定好的域边界（FLIP Object 上的 Closed Boundaries）。本节点用 Boundary Value 维持它。
- <b>碰撞边界</b>：由 Collision Field 指定，每步随碰撞体移动。

---

# 4. 工程补丁

- <b>Velocity Type 和 FLIP Solver 碰撞页签上的同名参数是同一套选择</b>。Volume 模式不需要固定拓扑，但测不出切向速度（SDF 只记录距离，旋转的圆柱 SDF 不变），所以旋转物体的切向拖拽会丢失。
- <b>Collision Index</b>：多个碰撞物体各自有不同运动时，用索引场区分，避免用一个全局速度。
- <b>水线开放边界</b>：封闭水槽的边界在水面以上改成开放，粒子可以自然流出，边界反射也会减少。FLIP Solver 的 Use Waterline、Gas Extrapolate 和本节点都有这个选项。
- <b>不止作用于速度</b>：Field 可以是任何场。Pyro 里常用它把碰撞体内部的 density、temperature 清零，避免烟“渗”进物体（这是常见用法，不是文档原文）。
- <b>Volume Source 碰撞的情况</b>：用 Volume Source 写入的碰撞场不是真正的 DOP 物体，粒子碰撞只能用 Move Outside Collision。

---

# 5. 在 Pyro 和 FLIP 里

|  | Pyro | FLIP |
| --- | --- | --- |
| 侧边界 | 通常开放或随场自动扩展 | 水槽类常用封闭 + 水线 |
| 碰撞边界 | 速度、density、temperature 都要处理 | 主要处理速度；粒子另有 Collision Detection |
| 自由面 | 没有 | 有，所以多一个 Surface Weights 的 Dirichlet 条件 |

---

# 6. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：边界条件进矩阵的那一半
- <mention url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5">Stick on collsion（Flip）</mention>：切向旋钮
- <mention url="https://app.notion.com/p/21f3d2854726804f9aa4d46670ff9d6e">Surface Weights</mention>：自由面一侧，和固体边界无关
- <mention url="https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7">Collision Pipleline</mention>：从建碰撞场到粒子修正的完整顺序
- <mention url="https://app.notion.com/p/1e63d28547268011a4eaeb5ac7c06129">Gas Extrapolate（速度外推：沿法线的常值延拓）</mention>：外推后的速度也要再过一遍边界
- <mention url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de">Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）</mention>：黏度天然带 No-slip，Slip on Collision 用来抵消
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://1e53d285-4726-8027-9da0-e9e2d079dfd2/1e53d285-4726-8027-9da0-e9e2d079dfd2/2ab3d285-4726-8010-b87d-001cfba930e2" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2ab3d285-4726-802c-989b-001d784f9258" url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2?d=2ab3d28547268010b87d001cfba930e2&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-14T02:54:56.773Z" by-you="true">其实就是boundary condition</comment>
</discussion>
<discussion id="discussion://1e53d285-4726-8027-9da0-e9e2d079dfd2/1e53d285-4726-8027-9da0-e9e2d079dfd2/f0d3d285-4726-82b9-8792-0330f92ca4cc" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="1e73d285-4726-807f-8d12-001d9ea66ac5" url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2?d=f0d3d285472682b987920330f92ca4cc&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-05-02T21:01:47.864Z" by-you="true">Gas Enforce Boundary = “一次显式 Dirichlet/半 Dirichlet 投影 + 网格域裁剪”。<br />它先在欧拉网格层把值改到合法区间，再交给后续压力投影等全局步骤；对应的理论基础就是嵌入式有限差分与一侧投影（free‑slip）边界条件。这样既简单高效，又能与任意 Poisson 或 VOF / FLIP 求解器解耦。</comment>
</discussion>
</discussions>
