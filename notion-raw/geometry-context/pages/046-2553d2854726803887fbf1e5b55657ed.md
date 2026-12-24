<!-- notion-backup | exported 2026-12-22T22:08:30Z | id 2553d2854726803887fbf1e5b55657ed -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d2854726803887fbf1e5b55657ed as of 2026-11-04T04:17:59.939Z:
<page url="https://app.notion.com/p/2553d2854726803887fbf1e5b55657ed" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-8032-8b5f-007a6f6064ec">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d2854726803887fbf1e5b55657ed","分类":"原理","名称":"vdb combine （SDF boolean）","来源":"","状态":"OpenVDB"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-8032-8b5f-007a6f6064ec","name":"openvdb","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/bdea8e92-d164-4b5c-8928-2c1762dbcd26/openvdb.svg"}}</iconMetadata>
<content>
### <b>VDB Combine</b>

线性运算（加法/减法、数乘、线性组合）见 <mention url="https://app.notion.com/p/1e03d2854726806896ccf261d0f80add">Gas Linear Combination & Gas Calculate & Volume Mix</mention>。

### <b>VDB Combine SDF Union</b>

<b>SDF Union (并集)</b>:

- 当对两个 SDF 网格（例如，一个代表水杯，一个代表流体）进行并集操作时，最简单的实现是取两个 SDF 值的<b>最小值</b>：<code>new_sdf = min(sdf_cup, sdf_fluid)</code>。
- <b>平滑并集 (Smooth Union)</b>: 为了在两个物体接触的边缘获得平滑的弧度，而不是尖锐的交界，可以使用平滑最小值函数 (Smooth Minimum)。一个常用的公式是：<br />smin(a,b,k)=21(a+b−(a−b)2+k2)<br />其中 <code>k</code> 是一个平滑因子，<code>k</code> 越大，过渡区域就越平滑、弧度越大。OpenVDB 的 <code>vdb::tools::sdfUnion()</code> 函数提供了执行这种平滑操作的选项。
  <image />

<b>Resample (重采样)</b>:

- <b>目的</b>: 保证精度一致性。在进行变形、融合或从其他软件导入 VDB 时，不同区域的体素分辨率或细节层次可能会不均匀。<code>resample</code> 操作可以将一个 VDB 网格中的数据转移到一个具有不同变换或体素大小的新网格中。

<p />

<b>距离场（Distance Field）上的布尔运算</b>

<table>
<tr>
<td>
布尔运算
</td>
<td>
距离场的运算符
</td>
<td>
备注（符号含义）
</td>
</tr>
<tr>
<td>
并集 (Union)
</td>
<td>
$D_{0\cup 1}=\min(D_0, D_1)$
</td>
<td>
取较小距离──离任一物体更近的位置
</td>
</tr>
<tr>
<td>
交集 (Intersection)
</td>
<td>
$D_{0\cap 1}=\max(D_0, D_1)$
</td>
<td>
取较大距离──只有同时靠近两物体的位置才为负
</td>
</tr>
<tr>
<td>
差集 (Difference)
</td>
<td>
$D_{0\setminus 1}=\max(D_0, -D_1)$
</td>
<td>
先把被减物体反相，再做交集
</td>
</tr>
</table>
</content>
</page>
