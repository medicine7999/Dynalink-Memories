<!-- notion-backup | exported 2026-12-23T06:43:37Z | id 1ee3d285472680449fa6c62c4e831ff5 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5 as of 2026-10-22T13:47:15.007Z:
<page url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-807a-9ea8-007a2827430e">
<page-discussions discussion-count="1" url="pageDiscussions://1ee3d285-4726-8044-9fa6-c62c4e831ff5">
<example-discussions>
<discussion id="discussion://1ee3d285-4726-8044-9fa6-c62c4e831ff5/1ee3d285-4726-8044-9fa6-c62c4e831ff5/cda3d285-4726-8283-8953-837e90b80bc3" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2123d285-4726-80b1-b4ab-001d42067401" url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5?d=cda3d285472682838953837e90b80bc3&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-14T17:33:01.608Z">stick on collision 通过逐步降低切线方向的速度，使粒子速度接近表面速度</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5","分类":"边界与碰撞约束","名称":"Stick on collsion（Flip）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-807a-9ea8-007a2827430e","name":"deforming_object","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/9fe5a6d8-024b-465a-978d-e6bebb300fdc/deforming_object.svg"}}</iconMetadata>
<content>
所属锚点：<mention url="https://app.notion.com/p/1e53d285472680279da0e9e2d079dfd2">Gas Enforce Boundary（边界条件：直接改格点值）</mention>（本页是边界条件里的“切向旋钮”：在 Free-slip 和 No-slip 之间连续调节）

相关：Vellum/POP 里同名但不同机制的 <mention url="https://app.notion.com/p/1f03d285472680e083c8c4fc846b8459">Stick-on-Collision / Sliding（Vellum）</mention>

## 1. 关键输入

<table>
<tr>
<td>
Bind/Global
</td>
<td>
含义
</td>
<td>
典型来源
</td>
</tr>
<tr>
<td>
<b>vel</b> (bind4)
</td>
<td>
粒子 / FLIP voxel 当前速度 <code>v</code>
</td>
<td>
<code>@v</code>
</td>
</tr>
<tr>
<td>
<b>collisionvel</b> (bind2)
</td>
<td>
遇撞体表面速度 <code>v_surf</code>
</td>
<td>
<code>@collisionvel</code> (由 SOP Solver 或 RBD 推送)
</td>
</tr>
<tr>
<td>
<b>collisiongrad</b> (bind3, bind5)
</td>
<td>
SDF ∇Φ，亦即未归一化法线
</td>
<td>
<code>@collisiongrad</code>
</td>
</tr>
<tr>
<td>
<b>stickuserdist / stickscale / stickbias…</b> (volumevopglobal1)
</td>
<td>
Gas Stick On Collision microsolver 写入的体素字段，用来控制衰减速度和粘附深度
</td>
<td></td>
</tr>
</table>

## 2. 速度分解与重组

<quote>
rel = v − v\_surf

<b>n  = normalize(∇Φ)</b>

<b>v\_N = (rel·n)\*n</b> （法向分量）

<b>v\_T = rel − v\_N</b> （切向分量）
</quote>

<table>
<tr>
<td>
节点流程
</td>
<td>
数学对应
</td>
<td>
说明
</td>
</tr>
<tr>
<td>
<b>subtract</b> → <code>stick_correction_vel</code>
</td>
<td>
<code>rel</code>
</td>
<td>
相对速度
</td>
</tr>
<tr>
<td>
<b>normalize1</b>
</td>
<td>
<code>n</code>
</td>
<td>
获得单位法线
</td>
</tr>
<tr>
<td>
<b>dot2</b> + <b>multiply (normal\_component)</b>
</td>
<td>
<code>v_N</code>
</td>
<td>
法向投影
</td>
</tr>
<tr>
<td>
<b>subtract (tangent\_component)</b>
</td>
<td>
<code>v_T</code>
</td>
<td>
余量即切向
</td>
</tr>
<tr>
<td>
<b>multiply3</b>
</td>
<td>
<code>v_N * normalscale</code>
</td>
<td>
一般保持 1；若想做反弹/穿透修正可调高
</td>
</tr>
<tr>
<td>
<b>multiply4</b>
</td>
<td>
<code>v_T * tangentscale</code>
</td>
<td>
<b>核心：随时间/距离逐步减小</b>
</td>
</tr>
<tr>
<td>
<b>add1</b>
</td>
<td>
<code>v_N' + v_T'</code>
</td>
<td>
得到缩放后的相对速度
</td>
</tr>
<tr>
<td>
<b>multiply1</b> + <b>bind5 (再取法线)</b>
</td>
<td>
<code>+ v_surf</code>
</td>
<td>
合并回世界速度并写回
</td>
</tr>
</table>

