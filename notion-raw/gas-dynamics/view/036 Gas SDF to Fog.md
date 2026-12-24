<!-- notion-backup | exported 2026-12-23T06:43:44Z | id 2123d2854726802685c7ec97ce7699b3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2123d2854726802685c7ec97ce7699b3 as of 2026-09-02T03:07:11.285Z:
<page url="https://app.notion.com/p/2123d2854726802685c7ec97ce7699b3" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2123d2854726802685c7ec97ce7699b3","分类":"边界与碰撞约束","名称":"Gas SDF to Fog","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
### 功能概述

<code>Volume Fraction Method</code> 位于 <b>FLIP Solver ▸ Collisions</b> 选项卡，用于从<b>碰撞物体的 SDF</b> 生成<code>collisionweights</code>。

这张权重格告诉 <b>压力投影</b>（<code>Gas Project Non-Divergent*</code> 系列微求解器）两个关键信息：

- 某体素 <b>有多少体积被固体占据</b><code><i>weight = 1</i></code><i> → 完全固体；</i><code><i>0</i></code><i> → 完全流体；中间值 → 部分占据</i>
- 某体素六个面各被遮挡多少，从而修正泊松方程中的面积/体积系数<i>改善"楼梯状"锯齿边界，减少假摩擦与体积流失</i>

这直接影响 <b>反渗透、摩擦感、飞溅高度</b> 等所有"流体-固体"耦合相关的效果。

---

### 三种采样算法

<table>
<tr>
<td>
方法
</td>
<td>
原理
</td>
<td>
适用几何
</td>
<td>
潜在副作用
</td>
</tr>
<tr>
<td>
<b>Voxel Face Area</b>
</td>
<td>
对每个体素六个面，计算被 SDF 正负号切出的<b>面面积比例</b>来估算体素体积占比
</td>
<td>
<b>斜面/圆柱/曲面</b>平滑
</td>
<td>
会把完全对齐网格的方块边缘"软化"，可能使直角显得过圆
</td>
</tr>
<tr>
<td>
<b>Collision Supersampling</b>
</td>
<td>
在体素内部按<code>N³</code>(Samples Per Axis) 规则网格采样 SDF，统计固体内样本的比例
</td>
<td>
<b>方形/锯齿/粒状</b>细节
</td>
<td>
斜面会因采样量化产生<b>假摩擦</b>（流体被"卡"住）；采样数越高越慢
</td>
</tr>
<tr>
<td>
<b>None</b>
</td>
<td>
不计算，权重采用 0/1 二值化
</td>
<td>
仅供进阶用户——需手动用<b>Gas SDF To Fog</b>构建权重格
</td>
<td>
若忘记自建权重，流体会严重漏穿([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/flipsolver.html),[sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/flipsolver.html?utm_source=chatgpt.com))
</td>
</tr>
</table>

补充说明：参数 <b>Samples Per Axis</b> 仅对 <i>Collision Supersampling</i> 生效，实际采样点数 = N³，计算成本随之立方增长。

---

### 底层实现流程

1. <b>输入</b>
   - 碰撞物体随 DOP 步长被转换为 <b>窄带 SDF</b> (<code>collision</code>) 与 <b>速度场</b> (<code>collisionvel</code>)
2. <b>权重生成</b>
   - <code>Volume Fraction Method</code> 选定算法 → 生成 <code>collisionweights</code> (Fog 0…1)
   - 算法代码与 <b>Gas SDF To Fog</b> 微求解器完全一致，仅内嵌于 FLIP Solver 中；选择 "None" 时需手动插入该节点([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gassdftofog.html))
3. <b>压力投影</b>
   - <code>Gas Project Non-Divergent</code> 读取 <code>collisionweights</code>，将泊松方程写成
     <p>
     ∇ ⁣⋅( w u)=0,w=collisionweights  \\nabla\\!\\cdot(\\,w\\,\\mathbf u)=0,<br />  \\quad w=\\text\{collisionweights\}
     </p>

     <p>
     并将边界元（固体占比=1）速度固定为 <code>collisionvel</code>
     </p>
   - 权重在差分离散时出现在<b>面积/体积系数</b>上，实现 Cut-Cell / Ghost-Fluid 风格的"带权体积法"，可视为 Houdini 版的 <b>Volume-of-Fluid (VOF)</b> 子格模型
4. <b>摩擦感与漏水</b>
   - <b>体素仅部分被固体占据</b>时，速度通量按剩余流体面积缩放，避免"楼梯锯齿"造成<b>虚假摩擦</b>
   - 权重过于粗糙（None 或采样过低）→ 梯形表面阻塞 → 摩擦过大、流体堆积或漏穿
   - <code>Transparency</code> 仅是将权重整体乘以小于 1 的因子，使流体"部分穿透"固体，从而获得可控的渗透感

---

<table>
<tr>
<td>
典型场景
</td>
<td>
推荐设置
</td>
</tr>
<tr>
<td>
细分曲面角色、雕刻岩壁
</td>
<td>
<b>Voxel Face Area</b>（曲面更光滑）
</td>
</tr>
<tr>
<td>
乐高积木、砖墙、低分辨 Box Collider
</td>
<td>
<b>Collision Supersampling</b>，Samples Per Axis=3 \~ 5
</td>
</tr>
<tr>
<td>
需要自定义粘附/局部透明
</td>
<td>
<b>None</b>+ 自行在 DOP 网络中放置<b>Gas SDF To Fog</b>，可按贴图或属性调制权重
</td>
</tr>
</table>

---

### 与"摩擦"/"Stick On Collision" 的协同

<code>Stick On Collision</code>、<code>Slip On Collision</code> 等微求解器会在距离碰撞面 <b>Max Cells</b> 范围内，读取同一张 <code>collisionweights</code> 来衰减或混合切向/法向速度。因此：

- <b>权重过于尖锐</b>（None） → Stick 区域一格突变，易产生渗透或抖动
- <b>权重平滑</b>（Voxel Face Area） → 法向渐变，自然形成边界层，Stick / Slip 调节更线性流畅

---

<p>
Volume Fraction Method 通过生成 0…1 的体素占固体权重，碰撞体的数据嵌入到 FLIP 压力投影与粘附微解算中。

- Voxel Face Area：对斜面最光滑
- Collision Supersampling：对方形最准确
- None：留给高级用户用 <code>Gas SDF To Fog</code> 自订权重
  <p>
  正确的权重既能防止漏水，也能避免虚假摩擦，让 Stick/Slip、Transparency 等碰撞摩擦参数得到可预期的物理效果。
  </p>
</p>
</content>
</page>
