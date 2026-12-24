<!-- notion-backup | exported 2026-12-22T22:00:00Z | id 1e53d28547268127a78bf4b5b15d4b4f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f as of 2026-11-10T04:21:25.718Z:
<page url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-8127-a78b-f4b5b15d4b4f">
<example-discussions>
<discussion id="discussion://1e53d285-4726-8127-a78b-f4b5b15d4b4f/1e53d285-4726-8127-a78b-f4b5b15d4b4f/2a83d285-4726-8079-a43a-001c8f42d6d0" comment-count="2" resolved="false" type="comment" context="page">
<comment id="2a83d285-4726-80c7-bbf7-001d9a340ca3" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=2a83d28547268079a43a001c8f42d6d0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-11T12:22:23.578Z">这也是为什么有mass的布尔选项的原因</comment>
<comment id="2f23d285-4726-80e1-a62b-001db9349e2b" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=2a83d28547268079a43a001c8f42d6d0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-01-24T12:20:59.433Z">能量耗散（摩擦、空气阻力）</comment>
</discussion>
<discussion id="discussion://1e53d285-4726-8127-a78b-f4b5b15d4b4f/1e53d285-4726-8127-a78b-f4b5b15d4b4f/5a73d285-4726-82b5-a382-83d8acb67ed7" comment-count="1" resolved="true" type="comment" context="page">
<comment id="2a73d285-4726-80f8-bede-001dd5e5a811" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=5a73d285472682b5a38283d8acb67ed7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-10T07:17:17.647Z"><br />airresist不是一个“力”（force），而是一个<b>速度阻尼系数</b>，控制的是<b>速度向目标速度 (</b><b><code>targetv</code></b><b>) 的指数式衰减</b></comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f","主题分组":"POP与粒子","分类":"粒子","名称":"POP Drag阻尼项","求解器":"POP","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>阻尼项表示能量耗散</b>的部分。

### 应用数学 / 数值分析 / PDE

- 在偏微分方程中（如波动方程、Navier–Stokes方程），阻尼项通常表示<b>能量衰减项</b>：
  <p>
  $u_{tt} + \alpha u_t - c^2 \nabla^2 u = 0$
  </p>

  <p>
  其中的 $\alpha u_t $就是阻尼项，用来让波动逐渐消散。
  </p>
- 在<b>数值稳定性分析</b>中，阻尼项常被引入来抑制数值振荡（numerical damping）。

---

### 在流体模拟（如 Houdini、物理仿真）中

- 阻尼项对应于速度衰减、能量衰减等控制，例如：
  - 在流体求解器中用于让速度场逐步静止；
  - 在布料或粒子模拟中用于避免无限振荡；
  - 在 XPBD 或 FLIP 中常与 drag、viscosity 等项并列。

代码的重点是计算<b>阻力</b>对模拟中物体或粒子的影响，考虑了<b>空气阻力</b>、<b>阻力形状</b>和<b>阻力指数</b>等因素。<br />

关键变量和概念：<br />1. <b><code>implicitdrag</code></b>：用于确定是否执行阻力计算的标志。<br />2. <b><code>v</code></b>：物体或粒子的速度。<br />3. <b><code>targetv</code></b>：目标速度（用于计算相对速度）。<br />4. <b><code>airresist</code></b>：空气阻力系数，通过<code>invmass</code>（质量倒数）进行缩放。<br />5. <b><code>hasdragshape</code></b>：用于确定物体是否具有自定义阻力形状的标志。<br />6. <b><code>dragnormal</code></b><b>和</b><b><code>dragtangent</code></b>：法向和切向阻力的系数。<br />7. <b><code>dragexp</code></b>：阻力指数，用于确定阻力的类型（线性、二次或混合）。<br />8. <b><code>tinc</code></b>：模拟步长的时间增量。<br />9. <b><code>lcl_orient</code></b>：物体的局部方向，表示为四元数。<br />10. <b><code>dragshape</code></b>：表示阻力形状影响的向量。

