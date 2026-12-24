<!-- notion-backup | exported 2026-12-23T06:41:28Z | id 1f43d285472680f5ac52cdbc7da7d327 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327 as of 2026-09-02T03:08:33.330Z:
<page url="https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<page-discussions discussion-count="1" url="pageDiscussions://1f43d285-4726-80f5-ac52-cdbc7da7d327">
<example-discussions>
<discussion id="discussion://1f43d285-4726-80f5-ac52-cdbc7da7d327/1f43d285-4726-80f5-ac52-cdbc7da7d327/3393d285-4726-8242-a1e5-03fb5e915adf" comment-count="2" resolved="false" type="comment" context="page">
<comment id="28a3d285-4726-8036-848b-001de4428b50" url="https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327?d=3393d28547268242a1e503fb5e915adf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-12T09:56:34.750Z">FLIP中，"旋度"是数学操作，"涡度"是物理量的名称，数值上是一样的。</comment>
<comment id="28a3d285-4726-80e6-b2b9-001dec5ed2da" url="https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327?d=3393d28547268242a1e503fb5e915adf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-12T09:59:21.109Z">好像gas confinement也是计算涡度</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327","分类":"Solver Pipeline（主流程）","名称":"Vorticity涡度旋度","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
## FLIP中的涡度计算与应用

FLIP在网格上用中心差分直接计算，得到网格涡度场。如需在粒子层面使用，通过插值将网格涡度传递给粒子。

这与APIC的用法不同：

- <b>APIC</b>：在粒子层面用仿射速度梯度矩阵提取涡度
- <b>FLIP</b>：基于网格速度的旋度算子

### 🔹 涡度定义

在速度场 $\vec{u} = (u, v, w)$ 中，涡度是其旋度：

$$
\vec{\omega} = \nabla \times \vec{u}=\begin{bmatrix}\partial_z v - \partial_y w \\\partial_x w - \partial_z u \\\partial_y u - \partial_x v\end{bmatrix}
$$

### 🔹 离散计算（中心差分）

3D分量（以 $ \omega_x$ 为例）：

$$
\omega_x \approx \frac{w_{i,j+1,k} - w_{i,j-1,k}}{2\Delta y} - \frac{v_{i,j,k+1} - v_{i,j,k-1}}{2\Delta z}
$$

## 涡度与旋度的关系

涡度与旋度在公式上等价，在FLIP中的实现也是相同的运算：

- <b>旋度（curl）</b>：矢量算子，定义为速度场 <b>v</b> 的旋度 ∇×v，描述速度场在空间中的<b>局部旋转性质</b>，是一个向量场
- <b>涡度（vorticity）</b>：旋度的具体应用，在流体力学中表示为 ω=∇×v，通常也称为"旋度向量"或"涡度矢量"

<table>
<tr>
<td>
项目
</td>
<td>
描述
</td>
</tr>
<tr>
<td>
<b>旋度（curl）</b>
</td>
<td>
偏向数学描述，在代码中以<code>curl(v)</code>形式出现，表示矢量场的空间导数特性
</td>
</tr>
<tr>
<td>
<b>涡度（vorticity）</b>
</td>
<td>
偏向流体力学意义，用于解释旋转行为和涡流形成，通常作为物理量分析或用于<b>涡度增强（vorticity confinement）</b>
</td>
</tr>
</table>

### ✅ 举例说明（Houdini/FLIP）

- <b>计算涡度场</b>：在MAC网格上对速度场 vel 用中心差分计算旋度，得到<b>涡度向量场</b>
- <b>用于粒子</b>：将涡度插值到粒子上，用于生成次级运动或进行 <b>vorticity confinement</b>（小尺度旋涡增强）

### ✅ 总结

<table>
<tr>
<td>
概念
</td>
<td>
含义
</td>
<td>
数学表达
</td>
<td>
应用
</td>
</tr>
<tr>
<td>
旋度（curl）
</td>
<td>
向量场的空间旋转算子
</td>
<td>
∇×v\\nabla \\times \\mathbf\{v\}
</td>
<td>
用于计算涡度
</td>
</tr>
<tr>
<td>
涡度（vorticity）
</td>
<td>
流体中旋转的度量
</td>
<td>
ω=∇×v\\omega = \\nabla \\times \\mathbf\{v\}
</td>
<td>
流体分析、增强细节
</td>
</tr>
</table>

