<!-- notion-backup | exported 2026-12-23T11:35:08Z | id 1e63d2854726807d92a1c9cc0bdbd3cf -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d2854726807d92a1c9cc0bdbd3cf as of 2026-11-08T15:29:03.462Z:
<page url="https://app.notion.com/p/1e63d2854726807d92a1c9cc0bdbd3cf" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d2854726807d92a1c9cc0bdbd3cf","分类":"技巧","名称":"(Trick)waterfall Gas Field to Particle","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
## 1 Gas Field to Particle（gasfieldtoparticle1）

<table>
<tr>
<td>
参数
</td>
<td>
说明
</td>
<td>
在本例中的设置
</td>
</tr>
<tr>
<td>
<b>Attribute</b>
</td>
<td>
写到粒子上的属性名
</td>
<td>
<code>surf_dist</code>
</td>
</tr>
<tr>
<td>
<b>Source Field</b>
</td>
<td>
从流体容器里取哪一个体素场
</td>
<td>
<code>surface</code>（FLIP 内部的 SDF：\<0 在液体内部，≈0 在自由面）
</td>
</tr>
<tr>
<td>
<b>Create Missing Attribute</b>
</td>
<td>
若粒子上没有该属性就创建
</td>
<td>
√ 勾选
</td>
</tr>
</table>

<quote>
作用：把体素 surface 字段在粒子位置上做一次三线性采样，结果写到每个粒子的 @surf\_dist 中。

- 值 ≈ 0 ⇒ 粒子靠近液面
- 值 \< 0 ⇒ 粒子在液体内部（绝对值越大离液面越深）
</quote>

## 2 Geometry Wrangle（geometrywrangle1）

```c
@Cd  = fit(@surf_dist, -ch("depth"), 0, 1, ch("clamp_v"));          // ①
@v  *= lerp(@Cd, set(1,1,1), fit(@P.y, 130, 250, 0, 1));            // ②
// @Cd = set(0,0,0);                                                // ③（被注释掉）

```

### ① 给粒子涂颜色 (<code>@Cd</code>)

<code>fit()</code> 把 <code>@surf_dist</code> 从 <b>\[-depth, 0\]</b> 映射到 <b>\[1, clamp\_v\]</b>，并可选地做 clamp：

```txt
surf_dist = -depth  →  Cd = 1.0          （深处纯白，或其它自定义值）
surf_dist =  0      →  Cd = clamp_v      （正好在液面的位置）

```

- <code>depth</code> 通常定义可视化的“采样带厚度”
- <code>clamp_v</code> 给你一个上限 / 下限，用来决定液面处的最终颜色

这样就得到了 <b>由深到浅的颜色渐变</b>。你在 viewport 打开“显示粒子颜色”就能直接看到流体内部结构，非常直观。

### ② 基于高度 & <code>Cd</code> 衰减速度 (<code>@v</code>)

- <code>fit(@P.y, 130, 250, 0, 1)</code>：把 <b>Y 高度</b> 130-250 范围映射到 0-1，用作混合权重
- <code>lerp(@Cd, {1,1,1}, alpha)</code>：在 <code>Cd</code> 和 1 之间插值得到一个 <b>标量系数</b>
- 把得到的系数逐分量乘在 <code>@v</code> 上 ⇒ <b>随深度 & 高度渐变地放大/衰减速度</b>

典型用途：

- <b>抑制深水区高频噪声</b>
- <b>增强表面飞溅</b>（把浅表层拉得更快，而深处保持平稳）
- <b>制作动力学艺术效果</b>（例如只让高处粒子受到扰动）

> ⚠️ 如果你把整个 @v 乘一个 向量 系数，就会在 X、Y、Z 分量上获得相同的强度变化；这在做简易阻尼或局部爆发时相当方便。

### ③ （可选）把颜色重置为黑

最后一句被注释掉了。如果取消注释就会擦掉 <code>Cd</code>，说明作者只把 <code>Cd</code> 当成 <b>临时系数</b> 用，而不想在视图里看到颜色。

---

## 综合效果

1. <b>Gas Field to Particle</b> → 给每个粒子打上到液面的签距 <code>surf_dist</code>
2. <b>Geometry Wrangle</b> →
   - 用 <code>surf_dist</code> 把粒子涂成深浅渐变，方便调试／后续计算
   - 同时根据 <code>Cd</code>（+ 粒子高度）对速度做一次按层衰减或放大
3. 最终得到一个 <b>在深水区较平稳、在近表面更活跃</b> 的速度分布，或者纯粹得到一条方便后续 POP / SOP 操作的属性带。

把它嵌进 FLIP Solver 的 <b>Post-Solve / Velocity Update</b> 节点流里，就能在模拟的每个子步持续执行，从而对粒子动力学产生实时影响。

<image source="../assets/1e63d2854726807d92a1c9cc0bdbd3cf/image.png" />

与之前的不同，这步的G2P是density场的值，density值高则速度高，之前的是计算距离表面的

这个属性和droplet有啥区别呢

<image source="../assets/1e63d2854726807d92a1c9cc0bdbd3cf/f00e4ae15f7683a8475eeb808f1952fc.png" />
</content>
</page>
