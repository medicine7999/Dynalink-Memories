<!-- notion-backup | exported 2026-12-23T06:41:11Z | id 21a3d285472680fbbd36d41e7744fc5d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21a3d285472680fbbd36d41e7744fc5d as of 2026-05-18T03:11:56.112Z:
<page url="https://app.notion.com/p/21a3d285472680fbbd36d41e7744fc5d" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21a3d285472680fbbd36d41e7744fc5d","分类":"ocean layer","名称":"<b>Ocean Guiding Volume（maintain输入到dop）</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
1. <b>从 SOP 导入</b>
   - <code>guidingsurface</code>、<code>guidingsink</code>、<code>guidingvel</code> 等卷由 <b>Ocean Source / Guided Ocean Layer</b> 节点在 SOP 层预先生成。
   - <b>Gas Match Field</b> + <b>SOP Solver</b> 组合，每帧把这些卷同步到 DOP，并保证同名字段（Field）在 DOP 中存在。([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gasguidingvolume.html?utm_source=chatgpt.com))
2. <b>交并集 & 权重计算</b>
   - <b>Gas Linear Combination</b> 做并集 / 差集，得到最终 <b>guidingcollision</b>。
   - <b>Gas SDF to Fog</b> ➜ <b>Gas Limit</b> 把 <code>guidingsurface</code> 转为 <b>guidingweights</b>（0-1 fog），作为后续速度混合的权重。
3. <b>速度与粘附</b>
   - <code>guidingvel</code> 经 <b>Gas Match Field</b> 进入 DOP。
   - <b>Gas Stick On Collision</b> 用 <code>guidingweights</code> 把粒子速度黏向 <code>guidingvel</code>，在表面附近实现“贴合海面”。([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gasguidingvolume.html?utm_source=chatgpt.com))
4. <b>粒子清理</b>
   - <b>guidingsink</b> 通过 <b>Enable Solver → POP Kill</b>（或直接由 FLIP Solver 参数 <i>Sink Surface</i>）删除海面以下过深的粒子，保持薄层性能。([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gasguidingvolume.html?utm_source=chatgpt.com))
