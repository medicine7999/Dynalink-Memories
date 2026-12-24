<!-- notion-backup | exported 2026-12-23T11:40:04Z | id 1e53d2854726800fa120c0afd7afc66a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a as of 2026-11-11T04:22:32.538Z:
<page url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-800f-a120-c0afd7afc66a">
<example-discussions>
<discussion id="discussion://1e53d285-4726-800f-a120-c0afd7afc66a/1e53d285-4726-800f-a120-c0afd7afc66a/b683d285-4726-8395-b747-03c60b42a651" comment-count="2" resolved="false" type="comment" context="page">
<comment id="4033d285-4726-8027-97d9-001d4f055875" url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a?d=b683d28547268395b74703c60b42a651&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T10:35:55.013Z"><b>PCG 是外层，AMG 是里面的预条件子。</b>每做一次 PCG 迭代，就调用<b>一次</b> AMG V-cycle（通常就 1 次，不迭代到收敛）。</comment>
<comment id="4153d285-4726-8005-ae7b-001d7de77cad" url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a?d=b683d28547268395b74703c60b42a651&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-11T07:47:56.355Z"><br />gas non divergence mutigrid是可以进入到GPU运行的</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver","Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a","分类":"压力投影去散度","名称":"Gas Project Non Divergent Multigrid","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
<callout color="gray_bg">
<callout color="gray_bg">
┌─ PCG 外层迭代 (k = 0,1,2,...)  ← 全局"单心智"，每轮 2 次 all-reduce<br />│<br />│    ├─ \[1\] SpMV:  q = A·p        ← 7 点模板扫描（你熟悉的那个）<br />│    ├─ \[2\] all-reduce #1 → α<br />│    ├─ \[3\] 更新 x, r<br />│    ├─ \[4\] 预条件: z = M⁻¹·r  ←──── 就是一次 AMG V-cycle（★重点）<br />│    │        │<br />│    │        └─ AMG V-cycle 递归<br />│    │             ├─ 前磨光 ν₁ 次   ← 细层 7 点模板<br />│    │             ├─ 残差 + 限制    ← 模板归约，细→粗<br />│    │             ├─ 递归到粗层     ← 模板变宽、点变少<br />│    │             ├─ 延拓修正       ← 粗→细插值<br />│    │             └─ 后磨光 ν₂ 次   ← 细层 7 点模板<br />│    ├─ \[5\] all-reduce #2 → β<br />│    └─ \[6\] 更新搜索方向 p
</callout>

压力泊松方程最难的地方是“信息一次只传一格”。多重网格的办法是到粗网格上去，一步跨很远。这个节点把多重网格<b>直接当求解器</b>用；FLIP 的 AMGPCG 则把它<b>当 PCG 的预处理子</b>用。同一个工具，两种用法。
</callout>

---

# 1. 方程

和 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention> 解的是同一个压力泊松方程：

$$
\nabla^2 p = \frac{\rho}{\Delta t}\,\nabla\cdot\mathbf u^* \quad\Longrightarrow\quad A\,p = b
$$

$A$ 是离散拉普拉斯（五点 / 七点差分），见 <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>。

### 为什么难：信息一次只能传一格

一次局部更新 = 信息从我这格传到邻居那格 = <b>传播 1 格</b>。要横穿 $n$ 格就需要 $O(n)$ 次迭代。<b>这是硬下限，无法优化，只能绕开。</b>泊松方程是椭圆型的：任何一格的压力都受全域影响，所以这个下限躲不掉。

所有加速方案本质上都在做同一件事：

| 方案 | 怎么让信息传更远 |
| --- | --- |
| <b>CG</b> | 多项式外推，$k$ 步的 Krylov 空间 → 一次传 $k$ 格 |
| <b>多重网格</b> | 换粗网格，粗网格上一格 = 细网格 $2^{d}$ 格 |

---

# 2. 离散化与求解

### 2.1 V-cycle

主要思想：在不同分辨率的网格上交替做三件事，平滑误差、把残差传到粗网格、把校正值传回细网格。

<image source="../assets/1e53d2854726800fa120c0afd7afc66a/屏幕截图_2025-11-18_030454.png" />

