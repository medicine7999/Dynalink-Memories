<!-- notion-backup | exported 2026-12-23T01:39:00Z | id 2983d285472680d78390dceef26ee991 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2983d285472680d78390dceef26ee991 as of 2026-11-03T16:23:22.431Z:
<page url="https://app.notion.com/p/2983d285472680d78390dceef26ee991">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" name="Numerical Analysis"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2983d285472680d78390dceef26ee991","主题":"PDE·算子·约束","名称":"Navier–Stokes 方程：推导与 PDE 分类"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
流动的本质是物质随速度场迁移，以及压力场对动量的约束，两者叠加。这种认识先来自对现象的观察，再用语言表达，最后用公理和符号验证。

不可压缩 Navier–Stokes 方程可以写成：

$$
\begin{cases}
\rho \left(\dfrac{\partial \mathbf{u}}{\partial t} + \mathbf{u}\cdot\nabla \mathbf{u}\right) = -\nabla p + \mu \Delta \mathbf{u} + \mathbf{f} \\
\nabla \cdot \mathbf{u} = 0
\end{cases}
$$

## 按物理项分类

<table>
<tr>
<td>
方程项
</td>
<td>
作用
</td>
<td>
PDE 类型
</td>
<td>
含义
</td>
</tr>
<tr>
<td>
$\mathbf{u}\cdot\nabla \mathbf{u}$
</td>
<td>
<b>对流项（advection）</b>
</td>
<td>
<b>双曲型 (hyperbolic)</b>
</td>
<td>
像波表示速度场自身的传播，信息沿流线以有限速度传播
</td>
</tr>
<tr>
<td>
$\mu \Delta \mathbf{u}$
</td>
<td>
<b>粘性扩散项（diffusion）</b>
</td>
<td>
<b>抛物型 (parabolic)</b>
</td>
<td>
表示速度的耗散和平滑
</td>
</tr>
<tr>
<td>
$-\nabla p$
</td>
<td>
<b>压力项（pressure projection）</b>
</td>
<td>
<b>椭圆型 (elliptic)</b>
</td>
<td>
表示瞬时的全局耦合：为了保持$\nabla\cdot \mathbf{u} = 0$，需要解一个泊松方程
</td>
</tr>
</table>

从 PDE 分类角度看，Navier–Stokes 方程的主体（动量方程）是一个双曲–抛物混合型 PDE，而约束方程（不可压缩条件）引入了一个椭圆型子问题。

一个很有意思的现象就是ns方程组同时包含了双曲型 抛物型和椭圆型，实际上PDE一共就这三种类型。

<table>
<tr>
<td>
层级
</td>
<td>
方程
</td>
<td>
类型
</td>
<td>
求解阶段
</td>
</tr>
<tr>
<td>
动量守恒
</td>
<td>
$\rho(\partial_t \mathbf{u} + \mathbf{u}\cdot\nabla \mathbf{u}) = \mu \Delta \mathbf{u} + \mathbf{f} - \nabla p$
</td>
<td>
双曲 + 抛物混合
</td>
<td>
显式积分（半拉格朗日/显式欧拉）
</td>
</tr>
<tr>
<td>
质量守恒（不可压缩条件）
</td>
<td>
$\nabla\cdot \mathbf{u} = 0$
</td>
<td>
椭圆型
</td>
<td>
压力投影（解泊松方程）
</td>
</tr>
</table>

```txt
双曲型（Hyperbolic） → 流体在运动、携带动量传播（advection）
抛物型（Parabolic） → 动量扩散，速度被粘性平滑（viscosity）
椭圆型（Elliptic） → 瞬时压力全局修正，使流体保持不可压缩（projection）
```

## 映射到houdini的微解算器，微解算器是参照matlab的simlink来仿造的动力学网络

<table>
<tr>
<td>
求解阶段
</td>
<td>
代表操作
</td>
<td>
PDE 类型
</td>
<td>
实现方式
</td>
</tr>
<tr>
<td>
<b>Advection Step</b>
</td>
<td>
gas advect
</td>
<td>
双曲型
</td>
<td>
显式积分、特征线追踪
</td>
</tr>
<tr>
<td>
<b>Diffusion Step</b>
</td>
<td>
Gas Diffuse / Gas Viscosity
</td>
<td>
抛物型
</td>
<td>
Gas Diffuse 显式（CFL 子步）；Gas Viscosity 隐式（PCG）
</td>
</tr>
<tr>
<td>
<b>Projection Step</b>
</td>
<td>
Gas Project 
</td>
<td>
椭圆型
</td>
<td>
解泊松方程，通常用 PCG/SOR
</td>
</tr>
</table>

