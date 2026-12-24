<!-- notion-backup | exported 2026-12-23T01:41:08Z | id 4013d28547268164b97fe57a084df23d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d28547268164b97fe57a084df23d as of 2026-10-31T21:26:05.340Z:
<page url="https://app.notion.com/p/4013d28547268164b97fe57a084df23d">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d28547268164b97fe57a084df23d","分类":"方法论","名称":"Albert Chern "}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Albert Chern 在计算机图形学和几何计算领域推崇并践行的 离散几何处理 。

直接抛弃连续方程描述再离散化的思路，直接从离散结构出发。

做法通常是先连续，后离散——先用偏微分方程（PDE）描述物理或几何现象，然后在数值求解时对其进行离散化（比如用有限元、有限差分）。

但 Albert Chern 相反，直接从离散的结构（如网格、图、外微分形式）出发，建立一套自洽的几何理论。

这种视角有几个优势：

### 1. 结构保存（Structure-Preserving）

在连续世界里成立的定理（比如能量守恒、环量守恒、Stokes 定理），在传统离散化后往往会引入数值耗散或几何畸变。而直接从离散出发，可以在最基础的拓扑结构（如 Simplicial Complex，单纯复形）上重新定义微分算子。

- <b>结果：</b> 比如在流体模拟中，直接在离散格子上保证涡量（Vorticity）守恒，从而能用极低的网格分辨率模拟出传统方法需要海量网格才能捕捉到的细腻涡流。

### 2. 离散外微积分（DEC, Discrete Exterior Calculus）

这是他理论体系的重要基石。连续空间中的梯度（$\nabla$）、散度（$\nabla \cdot$）和旋度（$\nabla \times$），在离散空间中被统一为流向点、线、面、体上的微分形式（Differential Forms）。

- 这种视角下，拉普拉斯算子（Laplacian）不是对连续二阶导数的粗暴近似，而是通过外微分算子 $d$ 及其对偶算子 $\star$（Hodge Star）在离散网格上天然构建出来的矩阵。这使得算子本身天然具备了流形的拓扑特性。

### 3. 流体与波函数的对偶（Clebsch Wave Function）

他在流体模拟（特别是烟雾、涡旋、超流体）中的代表作（如 <i>Schrödinger's Smoke</i>），就是将流体力学中的标量场和速度场，直接映射到复数域的波函数上。这种转化不是在连续 PDE 层面生搬硬套，而是利用离散几何的对偶性，把复杂的流体拓扑变化（如涡线的断裂与重组）变成了离散波动方程的天然属性，既优雅又高效。

这种“原生离散”的思维不仅在学术上极其漂亮，在工业界（尤其是流体解算器、布料仿真、几何处理软件的底层开发）也带来了革命性的改变，因为它从根本上规避了传统数值分析中许多因为“逼近”而产生的计算伪影。
</content>
</page>