1. <b>下降阶段（Restrict 限制）</b>
   - <b>Gauss-Seidel 平滑</b>：在细网格上消除高频误差。
   - <b>计算残差</b>：$r = F - f(\Phi)$。
   - <b>Restrict（下采样）</b>：把残差投到更粗的网格上。
2. <b>最粗层</b>：在最粗网格上直接求解误差方程。
3. <b>上升阶段（Interpolate 插值与修正）</b>
   - <b>Interpolate（延长）</b>：把粗网格上的修正量插值放大回上一层。
   - <b>Correct</b>：叠加到当前解上，$\Phi \leftarrow \Phi + e$。
   - <b>后平滑</b>：再做一次 Gauss-Seidel，消除插值引入的新高频噪声。

<b>为什么要分层</b>：平滑器（Gauss-Seidel）只擅长消除和网格尺度相当的高频误差，低频误差在细网格上消得极慢。但同一个低频误差到了粗网格上就变成了高频，又能被很快消掉。每一层只负责自己尺度的那一段频率。

### 2.2 两种用法：当求解器 vs 当预处理子

|  | 多重网格当求解器 | 多重网格当预处理子（AMGPCG） |
| --- | --- | --- |
| 迭代主体 | 一次迭代 = 一个 V-cycle | 一次迭代 = 一步 CG，V-cycle 只用来算 $M^{-1}r$ |
| Houdini 里 | <b>本节点</b>（Pyro 用） | FLIP Solver 的 Use Multigrid Preconditioner |
| 网格变粗方式 | 几何多重网格（GMG）：规则网格每 2 格并 1 格 | 代数多重网格（AMG）：只看矩阵 $A$ 里谁和谁强耦合 |
| 边界 | 不支持碰撞和自由面 | 支持 |

<b>预处理子是什么</b>：矩阵 $A$ 条件数很大时，CG 要迭代很多步。找一个容易求逆的近似矩阵 $M \approx A$，改解

$$
M^{-1}A\,x = M^{-1}b
$$

$M$ 选得好，$M^{-1}A$ 就很接近单位矩阵 $I$，原本几千步的迭代几步到几十步就收敛。AMGPCG 里的 AMG 就是这个 $M$。

### 2.3 为什么本节点不支持碰撞和自由面

文档只说“不支持，但快得多”，没说原因。一种解释（我的推断）：

几何多重网格靠规则的 2:1 粗化。碰撞体和液面会把格子切成“半固体半流体”，粗化后一个粗格可能一半在固体里，粗网格上的方程就不再代表细网格的问题。AMG 不看几何，只从矩阵 $A$ 的非零结构里找耦合关系，所以能处理任意形状的边界；代价是矩阵结构一变就得重建层级（见第 4 节群友的讨论）。

---

# 3. 参数 ↔ 方法选项

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Velocity Field</b> | 要去散的速度场 |
| <b>Stencil Field</b> | 只在值 > 0.5 的体素上计算；不给就全域计算 |
| <b>Goal Divergence Field</b> | 目标散度（默认 0）；按体素面积缩放，与分辨率无关 |
| <b>Pressure Field</b> | 输出的压力 |
| <b>Relative Tolerance</b> | 误差降到初始误差的这个比例就停 |
| <b>Absolute Tolerance</b> | 场本来就接近无散时相对误差很难达到，用绝对误差兜底 |
| <b>Min / Max Iterations</b> | 多重网格迭代（V-cycle）次数的上下限 |
| <b>Use Full Multigrid for First Iteration</b> | 第一次迭代用完整多重网格循环（比 V-cycle 更准也更贵），之后用 V-cycle |
| <b>Use Staggered Pressure Samples for Center-Sampled Velocity</b> | 中心采样速度时，把压力放在格子角点上解，投影更准 |
| <b>Use OpenCL</b> | 用 GPU 做投影；驱动没配好或显存不够会失败 |
| <b>Treat Internal Faces as Closed</b> | 分片（Slice）计算时内部切面当封闭还是开放边界 |

---

# 4. 工程补丁

