<!-- notion-backup | exported 2026-12-23T11:36:30Z | id 2953d285472680c0ababdf9c118739cb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2953d285472680c0ababdf9c118739cb as of 2026-11-11T07:47:25.356Z:
<page url="https://app.notion.com/p/2953d285472680c0ababdf9c118739cb" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2953d285472680c0ababdf9c118739cb","分类":"稀疏·GPU·性能","名称":"从sparse pyro看数值工具的进化","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
自 Houdini 18 起，SideFX 将 Pyro 研发重心转向 Sparse Solver，底层数据结构由 Dense grid 改用 tile-based sparse grid，直到 Houdini 20 默认 Pyro已更换为 Sparse。

## Sparse Pyro的特性

### 数据结构

Sparse Volume 使用 <b>分层体素树</b> tile-based sparse grid的结构：

```txt
Root
 └─ Internal Nodes (不同层级，按区域划分)
     └─ Leaf Nodes (例如 8×8×8 体素)
         └─ 存储实际的体素值
```

### 自适应的活动区域

- Sparse 求解只在活跃区计算
- OpenVDB/Sparse 里典型的激活粒度是 <b>leaf 级别（例如 8×8×8 体素）</b>。
- <b>空区域</b>：整块（leaf node）为空或背景值 → 不分配内存。
- <b>非空区域</b>：才分配 leaf node 存储实际数据。
- 通过分层索引（块→叶节点→体素
- 这种结构使得一个 1024³ 体积中，若仅 10% 区域有烟或火，只需 ≈ 10% 的内存。

### 场景案例

火把 / 炉火：烟体积局限在小范围内，火焰占流体框的比例小

导弹烟雾拖尾：流体框随火箭移动

森林燃烧 ：火区分布分散，<b>空区域（0区域）</b>多

爆炸 / 爆云 / 火球：爆炸范围光，流体框可自适应边界

## Sparse相对Dense的改进

<table header-row="true">
<colgroup>
<col />
<col width="194.58334350585938" />
<col />
</colgroup>
<tr>
<td></td>
<td>
Dense Volume 的缺陷
</td>
<td>
Sparse 的解决方案
</td>
</tr>
<tr>
<td>
<b>内存模型</b>
</td>
<td>
Dense 体积为整个流体框分配内存，即使 90% 是空的。例如一个 1024³ 的容器，哪怕只有中心 10% 有density场。
</td>
<td>
只储存非空块/分层管理体素
</td>
</tr>
<tr>
<td>
<b>计算区域</b>
</td>
<td>
每帧 advection、diffusion、pressure projection 都会对整个场迭代，即便空区域没有数据。
</td>
<td>
自适应容器动态扩展，只算激活的区域
</td>
</tr>
<tr>
<td>
<b>I/O 格式</b>
</td>
<td>
输出<code>.bgeo.sc</code>磁盘缓存高
</td>
<td>
可直接输出<code>.vdb</code>
</td>
</tr>
<tr>
<td>
<b>开发状态</b>
</td>
<td>
停滞
</td>
<td>
持续更新
</td>
</tr>
</table>

## Dense 仅剩的用途

- SideFX 文档（Sparse vs Dense ）："Use dense mode only if your gas occupies the whole simulation container or if velocity values are needed beyond the areas where visible smoke exists."
- ILM特效师："You may still choose to sim on a dense grid occasionally especially if you care about velocities outside of the density."
- 导出完整的速度场，用于<code>pop advect by volume</code> 等

目前来说，dense 仅仅成为了sparse pyro的一个模式，只需要改动一下允许每个leaf node都坐计算就可以了。

这也是为什么切换一个sparse到dense，而sop pyro内部仍然是sparse pyro的原因，因为整个都被塌缩进新的pyro solver中了，没有不被塌缩的结构，没有值得保留的独特部分。
</content>
</page>