5. <b>FLIP Solver 端口</b>
   - 在 <i>Collisions \| Fields for Solver</i> 中，把默认的 <code>collision</code>, <code>collisionvel</code>, <code>collisionweights</code> 改成 <code>guidingcollision</code>, <code>guidingvel</code>, <code>guidingweights</code>，再把 <i>Source Surface</i> / <i>Sink Surface</i> 关联到 <code>guidingsurface</code> / <code>guidingsink</code>。这样求解器就真的用上这些“指导”字段了。([sidefx.com](https://www.sidefx.com/ja/docs/houdini/nodes/dop/gasguidingvolume.html?utm_source=chatgpt.com))

---

<table>
<tr>
<td>
字段名
</td>
<td>
类型
</td>
<td>
典型生成节点
</td>
<td>
作用 & 细节
</td>
</tr>
<tr>
<td>
<b>guidingsurface</b>
</td>
<td>
surface field (SDF)
</td>
<td>
<code>oceansource</code> → <i>Surface Volume</i>
</td>
<td>
0 值处是期望的海面。合并进 <code>guidingcollision</code> 后，相当于在 FLIP 内部生成“隐形碰撞体”，保证粒子始终贴着频谱海面起伏。
</td>
</tr>
<tr>
<td>
<b>guidingcollision</b>
</td>
<td>
collision field (SDF)
</td>
<td>
<code>union_guiding_collision</code>
</td>
<td>
把原场景碰撞 SDF 与 <code>guidingsurface</code> 合并的结果；是最终写回 FLIP Solver 的碰撞表面。
</td>
</tr>
<tr>
<td>
<b>guidingsink</b>
</td>
<td>
sink field (SDF)
</td>
<td>
<code>oceansource</code> → <i>Sink Volume</i>
</td>
<td>
定义一个比 <code>guidingsurface</code> 更深的“裁剪面”。进入此 SDF 负侧的粒子会被杀掉，防止模拟域里出现厚实水体。
</td>
</tr>
<tr>
<td>
<b>guidingweights</b>
</td>
<td>
weight field (fog, 0-1)
</td>
<td>
<code>compute_guiding_surface_weights</code>→ <code>threshold_guiding_surface_weights</code>
</td>
<td>
由 <code>guidingsurface</code> 的距离场转换得到，值在海面附近接近 1，远离时趋向 0。控制 <code>guidingvel</code> 与粒子实际速度的混合比例，也被 <code>stick_on_guiding_surface</code> 用来决定“粘度”强度。
</td>
</tr>
<tr>
<td>
<b>guidingvel</b>
</td>
<td>
velocity field (vector)
</td>
<td>
<code>oceansource</code> → <i>Velocity Volume</i>
</td>
<td>
来自频谱的理论海面速度。通过 <code>guidingweights</code> 插值后写入粒子，确保大尺度波形与细节白水能够同步。
</td>
</tr>
</table>

- <i>surface</i> = 给“海面形状”
- <i>collision</i> = 拿去做“碰撞墙”
- <i>sink</i> = 删深层粒子
- <i>weights</i> = 调混合比例
- <i>vel</i> = 贴频谱速度

## 3 典型参数对照（速查）

<table>
<tr>
<td>
FLIP Solver 面板
</td>
<td>
建议字段名
</td>
</tr>
<tr>
<td>
<b>Collision Surface</b>
</td>
<td>
<code>guidingcollision</code>
</td>
</tr>
<tr>
<td>
<b>Collision Velocity</b>
</td>
<td>
<code>guidingvel</code>
</td>
</tr>
<tr>
<td>
<b>Collision Weights</b>
</td>
<td>
<code>guidingweights</code>
</td>
</tr>
<tr>
<td>
<b>Source Surface</b>
</td>
<td>
<code>guidingsurface</code>
</td>
</tr>
<tr>
<td>
<b>Sink Surface</b>
</td>
<td>
<code>guidingsink</code>
</td>
</tr>
</table>

这样设置后，压力投影 / 粘度步会把海面 SDF & 速度当成“动态碰撞”，其余步骤仍用旧字段，兼顾稳定性和真实感。([sidefx.com](https://www.sidefx.com/docs/houdini/nodes/dop/gasguidingvolume.html?utm_source=chatgpt.com))

<p>
 <b>Ocean Source SOP</b> 输出的 <i>surface field (SDF)</i> 并不是拿来替代 FLIP Solver 每子步从粒子 P2G 重建的“瞬时 surface”。它扮演的是外部 <b>目标场／边界场</b> 的角色，用来<b>持续喂给 DOP</b>（通过 <i>Volume Source/Gas Guiding Volume</i>）
</p>

## Maintain”端口＝持续边界条件

Ocean Source 的 <b>Maintain 输出</b> 每帧重新评估频谱并生成：

<table>
<tr>
<td>
体场
</td>
<td>
用途
</td>
<td>
DOP 节点
</td>
</tr>
<tr>
<td>
<b>surface</b> (SDF)
</td>
<td>
<b>边界层 particle sink/source</b>：把跑出边界的小粒子删除，把缺水区重新补粒子；也给薄层一个“看不见的碰撞底”
</td>
<td>
<i>Volume Source DOP</i>（Mode=Copy）([sidefx.com](https://www.sidefx.com/docs/houdini/shelf/guidedoceanlayer.html))
</td>
</tr>
<tr>
<td>
<b>vel.(x/y/z)</b>
</td>
<td>
将频谱波速、剪切流注入 FLIP 网格，避免波能衰减
</td>
<td>
<i>Gas Guiding Volume DOP</i> 或 POP Advect By Volumes([sidefx.com](https://www.sidefx.com/docs/houdini/shelf/guidedoceanlayer.html))
</td>
</tr>
</table>

<p />

<image source="../assets/21a3d285472680fbbd36d41e7744fc5d/image.png" />

<p />
</content>
</page>