- <b>碰撞的绕法</b>：文档给的办法是把碰撞体内的速度显式清零，然后<b>重复投影</b>。每次投影后再清零一次，来回几轮逼近“不穿墙”。清零这一步正是 <mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention> 的默认行为。
- <b>Full Multigrid 起步</b>：第一次从粗到细完整走一遍，给出很好的初值，后面 V-cycle 收敛更快。
- <b>中心采样的错位压力</b>：中心采样速度配中心压力会出现棋盘格式的伪模态，能骗过散度检查。把压力放到角点上可以避开，思路和 Gas Filter Hourglass Modes 处理的是同一个问题。
- <b>分片的内部面</b>：封闭能防止烟在切面处丢失，但会在切面上形成“涡墙”。
- <b>AMG 怕拓扑变化</b>（原 AMGPCG 页的群友讨论）：
  1. 接触区域想自动细化（AMR），只在碰撞处加节点。
  2. 但 AMG 的粗化层级和限制 / 插值矩阵是从原矩阵结构算出来的，节点一变就<b>失效</b>。
  3. 重建预处理子很贵，可能抵消细化省下的时间。
  4. 结论：不如在几套预制的固定拓扑网格之间切换。

### PCG 在硬件上怎么并行

流体引擎能在极短时间内算出千万级网格的压力，靠的是 PCG 天生适合并行。直接法（高斯消元）是严格串行的。

- <b>稀疏矩阵乘向量（SpMV）</b>：CG 内层最耗时的一步 $q = A p$，就是离散拉普拉斯。每格只读邻居<b>上一刻</b>的值，格子之间没有依赖，GPU 可以每格一个线程同时算。
- <b>点积与规约（Reduction）</b>：算 $\alpha$、$\beta$ 要对全场求和。各线程先算乘法，再两两相加、四四相加，像锦标赛晋级一样 $\log N$ 步聚合成一个标量。
- <b>预处理子是并行的噩梦</b>：经典的 MIC（修正不完全 Cholesky）里，当前格依赖左边和下边格子的<b>最新</b>结果，只能串行。<mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention> 页提到的 MIC 单线程问题就是这个。
- <b>红黑着色</b>：像棋盘一样把格子分红黑两色，红格的邻居全是黑格。先并行算所有红格，再并行算所有黑格，绕开串行依赖。

---

# 5. 在 Pyro 和 FLIP 里

|  | Pyro | FLIP |
| --- | --- | --- |
| 投影节点 | 本节点（几何多重网格当求解器） | Variational / Adaptive |
| 多重网格的位置 | 求解器本身 | Use Multigrid Preconditioner：AMG 当 PCG 的预处理子 |
| 为什么 | 规则网格、没有自由面，用最快的 | 有自由面和复杂碰撞，必须用能处理任意边界的方法 |
| 限制 | 碰撞要靠清零 + 重复投影 | 多重网格预处理子不支持 Air Incompressibility 和分布式计算 |

---

# 6. 相关页面

- <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>：同一个方程；Preconditioner 参数；兄弟节点对比
- <mention url="https://app.notion.com/p/4013d285472681c09371f561cd9d87b1">拉普拉斯算子（连续 / 图拉普拉斯 / 黑塞迹）</mention>：$A$ 就是离散拉普拉斯
- <mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention>：碰撞清零那一步
- <mention url="https://app.notion.com/p/2143d285472680ea82e4dc3459d515de">Gas Viscosity & Gas Diffuse（扩散方程：隐式 vs 显式）</mention>：黏度的隐式解也是同结构的线性系统
- <mention url="https://app.notion.com/p/4013d2854726815a9334c4ca0a8e6bcf">GPU求解nanovdb</mention>：GPU 求解
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-800f-a120-c0afd7afc66a/1e53d285-4726-800f-a120-c0afd7afc66a/b683d285-4726-8395-b747-03c60b42a651" comment-count="2" total-comment-count="2" resolved="false" type="comment" context="page">
<comment id="4033d285-4726-8027-97d9-001d4f055875" url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a?d=b683d28547268395b74703c60b42a651&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T10:35:55.013Z" by-you="true"><b>PCG 是外层，AMG 是里面的预条件子。</b>每做一次 PCG 迭代，就调用<b>一次</b> AMG V-cycle（通常就 1 次，不迭代到收敛）。</comment>
<comment id="4153d285-4726-8005-ae7b-001d7de77cad" url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a?d=b683d28547268395b74703c60b42a651&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-11T07:47:56.355Z" by-you="true"><br />gas non divergence mutigrid是可以进入到GPU运行的</comment>
</discussion>
</discussions>