<p />

---

# 〔并入自：Navier–Stokes 方程组 初版〕

终于对流体有了初步理解。在此之前，我一直磕磕绊绊地学习，知识零碎而不成体系。

首先，术语必须明确。许多文章混用术语，比如将"压力项"称作"投影步"。但这两者有本质区别：Navier–Stokes 方程由时间项、对流项、压力项、黏性项、外力项组成，描述流体的物理结构；而离散化后的求解方式则多种多样。"压力项"指物理方程本身，"投影步"指数值求解策略——二者不应混为一谈。

N–S 方程的组成是：

$$
\underbrace{\frac{\partial \mathbf{u}}{\partial t}}_{\text{时间积分项}}
+\underbrace{(\mathbf{u}\cdot\nabla)\mathbf{u}}_{\text{对流项}}
= -\underbrace{\frac{1}{\rho}\nabla p}_{\text{压力项}}
+\underbrace{\nu\nabla^2\mathbf{u}}_{\text{黏性项}}
+\underbrace{\mathbf{f}}_{\text{外力项}}
$$

这五项源于三个基本原理：

- 牛顿第二定律（动量守恒）
- 牛顿流体假设（应力与速度梯度线性相关）
- 连续介质假设

改变其中任意一项，模拟的就不再是 Navier–Stokes 流体，而是另一种物理模型（如 Euler 流体、浅水方程等）。

- <code>连续的极限过程换成离散的差商和累加</code>：数值分析的哲学核心——用差分代替微分，用求和代替积分。
- <code>微分方程转代数方程</code>：离散化的目标——将微积分问题转化为计算机可求解的线性或非线性方程组。
- <code>时间积分和空间离散</code>：求解含时演化 PDE（如流体）的两个主要步骤。

<p />

<mention url="https://app.notion.com/p/2393d2854726804aaa6cd058df191af4">空间微分的离散化</mention>

## <b>差分代替微分是所有离散 PDE 的核心</b>

差分模板（Stencil）就是在计算机上替代连续导数的工具，N–S、热传导、波动、泊松方程的离散化都依赖它。具体格式见上面链接的页面。

---

## <b>求和代替积分是所有数值积分的基础</b>

例如梯形法：

$$
\int_a^b f(x)\,dx \approx \sum_i \frac{f(x_i)+f(x_{i+1})}{2}\Delta x
$$

蒙特卡罗积分、Gauss 积分、复合 Simpson 都是"用求和代替积分"的变体。

<p />

```txt
┌──────────────┐   ┌────────────────┐   ┌────────────────────────┐
│ 质量守恒      │   │ 动量守恒       │    │ 牛顿流体本构关系        │
│ Mass cons.   │   │ Momentum cons. │   │ Constitutive law       │
└──────────────┘   └────────────────┘   └────────────────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────────┐   ┌───────────────────────────────┐
│ 连续性方程         │   │ Cauchy 动量方程（骨架）        │
│ ∂ρ/∂t + ∇·(ρv)=0 │   │ ρ Dv/Dt = ∇·σ + ρf           │
└───────────────────┘   └───────────────────────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────────┐   ┌───────────────────────────────┐
│ 不可压缩：ρ=常数   │   │ 展开物质导数 D/Dt              │
│                   │   │ ∂v/∂t + (v·∇)v               │
└───────────────────┘   └───────────────────────────────┘
        │                                               │
        ▼                                               ▼
┌───────────────────┐                           ┌───────────────────────────────┐
│ 不可压缩约束       │                           │ 牛顿流体应力张量 σ             │
│ ∇·v = 0          │                           │ σ =-pI + 2μD + λ(∇·v)I       │
└───────────────────┘                           └───────────────────────────────┘
                                                        │
                                                        ▼
                                            ┌───────────────────────────────┐
                                            │ 不可压缩 & μ,λ 常数：          │
                                            │ ∇·σ = -∇p + μ ∇²v          │
                                            └───────────────────────────────┘
                                                        │
                      ┌─────────────────────────────────┴─────────────────────────────────┐
                      ▼                                                                   ▼
        ┌─────────────────────────────────────────────────────────────────────────────────────────┐
        │        将 ∇·σ 代入动量方程 + 加上不可压缩约束 → 得到 Navier–Stokes 方程                    │
        └─────────────────────────────────────────────────────────────────────────────────────────┘
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                ★ 不可压缩 Navier–Stokes ★                                  │
│                                                                                             │
│   ∂v/∂t + (v·∇)v = -(1/ρ) ∇p + ν ∇²v + f                                                 │
│   ∇·v = 0                                                                                  │
│                                                                                             │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

```