---

### 代码逻辑：

### 1. <b>提前退出</b>：

- 如果<code>implicitdrag</code>为false，函数立即退出。<br />• 如果<code>airresist</code>为零（无空气阻力），函数立即退出。

### 2. <b>相对速度</b>：

- 通过减去<code>targetv</code>来计算相对速度<code>v</code>。

### 3. <b>阻力形状计算</b>：

- 如果<code>hasdragshape</code>为true，则从物体的方向中获取局部方向<code>lcl_orient</code>。<br />• 如果<code>hasdragshape</code>为false，但<code>dragnormal</code>或<code>dragtangent</code>不为1，则计算阻力形状：<br />◦ 分析当前点的邻域以计算局部方向矩阵。<br />◦ 将矩阵对角化以确定阻力形状的主轴。<br />◦ 通过将对角线值拟合到<code>dragnormal</code>和<code>dragtangent</code>系数来计算阻力形状。

### 4. <b>阻力计算</b>：

- 如果<code>hasdragshape</code>为true：<br />◦ 使用局部方向将速度<code>v</code>转换到局部坐标系。<br />◦ 根据<code>dragexp</code>的值计算阻力：<br />◦ <b>二次阻力（</b><b><code>dragexp == 2</code></b><b>）</b>：阻力与速度的平方成正比。<br />◦ <b>线性阻力（</b><b><code>dragexp == 1</code></b><b>）</b>：阻力与速度成正比。<br />◦ <b>混合阻力</b>：结合了线性和二次阻力。<br />◦ 将速度转换回全局坐标系。<br />• 如果<code>hasdragshape</code>为false：<br />◦ 类似地计算阻力，但不考虑阻力形状。

### 5. <b>恢复参考系</b>：

- 将<code>targetv</code>加回速度<code>v</code>以恢复原始参考系。

---

### 数学模型：

1. <b>二次阻力</b>：<br />• 比例因子：$\text{scale} = \frac{1}{1 + \text{airresist} \cdot \text{tinc} \cdot |v|}$<br />• 速度更新：<i>$v = v ⋅ scale$</i>
2. <b>线性阻力</b>：<br />• 比例因子：$scale = e−airresist ⋅ tinc$<br />• 速度更新：<i>$v = v ⋅ scale$</i>
3. <b>混合阻力</b>：<br />• 参数： <i>$a = 2 − dragexp, b = dragexp − 1$</i><br />• 初始速度：<i>$v0 = |v|$</i><br />• 时间计算：$t_0 = \frac{\log\left(\frac{a}{b \cdot v_0} + 1\right)}{a}$<br />• 新速度：$v_{\text{new}} = \frac{a}{b \cdot (e^{a \cdot (t_0 + \text{tinc})} - 1)}$<br />• 比例因子：$\text{scale} = \frac{v_{\text{new}}}{v_0}$<br />• 速度更新：<i>$v = v ⋅ scale$</i>

## mass 属性源于 F=ma 原理

在 POP Solver 中，force 作为受 mass 影响的矢量，与速度合并后导入 ODE 计算阻力。

令人困惑的是：为什么 POP Drag 能直接用于 Bullet Solver，而在 POP Wrangle 中直接写 airresist 却不起作用？只有在 POP Drag 中忽略 mass 才有效。

## 为什么 <code>POP Drag</code> 能用在 Bullet 上？

<code>POP Drag</code> 的设计比名字更通用——它实际上是一个通用的 <b>velocity damping operator</b>，而非单纯的 POP 级别力节点。

内部实现逻辑是：

$v_{new} = v_{old} \times (1 - k \cdot dt)$

它直接对 <code>v</code> 应用衰减系数，而不是施加力。

因此：

- 它不依赖 mass
- 它操作的对象是 <code>v</code>（Bullet 和 POP 都有）
- 所以能直接在 Bullet Solver 中起作用

