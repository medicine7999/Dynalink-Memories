<!-- notion-backup | exported 2026-12-23T06:37:41Z | id 4013d285472681e29c42e25906457894 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681e29c42e25906457894 as of 2026-11-03T16:23:24.933Z:
<page url="https://app.notion.com/p/4013d285472681e29c42e25906457894">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Dynamics"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681e29c42e25906457894","分类":"速度与力场","名称":"Gas Integrator（粒子的时间积分：Euler / RK / 自适应 RK）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<callout color="gray_bg">
<b>一句话</b>：把粒子上累积的 <code>force</code> 变成加速度，再积分出新的速度和位置。它是 SPH 粒子流体（Particle Fluid Solver）的时间积分器，不属于 FLIP 或 Pyro 的主流程。
</callout>

---

# 1. 方程

每个粒子是一个常微分方程组：

$$
\frac{d\mathbf x}{dt} = \mathbf v, \qquad \frac{d\mathbf v}{dt} = \mathbf a = \frac{\mathbf F}{s}
$$

$s$ 就是 <b>Scale Forces By</b> 指定的量。粒子流体里通常用密度，此时 $\mathbf F$ 实际上是“单位体积的力”。

和网格方法不同，这里没有压力投影。粒子之间的不可压缩性靠输入的力（SPH 压力项等）来近似，所以时间步长对稳定性的影响比 FLIP 大得多。

---

# 2. 离散化：Simulation Method

| 方法 | 阶数 | 每步采样次数 | 特点 |
| --- | --- | --- | --- |
| <b>Euler</b> | 1 | 1 | 最快，但可能需要很小的子步才能稳定 |
| <b>Midpoint</b> | 2 | 2 | 先走半步取中点的导数，再走整步；等价于一种 RK2 |
| <b>Runge-Kutta</b> | 4 | 4 | 标准 RK4，更慢也更稳定 |
| <b>Runge-Kutta-Fehlberg</b> | 4 + 5 | 6 | 同时算 4 阶和 5 阶，差值当误差估计，自适应决定子步长 |
| <b>Runge-Kutta 2(1)</b> | 2 + 1 | 2 | 廉价的自适应版本 |
| <b>Runge-Kutta 3(2)</b> | 3 + 2 | 3 | 精度和成本的折中 |

### 嵌入式 RK：自己给自己打分

$p(q)$ 的写法意思是：用 $p$ 阶公式推进，同时顺手用 $q$ 阶公式再算一次，两者之差就是误差估计。

$$
\text{err} \approx \left| \mathbf x^{(p)} - \mathbf x^{(q)} \right|
$$

误差大于 Error Tolerance 就缩短子步重算，误差很小就放大下一个子步。这样在力剧烈变化的地方自动加密，平缓的地方大步跨过。

阶数的含义、时间和空间截断误差的区别见 <mention url="https://app.notion.com/p/1df3d28547268178bf52c77b3f4af4ce">阶数与 Big-O：误差阶 vs 复杂度</mention>。

---

# 3. 参数 ↔ 方法选项

| 参数 | 对应的数值方法选项 |
| --- | --- |
| <b>Geometry / Point Group</b> | 要积分的粒子 |
| <b>Simulation Method</b> | 时间积分方法，见上表 |
| <b>Advection Method</b> | 位置怎么更新：Standard 直接用自身速度；XSPH 用自身速度和邻居平均速度的混合 |
| <b>XSPH Constant</b> | XSPH 的混合比例，0 表示完全不看邻居 |
| <b>Error Tolerance</b> | 仅自适应方法：允许的误差，越大子步越少但越不稳定 |
| <b>Substep Repetition Tolerance</b> | 仅自适应方法：新推荐子步比上一步短到什么程度才重算这一步 |
| <b>Minimum / Maximum Substep</b> | 仅自适应方法：推荐子步长的上下限 |
| <b>Scale Forces By</b> | 力除以什么得到加速度，粒子流体通常用密度 |
| <b>Apply Forces Incrementally</b> | 各输入的力逐个施加，还是先累加成一个力再一次施加 |
| <b>Integrate Velocity</b> | 只在 Euler 模式下有效 |
| <b>Integrate Orientation</b> | 是否也用 torque 更新朝向和角速度 |
| <b>Enable Collision Detection</b> | 与刚体的碰撞检测和响应 |
| <b>Move Out of SDF Colliders</b> | 碰到 SDF 时直接推出去而不反弹，碰撞体重叠时更稳 |
| <b>Enable Collision Feedback</b> | 给碰撞物体加反馈，实现双向交互 |
| <b>Default Particle Size / Use PScale for SDF / PScale Is Radius</b> | 粒子当作有限大小的球来检测碰撞 |

---

# 4. 工程补丁

- <b>XSPH 是一种速度平滑</b>：位置更新用的速度向邻居平均值拉近一点，能抑制粒子之间的穿插和噪声，思路和 FLIP 的velocitysmooth插值相近。
- <b>自适应方法要配 Gas Substep</b>：积分器只负责“推荐”下一个子步长，真正切子步的是 Gas Substep。单独用会没有效果。
- <b>子步重算的门槛</b>：Substep Repetition Tolerance 设成 0.75 时，只有新推荐子步短于上一步的 0.75 倍才重算，避免为了一点点误差反复回滚。
- <b>为什么流体里很少用 RKF45</b>：每步要采样 6 次力场，粒子多的时候代价很高；RK 3(2) 通常是更划算的折中（这是一般经验，不是文档原文）。

---

# 5. 和 FLIP / Pyro 的关系

|  | Gas Integrator（SPH） | FLIP / Pyro |
| --- | --- | --- |
| 不可压缩 | 靠粒子间的力近似 | 靠压力投影精确保证 |
| 时间积分的位置 | 积分粒子的力 → 速度 → 位置 | 网格上算速度；粒子位置在 FLIP 里沿速度场平流 |
| 对步长的敏感度 | 高，常需要很多子步 | 低，几个子步通常够 |

FLIP Solver 文档里也提到这一点：FLIP 每帧只需要很少的时间步，而 SPH 往往需要 7 到 20 步甚至更多才能稳定。

相关页面：

- <mention url="https://app.notion.com/p/4013d285472681e09f0ee1a038916ab0">Gas Advect Field</mention>：网格侧的“时间积分”是回溯路径，Trace Method 也有同样的阶数取舍
- <mention url="https://app.notion.com/p/1e53d285472681a8817ff7970f010c4b">Gas External Force</mention>：给速度场加力的网格版

---

# 6. 术语约定

| 层级 | 推荐术语 | 常用说法 | 用法规则 |
| --- | --- | --- | --- |
| <b>工程实现层</b> | <b>Gas Integrator（粒子）、Gas Advect Field 的 Trace Method（网格）</b> | Gas Advect 节点里的积分方式 | 写笔记时注明：<b>这是 UI 里对上述数值方法的一种封装</b>，不要给它创造新名字。 |
</content>
</page>