---

## 各项写成空间导数（移自「空间微分的离散化」）

$$
\frac{\partial \mathbf{u}}{\partial t}
+ \underbrace{\left( u\,\frac{\partial \mathbf{u}}{\partial x} + v\,\frac{\partial \mathbf{u}}{\partial y} + w\,\frac{\partial \mathbf{u}}{\partial z} \right)}_{\text{一阶空间导数：对流}}
= \underbrace{-\frac{1}{\rho}\left( \frac{\partial p}{\partial x},\ \frac{\partial p}{\partial y},\ \frac{\partial p}{\partial z} \right)}_{\text{一阶空间导数：压力梯度}}
+ \underbrace{\nu\left( \frac{\partial^{2} \mathbf{u}}{\partial x^{2}} + \frac{\partial^{2} \mathbf{u}}{\partial y^{2}} + \frac{\partial^{2} \mathbf{u}}{\partial z^{2}} \right)}_{\text{二阶空间导数：黏性扩散}}
$$

$$
\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} + \frac{\partial w}{\partial z} = 0
$$

对流项按分量展开：

$$
(\mathbf{u}\cdot\nabla)\mathbf{u} =
\begin{cases}
u\,u_x + v\,u_y + w\,u_z\\
u\,v_x + v\,v_y + w\,v_z\\
u\,w_x + v\,w_y + w\,w_z
\end{cases}
$$

一阶导（对流、梯度、散度）和二阶导（黏性）分别用什么差分格式，见 <mention url="https://app.notion.com/p/2393d2854726804aaa6cd058df191af4">空间微分的离散化</mention>。

---

## 从微团到方程：为什么要看横截面的通量

所有流体力学 PDE 都来自同一个做法：把连续介质切成极小的一块，对它施加质量、动量和能量守恒。这是欧拉描述的基础。

观察微团横截面的通量，是为了把守恒律写成散度形式。守恒律的结构都是：

$$
\text{变化率} = \text{进入的通量} - \text{离开的通量}
$$

### 质量守恒 → 连续性方程

$$
\frac{d}{dt}\int_{\Omega} \rho\, dV + \int_{\partial\Omega} \rho\mathbf{u}\cdot \mathbf{n}\, dS = 0
$$

$\rho\mathbf{u}\cdot\mathbf{n}$ 就是穿过横截面的质量通量。写成微分形式：

$$
\frac{\partial \rho}{\partial t} + \nabla\cdot (\rho\mathbf{u}) = 0
$$

不可压时 $\rho$ 为常数，得到 $\nabla\cdot\mathbf{u} = 0$。这就是 FLIP / PIC / MAC 网格最后要解压力的原因。

### 动量守恒 → 对流项、压力项、黏性项

对微团施加牛顿第二定律，穿过小截面的动量通量是 $\rho\mathbf{u}(\mathbf{u}\cdot\mathbf{n})$，写成散度形式：

$$
\frac{\partial}{\partial t}(\rho\mathbf{u}) + \nabla\cdot(\rho\mathbf{u}\otimes\mathbf{u}) = \text{表面力} + \text{体积力}
$$

- 对流项：$\rho$ 为常数且 $\nabla\cdot\mathbf{u}=0$ 时，$\nabla\cdot(\mathbf{u}\otimes\mathbf{u})$ 展开成 $(\mathbf{u}\cdot\nabla)\mathbf{u}$
- 压力项：压力作用在微团表面，合力为 $-\nabla p$
- 黏性项：$\mu\nabla^2\mathbf{u}$
</content>
</page>
