<!-- notion-backup | exported 2026-12-23T01:43:06Z | id 1df3d28547268178bf52c77b3f4af4ce -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce as of 2026-11-08T01:42:17.015Z:
<page url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce">
<page-discussions discussion-count="1" url="pageDiscussions://1df3d285-4726-8178-bf52-c77b3f4af4ce">
<example-discussions>
<discussion id="discussion://1df3d285-4726-8178-bf52-c77b3f4af4ce/1df3d285-4726-8178-bf52-c77b3f4af4ce/4123d285-4726-80f4-a971-001caab24d40" comment-count="2" resolved="false" type="comment" context="page">
<comment id="4123d285-4726-8002-99c5-001d84b9e5aa" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=4123d285472680f4a971001caab24d40&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-08T03:50:59.604Z">嗯 一个说问题 一个说解法</comment>
<comment id="4123d285-4726-8041-ade5-001d95578fe4" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=4123d285472680f4a971001caab24d40&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-08T03:51:02.419Z">方程的阶看最高阶导数 决定解的性质 适定性 还有边界条件要几个</comment>
</discussion>
<discussion id="discussion://1df3d285-4726-8178-bf52-c77b3f4af4ce/1df3d285-4726-8178-bf52-c77b3f4af4ce/f1b3d285-4726-82ed-a2bd-83596ce92418" comment-count="1" resolved="true" type="comment" context="page">
<comment id="2133d285-4726-80a2-8b70-001d8f7ce7dd" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=f1b3d285472682eda2bd83596ce92418&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-15T05:39:08.606Z">迭代的收敛性</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce","主题":"离散化·对流·时间积分","名称":"阶数与 Big-O：误差阶 vs 复杂度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
方程的阶数描述问题本身，格式的阶数描述求解方法，两者是不同的概念。

| 概念 | 描述对象 | 决定因素 | 例子 |
| --- | --- | --- | --- |
| <b>方程的阶数</b> | 物理问题 | 方程中导数的最高阶数 | N–S 方程是二阶非线性 PDE，黏性项含二阶空间导数；无论用什么方法求解，这一点都不变 |
| <b>格式的阶数</b> | 数值方法 | 截断误差随步长缩小的速度 | 同一个方程可以选一阶或二阶格式 |

## 阶数怎么算

$k$ 阶格式的误差约为 $O(h^k)$，$h$ 是网格尺寸或时间步长。步长减半，一阶误差减半，二阶误差变成 1/4，四阶误差变成 1/16。

- 时间截断误差：随 $\Delta t$ 变化，由时间积分方法决定
- 空间截断误差：随 $\Delta x$ 变化，由中心差分、迎风差分等空间离散决定
- 两种误差相互独立，分别由时间积分和空间离散负责

## 一阶和二阶的取舍

|  | 一阶格式 | 二阶格式 |
| --- | --- | --- |
| 误差 | $O(h)$ | $O(h^2)$ |
| 优点 | 鲁棒，不容易发散；数值黏性大，能抹平振荡 | 精度高，涡流、边界层、压力梯度更接近真实 |
| 缺点 | 精细涡结构、边界层、分离点被严重模糊 | 对网格质量要求高，梯度剧变处容易过冲或下冲，常需更小时间步 |
| 例子 | 一阶迎风 | 中心差分、二阶迎风、QUICK |

## 常见方法的阶数

阶数就是方法能匹配泰勒展开的项数。

| 方法 | 阶数 | 本质 |
| --- | --- | --- |
| Forward Euler | 一阶 | 截断泰勒一阶 |
| Semi-implicit Euler | 一阶 | 一阶，但更新顺序改变，保持辛结构 |
| Backward Euler | 一阶 | 隐式一阶 |
| RK2（Midpoint、Heun） | 二阶 | 用两次采样模拟泰勒二阶项 |
| RK3 / RK4 | 三阶 / 四阶 | 用加权多次采样逼近泰勒高阶项 |
| Semi-Lagrangian | 一阶 | 轨迹方程的泰勒一阶 |
| BFECC / MacCormack | 二阶 | 修正一次后达到二阶 |