## 3. “逐步降低切线速度”怎么做？

1. <b>距离依赖</b>
   - <code>stickuserdist</code> → <b>negate1</b> → <b>fit1</b> → <code>stickbias</code> (ramp)
     <p>
     将 <i>距离 d = \|Φ\|</i> 映射到 \[0, 1\]，越贴近表面越接近 0。
     </p>
2. <b>历史递增</b>
   - <b>twoWay3 / twoWay4</b> 读取上一步缓存的 <code>stickscale</code>、<code>stickusercells</code>，取 <i>min</i>／<i>max</i>，保证粘附比例只会增大不会突然减小，模拟“越贴越黏”。
3. <b>最终切向缩放因子</b>
   ```txt
   tangentscale = lerp(1, stickmin, bias)      // multiply2
   tangentscale *= userParm                    // parm1 → twoWay1

   ```

   - <code>stickmin</code>：允许的最小切向比例（越小越黏）
   - <code>bias</code>：距表面随 ramp 推移
   - <code>userParm</code>：额外场或 slider（黄色 parm1）

   <p>
   整个结果随 <b>时间步</b> 被框架累积，因此多步之后 <code>tangentscale → 0</code>，粒子最终速度与表面速度一致，实现 Sticky。
   </p>

## 4. 用 VEX 写成一句话

```c
vector rel = v - collisionvel;
vector n   = normalize(collisiongrad);
vector vN  = dot(rel,n)*n;
vector vT  = rel - vN;

float d        = abs(stickuserdist);
float bias     = fit(clamp(d,0,stickmaxdist), 0, stickmaxdist, 0, 1);
float tScale   = lerp(1.0, stickmin, bias) * userparm;
vector newRel  = vN + tScale * vT;

v = collisionvel + newRel;

```

## 5. 可微调的地方

<table>
<tr>
<td>
参数
</td>
<td>
物理意义
</td>
<td>
典型值
</td>
</tr>
<tr>
<td>
<b>stickmin</b>
</td>
<td>
静摩擦极限（0 = 完全粘，>0 保留少量滑动）
</td>
<td>
0 – 0.2
</td>
</tr>
<tr>
<td>
<b>stickmaxdist</b>
</td>
<td>
作用深度（m 或 voxel）
</td>
<td>
2 – 4 voxel
</td>
</tr>
<tr>
<td>
<b>normalscale</b>
</td>
<td>
法向修正（>1 会弹离）
</td>
<td>
1
</td>
</tr>
<tr>
<td>
<b>userParm</b>
</td>
<td>
贴图或 SOP 遮罩
</td>
<td>
0–1
</td>
</tr>
</table>

### 常见问题

- <b>穿透/爆跳</b>：<code>collisionvel</code> 不连续或 <code>collisiongrad</code> 太粗糙，可在外层先用 Volume Sample+Smooth。
- <b>切向停不下来</b>：确认 <code>twoWay</code> 节点的 prev input 链接正确，或用 <code>rel *= pow(tangentscale, substep)</code> 强制指数衰减。
- <b>想做“黏一会儿再滑走”</b>：反向把 <code>tangentscale</code> 先压到 0，然后随时间插值回 1。

<p />

这样，“stick on collision” 就通过 <b>在每个子步逐次缩小切向相对速度</b> 把粒子速度粘到表面速度；法向分量不被削弱，确保粒子不会持续内穿。希望这份拆解能帮你快速改 / 重写自己的 VOP！
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1ee3d285-4726-8044-9fa6-c62c4e831ff5/1ee3d285-4726-8044-9fa6-c62c4e831ff5/cda3d285-4726-8283-8953-837e90b80bc3" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2123d285-4726-80b1-b4ab-001d42067401" url="https://app.notion.com/p/1ee3d285472680449fa6c62c4e831ff5?d=cda3d285472682838953837e90b80bc3&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-14T17:33:01.608Z" by-you="true">stick on collision 通过逐步降低切线方向的速度，使粒子速度接近表面速度</comment>
</discussion>
</discussions>
