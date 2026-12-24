<!-- notion-backup | exported 2026-12-23T06:42:23Z | id 1f03d2854726805c8eddc557cc7d3b3d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f03d2854726805c8eddc557cc7d3b3d as of 2026-09-02T03:08:19.869Z:
<page url="https://app.notion.com/p/1f03d2854726805c8eddc557cc7d3b3d" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1f03d2854726805c8eddc557cc7d3b3d","分类":"Solver Pipeline（主流程）","名称":"<i>Physical Parameters</i>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<table>
<colgroup>
<col />
<col width="362" />
<col width="331" />
</colgroup>
<tr>
<td>
<b>Bounce</b>
</td>
<td>
法向系数 e，控制反弹动量 $j_n = -(1+e)\,v_{rel}$
</td>
<td>
0 = 无弹性，1 = 完全弹性 
</td>
</tr>
<tr>
<td>
<b>Bounce Forward</b>
</td>
<td>
切向系数，决定弹跳时是否保持切向动量
</td>
<td>
0 = 完全贴合表面，1 = 只受摩擦影响 
</td>
</tr>
<tr>
<td>
<b>Friction</b>
</td>
<td>
库仑摩擦系数 µ
</td>
<td>
切向冲量上限 $\|j_t\| \le \mu \|j_n\| $
</td>
</tr>
<tr>
<td>
<b>Dynamic Friction Scale</b>
</td>
<td>
动摩擦 / 静摩擦 的比例
</td>
<td>
\<1 时，粒子滑动后摩擦会减弱 
</td>
</tr>
</table>

<ul>
<li>
<b>Physical Parameters </b>节点是一组Data Attachment<i> , </i>将属性Bounce、Bounce Forward、Friction、Dynamic Friction Scale写入 Object 的 Data 
</li>
<li>
当 POP Solver 内部的 C++ 碰撞例程（与 RBD、Vellum 内部使用相同的库）检测到接触点时，会读取这些系数，然后基于库仑摩擦模型和动量守恒定律计算冲量并更新粒子速度。
</li>
</ul>

<h3>
 简略步骤
</h3>

1. 把相对速度$ v_{rel}$ 分解为法向 $v_n $与切向 $v_t$。
2. 应用弹性：$v_n' = -e\,v_n$
3. 计算所需切向冲量$ j_t$。
4. 若 $\|j_t^\| > \mu\,\|j_n\|$，就把它夹到该上限（库仑摩擦）；否则完全抵消切向速度（“stuck” 状态）。
5. 写回粒子新速度。

“Slip/Stuck” 的行为其实就是步骤 4 里的分支——超出上限则滑动 (slip)，否则粘附 (stick)。

[HDK: SIM/SIM\_PhysicalParms.h File Reference](https://www.sidefx.com/docs/hdk/_s_i_m___physical_parms_8h.html)

<code>SIM_Property</code> —— 一个 <b>C-style 枚举（typedef enum）</b>，定义于 <code>SIM/SIM_PhysicalParms.h</code>[SideFX](https://www.sidefx.com/docs/hdk/_s_i_m___physical_parms_8h_source.html)。它的条目仅作为键使用，例如 <code>SIM_PROPERTY_FRICTION</code>、<code>SIM_PROPERTY_BOUNCE</code> 等。实际存储值的是 SIM\_PhysicalParms 类（继承自 SIM\_Data）。每个 SIM\_Object 都可以附带一份该子数据，并通过 getPhysicalParms() 方法访问[SideFX](https://www.sidefx.com/docs/hdk/_s_i_m___object_8h_source.html)。内部实现通常使用 fpreal myProperty\[SIM\_PROPERTY\_COUNT\] 数组或属性句柄来缓存实际数值。

<p />
</content>
</page>
