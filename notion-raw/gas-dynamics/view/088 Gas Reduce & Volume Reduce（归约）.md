<!-- notion-backup | exported 2026-12-23T11:39:03Z | id 1e53d285472680e38744c06b8d77b6cb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb as of 2026-11-04T04:17:56.983Z:
<page url="https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-80e3-8744-c06b8d77b6cb">
<example-discussions>
<discussion id="discussion://1e53d285-4726-80e3-8744-c06b8d77b6cb/1e53d285-4726-80e3-8744-c06b8d77b6cb/5373d285-4726-82c3-aec0-03278dacc37c" comment-count="1" resolved="false" type="comment" context="page">
<comment id="24a3d285-4726-8090-b183-001db9df9ef3" url="https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb?d=5373d285472682c3aec003278dacc37c&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-09T22:14:49.144Z">attribute promote volume reduce</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb","分类":"场运算与滤波","名称":"Gas Reduce & Volume Reduce（归约）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
归约（reduction）将 N 个标量 $\{x_i\}_{i=1}^{N} $映射为单一统计量 $r=f(\{x_i\})$

Gas Reduce 提供多种统计方法，用于将体素场属性压缩为单个标量值。以下是各种统计模式的详细说明：

### 最大/最小值统计

<table>
<tr>
<td>
<b>模式</b>
</td>
<td>
<b>适用场景</b>
</td>
</tr>
<tr>
<td>
Maximum
</td>
<td>
获取场中的最高值
</td>
</tr>
<tr>
<td>
Minimum
</td>
<td>
获取场中的最低值
</td>
</tr>
<tr>
<td>
Maximum of Absolute
</td>
<td>
获取绝对值最大的数值
</td>
</tr>
<tr>
<td>
Minimum of Absolute
</td>
<td>
获取绝对值最小的数值
</td>
</tr>
</table>

### 平均值统计

<table>
<tr>
<td>
<b>模式</b>
</td>
<td>
<b>适用场景</b>
</td>
</tr>
<tr>
<td>
Average
</td>
<td>
计算全场平均值
</td>
</tr>
<tr>
<td>
Median
</td>
<td>
中间值
</td>
</tr>
<tr>
<td>
Percentile
</td>
<td>
获取特定百分位的值（95%置信区间等）
</td>
</tr>
</table>

### 累加统计

<table>
<tr>
<td>
<b>模式</b>
</td>
<td>
<b>适用场景</b>
</td>
</tr>
<tr>
<td>
Sum
</td>
<td>
计算总量
</td>
</tr>
<tr>
<td>
Sum of Absolute
</td>
<td>
计算绝对值总和
</td>
</tr>
<tr>
<td>
Sum of Squares
</td>
<td>
计算平方和
</td>
</tr>
<tr>
<td>
Root Mean Square
</td>
<td>
计算均方根
</td>
</tr>
</table>

<p />

### 归约节点对照

| 节点 | 面对的数据 | 归约方式 |
| --- | --- | --- |
| Volume Reduce（SOP） | 规则网格，<code>UT_VoxelArray</code> 按 16³ 分 tile | 通常针对整个场做积分或极值寻找 |
| Gas Reduce（DOP） | 规则网格，<code>SIM_RawField</code> 内部持有 <code>UT_VoxelArrayF</code> | 与 Volume Reduce 同一类运算，放进子步循环 |
| Attribute Promote | 拓扑结构 | 先查“哪些点属于这个面”（查找表，Indexing），再基于隶属关系做局部聚合 |

### Attribute Promote

- 具体归约函数包括：Maximum、Minimum、Average、RMS、Mode、Median、Sum 等，每个分量独立处理。
- 将 <code>Point</code> 属性提升为 <code>Detail</code> 属性，本质上就是对属性的全集进行映射。

### Volume Reduce 与 Gas Reduce 的关系

两者在数值上执行同一类归约，但不是共用同一个节点内核。共用的是数据容器和一部分泛型运算：Gas 端有 <code>GAS_Reduce</code>、<code>GAS_ReduceLocal</code>，<code>SIM_RawField</code> 另有 <code>reduceOp()</code>，支持 REDUCE\_MAX、REDUCE\_MIN、REDUCE\_AVERAGE 等。SOP 计算一次，DOP 放进子步循环。依据见 <mention url="https://app.notion.com/p/40d3d28547268188826ff1e3d6e0e0e0">数据栈：模拟状态 → 字节</mention> 第 10 节。

核对修正：原归约笔记写“Gas Reduce 是 Volume Reduce 共用的算子”，已按第 10 节改正。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-80e3-8744-c06b8d77b6cb/1e53d285-4726-80e3-8744-c06b8d77b6cb/5373d285-4726-82c3-aec0-03278dacc37c" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="24a3d285-4726-8090-b183-001db9df9ef3" url="https://app.notion.com/p/1e53d285472680e38744c06b8d77b6cb?d=5373d285472682c3aec003278dacc37c&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-09T22:14:49.144Z" by-you="true">attribute promote volume reduce</comment>
</discussion>
</discussions>
