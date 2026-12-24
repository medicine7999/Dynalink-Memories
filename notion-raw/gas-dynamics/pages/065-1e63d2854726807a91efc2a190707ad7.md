<!-- notion-backup | exported 2026-12-23T11:36:34Z | id 1e63d2854726807a91efc2a190707ad7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7 as of 2026-10-22T13:47:17.676Z:
<page url="https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<page-discussions discussion-count="1" url="pageDiscussions://1e63d285-4726-807a-91ef-c2a190707ad7">
<example-discussions>
<discussion id="discussion://1e63d285-4726-807a-91ef-c2a190707ad7/1e63d285-4726-807a-91ef-c2a190707ad7/25d3d285-4726-83f9-a2f6-83a2f916de20" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2143d285-4726-80c6-ad99-001df65194e4" url="https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7?d=25d3d285472683f9a2f683a2f916de20&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-16T17:53:05.048Z">将严格的 Poisson 求解器边界条件与简单的几何推回相结合，就能让液体既守恒体积又不穿墙。理解权值在泊松矩阵中的作用，才能理解 Flip / Pyro / Viscosity 等解算器中"Collisions"页签的参数。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7","分类":"边界与碰撞约束","名称":"Collision Pipleline","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
所属锚点：<mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention>。注：下面说 Gas Enforce Boundary 实现 No-Slip / Free-Slip 不够准确。它默认是把碰撞体素直接赋值（接近 No-slip），开 Velocity Enforcement 后是“只拦流入”的单侧条件；Free-slip 主要靠压力投影实现。

<ul>
<li>
Gas Build Collision Mask  输出 <code>collision</code> (SDF) + <code>collisionvel</code> 
</li>
<li>
Gas SDF to Fog 将 <code>collision</code> SDF 转换为 0-1 的 <code>collision weight</code>（<mention url="https://app.notion.com/p/2123d2854726802685c7ec97ce7699b3">Gas SDF to Fog</mention>）
</li>
<li>
Gas Enforce Boundary 将<code>collisionvel</code> 写入流体速度，将碰撞体内部速度置零以实现 No-Slip / Free-Slip 条件
</li>
<li>
Gas Project Non-Divergent 在解泊松方程时将 <code>collisionweight</code> 乘入系数矩阵，使解算器无视碰撞体内部体素，同时在边界产生正确压力梯度surface pressure，最终将粒子推离碰撞体
</li>
<li>
（可选） Gas Collision Detect 粒子碰撞检测进行穿透修正。
</li>
</ul>

<table>
<tr>
<td>
模块
</td>
<td>
责任
</td>
<td>
Micro solver
</td>
</tr>
<tr>
<td>
<b>场构建 (Build)</b>
</td>
<td>
生成 <code>collision，collisionvel</code>, <code>collisionweight</code>
</td>
<td>
Gas Build Collision Mask/Gas SDF to Fog
</td>
</tr>
<tr>
<td>
<b>速度约束 (Velocity Enforcement)</b>
</td>
<td>
令速度满足 no-penetration/no-slip
</td>
<td>
Gas Enforce Boundary 
</td>
</tr>
<tr>
<td>
<b>压力投影 (Pressure Solve)</b>
</td>
<td>
用泊松方程消除穿透、保持不可压
</td>
<td>
Gas Project Non-Divergent
</td>
</tr>
<tr>
<td>
<b>粒子修正 (Particle Collision)</b>
</td>
<td>
把仍在固体内的粒子弹出/反射
</td>
<td>
Gas Collision Detect
</td>
</tr>
</table>

<p />

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e63d285-4726-807a-91ef-c2a190707ad7/1e63d285-4726-807a-91ef-c2a190707ad7/25d3d285-4726-83f9-a2f6-83a2f916de20" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2143d285-4726-80c6-ad99-001df65194e4" url="https://app.notion.com/p/1e63d2854726807a91efc2a190707ad7?d=25d3d285472683f9a2f683a2f916de20&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-16T17:53:05.048Z" by-you="true">将严格的 Poisson 求解器边界条件与简单的几何推回相结合，就能让液体既守恒体积又不穿墙。理解权值在泊松矩阵中的作用，才能理解 Flip / Pyro / Viscosity 等解算器中"Collisions"页签的参数。</comment>
</discussion>
</discussions>
