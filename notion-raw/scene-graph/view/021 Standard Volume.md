<!-- notion-backup | exported 2026-12-23T01:36:55Z | id 22f3d28547268076b6ecc41f51907b42 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/22f3d28547268076b6ecc41f51907b42 as of 2026-11-26T17:33:55.844Z:
<page url="https://app.notion.com/p/22f3d28547268076b6ecc41f51907b42">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/22f3d28547268076b6ecc41f51907b42","名称":"Standard Volume","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
体积分布函数（Volume Distribution Function, VDF）

- 描述参与介质中光的散射分布
- VDF 总是归一化——对所有方向积分为 1.0
- 只控制光线改变方向的概率，不改变能量总量

能量损失因素

- 吸收系数（Absorption Coefficient）：控制被吸收的概率
- 散射系数（Scattering Coefficient）：控制被随机散射的概率
- 二者单位均为 $m⁻¹$

体积发光

- 体积自身可以发光，使用 Emission Distribution Function (EDF)
- 辐射度单位：$W m⁻³ sr⁻¹（$与面光源 EDF 单位不同）

<table>
<tr>
<td>
类型
</td>
<td>
作用
</td>
</tr>
<tr>
<td>
<b>VDF</b>
</td>
<td>
Volume Distribution Function（体积散射函数）
</td>
</tr>
<tr>
<td>
<b>EDF</b>
</td>
<td>
Emission Distribution Function（体积或表面发光函数）
</td>
</tr>
<tr>
<td>
<b>volumeshader</b>
</td>
<td>
完整的体积着色器，最终被渲染器调用
</td>
</tr>
<tr>
<td>
<b>BSDF / surfaceshader</b>
</td>
<td>
可与 VDF 叠加形成"表面 + 内部介质"结构
</td>
</tr>
</table>

<table>
<tr>
<td>
节点
</td>
<td>
关键输入
</td>
<td>
物理意义
</td>
</tr>
<tr>
<td>
<code>absorption_vdf</code>
</td>
<td>
<b>absorption(color3)</b>
</td>
<td>
纯吸收介质；RGB 通道分别给出每米吸收率，典型用来模拟透明但有颜色的液体或烟雾
</td>
</tr>
<tr>
<td>
<code>anisotropic_vdf</code>
</td>
<td>
<b>absorption(color3) scattering(color3) anisotropy(float)</b>
</td>
<td>
采用 Henyey-Greenstein 相函数；可通过 anisotropy(-1～1) 控制后向散射、各向同性或前向散射。
</td>
</tr>
</table>

## 辐射传输方程（Radiative Transfer Equation, RTE）

体积着色基于辐射传输方程（RTE），核心包含三个过程：

<table>
<tr>
<td>
过程
</td>
<td>
含义
</td>
<td>
着色器对应
</td>
</tr>
<tr>
<td>
吸收（Absorption）
</td>
<td>
光强随路径减少
</td>
<td>
吸收系数 σₐ 或 absorption coefficient
</td>
</tr>
<tr>
<td>
散射（Scattering）
</td>
<td>
光线改变传播方向
</td>
<td>
散射系数 σₛ + 相函数 Phase Function
</td>
</tr>
<tr>
<td>
自发光（Emission）
</td>
<td>
材质内部发光
</td>
<td>
辐射分布函数 EDF
</td>
</tr>
</table>

体积着色不是单一事件，而是沿光线路径积分（光在路径中不断与介质相互作用）。

最终光强 = 散射贡献 + 自发光贡献

<i>核心方程</i>（简写）：

$L(\mathbf x,\omega)=\underbrace{\int_0^D T(t)\,\sigma_s(t)\!\!\int_{S^2}\!\!p(\omega',\omega)\,L_{in}(t,\omega')\,d\omega' dt}_{\text{散射贡献}}<br />+\underbrace{\int_0^D T(t)\,\sigma_e(t)\,dt}_{\text{自发光贡献}}$

其中 $T(t)=e^{-\int_0^t\sigma_t(s)ds}，\sigma_t=\sigma_a+\sigma_s$。

在这条简化的体积辐射方程中，控制各向异性（Anisotropy）的是散射积分中的相函数 p(ω′,ω)：

${\underbrace{\int_{S^2} \!\! p(\omega',\omega)\,L_{in}(t,\omega')\,d\omega'}<br />}_{\text{相函数，决定散射方向分布}}$

- p(ω′,ω) 决定光线在介质中散射时的角度分布，即各向异性。相函数（Phase Function）描述这种散射角度分布，它是定义在球面上的函数，可以用球谐函数（Spherical Harmonics）来展开表示。<br />BRDF 表示各向异性反射也可在角度空间中用球谐函数展开。

<p />
</content>
</page>