节点里的取舍见 <mention url="https://app.notion.com/p/4013d285472681e29c42e25906457894">Gas Integrator（粒子的时间积分：Euler / RK / 自适应 RK）</mention>、<mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>。

## 术语约定

| 层级 | 推荐术语 | 备注 |
| --- | --- | --- |
| <b>数值方法层</b> | 截断误差（truncation error） | 来自泰勒展开截断，是方法本身的误差 |
| <b>数值方法层</b> | 舍入误差（round-off error） | 来自机器精度 |
| <b>数值方法层</b> | 收敛性、一致性、稳定性 | 属于性能与误差分析 |
| <b>数值方法层</b> | 收敛阶 / 误差阶 | 典型输出：$O(h^2)$、$O(\Delta t)$ |
| <b>数值方法层</b> | 时间离散 / 时间积分方法 | Euler、Runge–Kutta、多步法都归这层 |
| <b>数值方法层</b> | Runge–Kutta（RK n 阶） | 只是一类 ODE 时间积分方法，别和特征线法、对流格式混起来 |
| <b>数值方法层</b> | 显式 / 隐式方法 | 是时间步中的求解策略，和方程类型分开 |

## 同一个 O，两种用法

O 读作 order of，本义是「数量级 / 同阶」。上面的 $O(h^k)$ 和算法复杂度 $O(n^2)$ 用的是同一个记号，但方向相反，别混：

|  | 误差阶 $O(h^k)$ | 复杂度 $O(f(n))$ |
| --- | --- | --- |
| 变量 | 步长 h → 0 | 输入规模 n → ∞ |
| 描述 | 误差缩小得多快 | 计算量增长得多快 |
| 越大越好？ | k 越大越好 | 增长越慢越好 |

<image source="../assets/1df3d28547268178bf52c77b3f4af4ce/v2-be62f08853e749efd83733d9bbbcc7eb_1440w.png" />

| 复杂度 | 含义 | 例子 |
| --- | --- | --- |
| O(1) | 常数 | 不随输入规模增长 |
| O(log n) | 对数 | 二分查找 |
| O(n) | 线性 | 遍历数组 |
| O(n log n) | 线性对数 | 快排、归并排序 |
| O(n²) | 二次 | 双重循环 |
| O(2ⁿ) | 指数 | 递归枚举 |
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://1df3d285-4726-8178-bf52-c77b3f4af4ce/1df3d285-4726-8178-bf52-c77b3f4af4ce/4123d285-4726-80f4-a971-001caab24d40" comment-count="3" total-comment-count="3" resolved="false" type="comment" context="page">
<comment id="4123d285-4726-8002-99c5-001d84b9e5aa" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=4123d285472680f4a971001caab24d40&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-08T03:50:59.604Z" by-you="true">嗯 一个说问题 一个说解法</comment>
<comment id="4123d285-4726-8041-ade5-001d95578fe4" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=4123d285472680f4a971001caab24d40&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-08T03:51:02.419Z" by-you="true">方程的阶看最高阶导数 决定解的性质 适定性 还有边界条件要几个</comment>
<comment id="4123d285-4726-80e1-83cd-001d76b57867" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=4123d285472680f4a971001caab24d40&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-08T03:51:08.852Z" by-you="true">格式的阶是泰勒展开出来的截断误差 h 的指数 说的是离散近似有多准 收敛有多快</comment>
</discussion>
<discussion id="discussion://1df3d285-4726-8178-bf52-c77b3f4af4ce/1df3d285-4726-8178-bf52-c77b3f4af4ce/f1b3d285-4726-82ed-a2bd-83596ce92418" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="2133d285-4726-80a2-8b70-001d8f7ce7dd" url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce?d=f1b3d285472682eda2bd83596ce92418&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-15T05:39:08.606Z" by-you="true">迭代的收敛性</comment>
</discussion>
</discussions>