<b>在FLIP中，"旋度"是数学操作，"涡度"是物理量名称，数值上完全相同。</b>涡度由旋度计算得来，其物理意义是角速度。

## ✅ 核心概念

<table>
<tr>
<td>
概念
</td>
<td>
数学形式
</td>
<td>
名称类别
</td>
<td>
解释
</td>
</tr>
<tr>
<td>
旋度 curl
</td>
<td>
\$\\nabla \\times \\vec\{u\}\$
</td>
<td>
数学操作
</td>
<td>
向量场的旋转趋势
</td>
</tr>
<tr>
<td>
涡度 vorticity
</td>
<td>
\$\\nabla \\times \\vec\{u\}\$
</td>
<td>
物理量
</td>
<td>
局部旋转强度，物理角速度
</td>
</tr>
</table>

<b>涡度定义定理</b>（Vorticity Definition Theorem）：

> In continuum fluid mechanics, the vorticity vector field is defined as the curl of the velocity field:$\boxed{\vec{\omega} := \nabla \times \vec{u}}$

这是涡度定义的理论基础，等价于将旋度运算赋予物理意义。

## 理论基础

- <b>Kundu</b>：涡度向量 ω 定义为速度向量场的旋度，物理上表示流体的局部旋转运动
- <b>Blazek</b>：在不可压缩流中，涡度（即速度场的旋度）在湍流动力学中起关键作用
- <b>Griebel</b>：涡度场 ω 通过对速度场求旋度获得，表示流体元素的局部角速度

### 基本定义

在速度场 $\vec{u} = (u, v, w) $ 中，涡度是其旋度：

$$
\vec{\omega} = \nabla \times \vec{u}=\begin{bmatrix}\partial_z v - \partial_y w \\\partial_x w - \partial_z u \\\partial_y u - \partial_x v\end{bmatrix}
$$

### 概念区分

- <b>旋度（curl）</b>：矢量算子，定义为速度场的旋度 $\nabla \times \vec{v}$，描述速度场在空间中的局部旋转性质
- <b>涡度（vorticity）</b>：在流体力学中表示为 $\omega = \nabla \times \vec{v}$

### FLIP中的计算实现

FLIP在MAC网格上对速度场 vel 用中心差分计算旋度，得到网格涡度场。如需在粒子层面使用，通过插值将网格涡度传递给粒子。

离散计算（以 $ \omega_x$ 为例）：

$$
\omega_x \approx \frac{w_{i,j+1,k} - w_{i,j-1,k}}{2\Delta y} - \frac{v_{i,j,k+1} - v_{i,j,k-1}}{2\Delta z}
$$

### FLIP与APIC的区别

- <b>FLIP</b>：基于网格速度的旋度算子
- <b>APIC</b>：在粒子层面用仿射速度梯度矩阵提取涡度
- <b>粒子应用</b>：可将涡度插值到粒子上，用于生成次级运动或进行 vorticity confinement（小尺度旋涡增强）
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1f43d285-4726-80f5-ac52-cdbc7da7d327/1f43d285-4726-80f5-ac52-cdbc7da7d327/3393d285-4726-8242-a1e5-03fb5e915adf" comment-count="2" total-comment-count="2" resolved="false" type="comment" context="page">
<comment id="28a3d285-4726-8036-848b-001de4428b50" url="https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327?d=3393d28547268242a1e503fb5e915adf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-12T09:56:34.750Z" by-you="true">FLIP中，"旋度"是数学操作，"涡度"是物理量的名称，数值上是一样的。</comment>
<comment id="28a3d285-4726-80e6-b2b9-001dec5ed2da" url="https://app.notion.com/p/1f43d285472680f5ac52cdbc7da7d327?d=3393d28547268242a1e503fb5e915adf&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-12T09:59:21.109Z" by-you="true">好像gas confinement也是计算涡度</comment>
</discussion>
</discussions>
