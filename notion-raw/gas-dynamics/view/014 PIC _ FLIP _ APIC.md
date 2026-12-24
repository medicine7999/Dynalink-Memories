<!-- notion-backup | exported 2026-12-23T06:42:06Z | id 4013d285472681468e62f3bb6ad4a9d5 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5 as of 2026-10-28T06:10:16.333Z:
<page url="https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681468e62f3bb6ad4a9d5","分类":"Solver Pipeline（主流程）","名称":"PIC / FLIP / APIC","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 1. 一圈往返丢了什么

每个子步：粒子 → 网格（P2G）→ 网格上解压力 → 网格 → 粒子（G2P）。

网格一个格子只能存一个速度。同一个格子附近的粒子如果速度各不相同，这些差异在网格上是表示不出来的。三种方法的区别，就是怎么对待这部分"网格装不下的差异"。

## 2. P2G：粒子把速度交给网格

- PIC、FLIP：一样。每个粒子只交出一个速度 $\mathbf{v}_p$，按核函数权重 splat 到周围格点，格点值是这些粒子速度的加权平均。
- APIC：粒子交出的是一个局部线性速度场 $\mathbf{v}_p + C_p(\mathbf{x}_i - \mathbf{x}_p)$。离粒子不同位置的格点收到不同的值，所以粒子周围的旋转、剪切能完整传到网格上。

## 3. 网格上：压力投影

P2G 得到的网格速度 $\mathbf{u}_{old}$ 先加上外力（重力、浮力等）得到 $\mathbf{u}^*$，再解压力，把速度场修正成无散度（不可压缩）

它产出 $\mathbf{u}_{new}$，G2P 的两个候选都靠它：$\Delta\mathbf{u} = \mathbf{u}_{new} - \mathbf{u}_{old}$ 里就包含了外力和压力修正。FLIP 加的正是这一份，PIC 读的是投影后的结果。

详细推导和 Houdini 节点见 <mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>。

## 4. G2P：粒子从网格取回速度

网格解完压力后，粒子要更新自己，有两个候选：

- FLIP 候选：$\mathbf{v}_p + \Delta\mathbf{u}$。在自己原来的速度上，加网格这一步的变化量 $\Delta\mathbf{u} = \mathbf{u}_{new} - \mathbf{u}_{old}$。网格装不下的那部分差异原样保留。
- PIC 候选：$\mathbf{u}_{new}(\mathbf{x}_p)$。直接取网格插值回来的新速度，网格装不下的差异被丢掉。

<b>Velocity Smoothing 就是这两个候选之间的线性插值系数 </b><b>$s$</b><b>，发生在 G2P，不在 P2G。</b>

$$
\mathbf{v}_p^{n+1} = (1-s)\,(\mathbf{v}_p + \Delta\mathbf{u}) + s\,\mathbf{u}_{new}(\mathbf{x}_p)
$$

$s=0$ 纯 FLIP，$s=1$ 纯 PIC。

### 为什么 PIC 会平滑

SideFX 文档的说法：粒子可以用速度的变化量更新自己，也可以直接用新速度；后者会让粒子和邻居共享更多速度，所以变平滑。

原因很直接：新速度是从周围格点插值来的，同一块区域的粒子读的是同一组格点，读回来的值自然趋同。等于每走一圈就做一次局部平均。

- PIC：每圈都平均 → 平滑，但能量一直被抹掉，清水像泥浆。
- FLIP：几乎不平均 → 细节保住，但这些差异从没被网格校正过，会积累成噪声：同一个 cell 内相邻粒子的速度方向和大小可能差很多（文献里叫 ringing instability），视觉上是噪点，表面容易不正常地碎裂和飞溅。

工程解法：只混入极少量 PIC（$s \approx 0.03\text{～}0.05$），用很小的能量损失换掉粒子间的速度噪声，得到平滑连贯的表面。

## 5. APIC：多存的是速度梯度，不是涡度

<b>APIC 粒子多存的是完整的速度梯度</b> $C_p \approx \nabla\mathbf{u}$<b>（3×3 矩阵），不是涡度。</b>

速度梯度拆成两半：

$$
\nabla\mathbf{u} = \underbrace{\tfrac12(\nabla\mathbf{u} + \nabla\mathbf{u}^T)}_{\text{对称：拉伸、剪切}} + \underbrace{\tfrac12(\nabla\mathbf{u} - \nabla\mathbf{u}^T)}_{\text{反对称：旋转，即涡度}}
$$

涡度只是其中的反对称那一半。"APIC 保涡"是存了完整梯度带来的结果，不是它存的东西。

几何上看：普通粒子是一个点，只带一个速度值；APIC 粒子是一个带局部线性场的点，知道自己周围一小块在怎么转、怎么拉。

- P2G：用这个线性场给周围格点分配速度（第 2 节）。
- G2P：直接读网格速度（和 PIC 一样），同时重新算 $C_p$：$B_p = \sum_i w_{ip}\,\mathbf{v}_i(\mathbf{x}_i - \mathbf{x}_p)^T$，$C_p = B_p D_p^{-1}$。这是加权外积，不是差分。

结果：PIC 每圈丢掉的旋转和剪切，APIC 装进了 $C_p$ 里带走，所以不用靠 FLIP 那样保留未校正的差异，也就没有 FLIP 的噪声。但比线性更高阶的细节仍然会丢，所以 APIC 仍比 FLIP 稍耗散。

## 6. Houdini 对应

FLIP Solver → Velocity Transfer：

- Splashy = FLIP。Velocity Smoothing 就是上面的 $s$，混入少量 PIC 来压噪声。
- Swirly = APIC，不需要 Velocity Smoothing。
</content>
</page>