---

## 为什么 <code>airresist</code>（POP Wrangle）不起作用？

airresist不是一个“力”（force），而是一个<b>速度阻尼系数</b>，控制的是<b>速度向目标速度 (</b><b><code>targetv</code></b><b>) 的指数式衰减</b>

因为你在 Wrangle 中写的是：

```c
force += -airresist * v;

```

这是一个力（force）操作。

Bullet 会识别 <code>force</code> 属性，但会在内部按自己的 mass 体系再处理一遍。

结果是：

- 对 Bullet 来说，它会再乘或除以 mass，导致力几乎被抵消
- 对 POP 来说，力正常生效

👉 所以你看到的现象是：

- 在 POP Solver 里有用
- 在 Bullet 里不动
- 去掉 <code>mass</code> 因素后（直接改速度），就生效了

---

<table>
<tr>
<td>
求解器
</td>
<td>
力的处理
</td>
<td>
<code>POP Drag</code>原理
</td>
<td>
是否考虑 mass
</td>
<td>
自定义 force 的注意点
</td>
</tr>
<tr>
<td>
<b>POP Solver</b>
</td>
<td>
显式积分 ( a = F/m )
</td>
<td>
计算 F，再除 mass
</td>
<td>
✅
</td>
<td>
必须按<code>F=ma</code>
</td>
</tr>
<tr>
<td>
<b>Bullet Solver</b>
</td>
<td>
约束迭代 + mass 内建
</td>
<td>
直接减速 ( v \*= f(dt) )
</td>
<td>
❌
</td>
<td>
不要再除 mass，也不要写<code>force</code>属性
</td>
</tr>
</table>

---

---

在 POP Solver 中：force → acceleration = F/m → v

在 Bullet Solver 中：<code>mass</code> 已隐含在求解器中，<code>v</code> 才是直接物理量。

所以 POP Drag 有效（直接修改 <code>v</code>），自定义 <code>force</code> 无效（重复了 mass 层次）。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://1e53d285-4726-8127-a78b-f4b5b15d4b4f/1e53d285-4726-8127-a78b-f4b5b15d4b4f/2a83d285-4726-8079-a43a-001c8f42d6d0" comment-count="3" total-comment-count="3" resolved="false" type="comment" context="page">
<comment id="2a83d285-4726-80c7-bbf7-001d9a340ca3" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=2a83d28547268079a43a001c8f42d6d0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-11T12:22:23.578Z" by-you="true">这也是为什么有mass的布尔选项的原因</comment>
<comment id="2f23d285-4726-80e1-a62b-001db9349e2b" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=2a83d28547268079a43a001c8f42d6d0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-01-24T12:20:59.433Z" by-you="true">能量耗散（摩擦、空气阻力）</comment>
<comment id="3bb3d285-4726-80a6-9fa7-001dc873637d" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=2a83d28547268079a43a001c8f42d6d0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-08-13T17:41:11.557Z" by-you="true">所以flip流体中经常通过控制粒子的drag来模拟风阻或者水摩擦碰撞体造成损耗的现象</comment>
</discussion>
<discussion id="discussion://1e53d285-4726-8127-a78b-f4b5b15d4b4f/1e53d285-4726-8127-a78b-f4b5b15d4b4f/5a73d285-4726-82b5-a382-83d8acb67ed7" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="2a73d285-4726-80f8-bede-001dd5e5a811" url="https://app.notion.com/p/1e53d28547268127a78bf4b5b15d4b4f?d=5a73d285472682b5a38283d8acb67ed7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-10T07:17:17.647Z" by-you="true"><br />airresist不是一个“力”（force），而是一个<b>速度阻尼系数</b>，控制的是<b>速度向目标速度 (</b><b><code>targetv</code></b><b>) 的指数式衰减</b></comment>
</discussion>
</discussions>
