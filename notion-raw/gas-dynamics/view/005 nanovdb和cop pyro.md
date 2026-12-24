<!-- notion-backup | exported 2026-12-23T06:39:38Z | id 4013d2854726811cbf2ac4ad32c644d1 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1 as of 2026-10-31T08:05:48.924Z:
<page url="https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1">
<page-discussions discussion-count="4" url="pageDiscussions://4013d285-4726-811c-bf2a-c4ad32c644d1">
<example-discussions>
<discussion id="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4" comment-count="1" resolved="false" type="comment" context="inline" text-context="一、块级稀疏，不是逐...8³ = 512)。">
<comment id="4093d285-4726-8057-ad36-001dab113640" url="https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1?d=4093d285472680b8b592001c91cd04f4&amp;pvs=42#905c9d28867d40dc9022d1d10a444e01" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-30T20:47:54.077Z">这其实是个正确的废话，leafnode都是8乘8乘8，然后按照leafnode再去搭建一层internal，再搭第二个层internal，以leafnode为最小单位建立三层索引查询机制</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1","分类":"稀疏·GPU·性能","名称":"nanovdb和cop pyro","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## <span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/eed249f1-3a21-4f81-a291-ca2be2554164/4093d285-4726-80b8-b592-001c91cd04f4">一、块级稀疏，不是逐体素稀疏</span>

<span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/54b2b86c-a7f8-4c15-8078-d59012e748d9/4093d285-4726-80b8-b592-001c91cd04f4">在 </span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/54b2b86c-a7f8-4c15-8078-d59012e748d9/4093d285-4726-80b8-b592-001c91cd04f4"><code>Pyro Activate</code></span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/54b2b86c-a7f8-4c15-8078-d59012e748d9/4093d285-4726-80b8-b592-001c91cd04f4"> 和 </span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/54b2b86c-a7f8-4c15-8078-d59012e748d9/4093d285-4726-80b8-b592-001c91cd04f4"><code>Pyro Block Begin</code></span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/54b2b86c-a7f8-4c15-8078-d59012e748d9/4093d285-4726-80b8-b592-001c91cd04f4"> 的文档里：</span>

> <span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/3a95acd9-75a3-4277-8eae-5d25060ceba6/4093d285-4726-80b8-b592-001c91cd04f4">"The solve only occurs where voxels are active... Activation is done at the "leaf" level, which are blocks of </span><b><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/3a95acd9-75a3-4277-8eae-5d25060ceba6/4093d285-4726-80b8-b592-001c91cd04f4">8×8×8 voxels</span></b><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/3a95acd9-75a3-4277-8eae-5d25060ceba6/4093d285-4726-80b8-b592-001c91cd04f4">."</span>

<span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4">8³ = 512 个体素是 VDB 树里 </span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4"><code>LeafNode</code></span><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4"> 的默认尺寸。OpenVDB 的经典配置是 5-4-3 分支：Root → Internal(32³) → Internal(16³) → </span><b><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4">Leaf(8³ = 512)</span></b><span discussion-urls="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4">。</span>

对比一下 DOP sparse：

> "For efficiency, active regions come in full tiles. A full tile is a <b>16x16x16</b> chunk of voxels"

|  | 最小激活单位 | 对应 VDB 层级 |
| --- | --- | --- |
| DOP sparse | 16³ | 第二层 InternalNode |
| <b>COP Pyro</b> | <b>8³ = 512</b> | \*\*LeafNode（原生）\*\* |

COP 这套直接下沉到了 <b>VDB 原生的 leaf 粒度</b>。这个数字本身就是强证据——它说明这不是"Houdini 自己发明的稀疏抽象"，而是贴着 VDB 数据结构本身的叶级稀疏。

---

## 二、为什么块级稀疏能喂饱 GPU

因为 GPU 不怕"稀疏"，<b>GPU 怕的是指针追踪</b>。

OpenVDB 是树状指针结构（B+ tree），CPU 上跑很好，但丢到 GPU 上就是灾难：分支密集、缓存未命中、每个线程各走各的分支，SIMD 直接崩掉。

而 leaf 内是 <b>512 个连续排列的体素</b>——这是一块完美的密集数组。于是计算可以这么组织：

```javascript
索引表（活跃 leaf 列表）
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐     ┌─────────┐     ┌─────────┐
   │ leaf    │     │ leaf    │     │ leaf    │
   │ 8×8×8   │     │ 8×8×8   │     │ 8×8×8   │
   │ =512线程 │     │ =512线程 │     │ =512线程 │
   │ 密集SIMD │     │ 密集SIMD │     │ 密集SIMD │
   └─────────┘     └─────────┘     └─────────┘
        ✗ 跳过            ✗ 跳过        （非活跃 leaf 根本不调度）
```

块内密集 → SIMD 满载；块间稀疏 → 非活跃 leaf 直接不进调度。两个诉求同时满足。

这就是为什么粒度必须是"块"而不是"体素"：逐体素稀疏对 GPU 是毒药，而 8³ 块刚刚好——512 个线程一个 wavefront 吃掉。

---

## 三、最精妙的一笔：拓扑更新被做成了显式操作

这里有个绕不开的矛盾。GPU 友好的稀疏表示（线性化、无指针、连续 buffer）有个致命弱点——<b>它是只读的</b>。

NanoVDB 源码注释里写得很直白：

> "NanoVDB (by design) is a <b>read-only</b> sparse GPU (and CPU) friendly data structure intended for applications like rendering and collision detection."

NVIDIA 技术博客同样说它是 "compacted, linearized, <b>read-only</b> representation"。中文资料总结的最大局限也是"无法修改数据的拓扑结构"。

\*\*那你怎么做流体模拟？\*\* 流体的激活区每帧都在变——烟在扩散、火在蹿、涡在卷。拓扑必须动态。

答案就藏在 <code>Pyro Configure</code> 那个"为什么在 block 外面"的解释里——我之前引用过，现在才读出它真正的分量：

> "this node is outside of the Pyro block because <b>activation is expensive</b> and can typically be done <b>once per substep</b>, not every time you source something."

<b>把拓扑更新从"每帧每步隐式发生"变成"显式的、成批的、可节流的独立操作"。</b>

对比 DOP：那边是 <code>Gas Build Occupancy Mask</code> 每帧重建 active field，全 tile 重建——这在指针树结构上是廉价的，但在线性化结构上意味着<b>整个 buffer 重排</b>，极其昂贵。

COP 这套的解法：既然线性化结构不适合就地改拓扑，那就<b>把改拓扑变成一等公民节点</b>（<code>Pyro Configure</code> / <code>Pyro Activate</code> / <code>Pyro Activate 2.0</code>），让它按 substep 节流，而不是每帧偷偷做。

还有个佐证：<code>Pyro Configure</code> 有个 <code>Origin</code> 参数，注释是 "Because VDBs are sparse, their origin is often immaterial... There is also currently a <b>8192 maximum resolution</b>"。<b>固定的最大分辨率 + 可调原点</b>——这是有界平铺布局的特征，不是无限稀疏树的特征。

所以整套设计是：<b>用"块级 + 线性化 + 显式节流更新"，换取了 GPU 上的动态稀疏。</b>

---

## 四、那隐式曲面到底解决了什么

它解决的是<b>碰撞体不能转 SDF</b>的问题，但这跟稀疏性有个<b>间接协同</b>，所以你的直觉不算全错。

传统路子：碰撞几何 → 体素化成 SDF → 每帧随动画重建。在 GPU 上这一步很痛，而且一个 dense 的 SDF 体积会<b>强迫碰撞区域周围大片激活</b>，把稀疏性糟蹋掉。

<code>Pyro Collision Shape</code> 生成的是<b>代表 implicit surface 的点</b>，解析表达、按需求值，<b>根本不预烘焙成体素</b>。于是：

- 不用体素化
- 不用每帧重建 SDF
- 不强迫激活额外区域

所以它确实<b>帮 sparse 省下了本该被 SDF 吃掉的那部分激活</b>。但这是优化，不是前提——没有它，sparse 照样成立，只是碰撞会变贵。

官方把 implicit collisions 和 "production ready" 绑在一起说，恰恰说明<b>它是临门一脚，不是地基</b>：

> "The GPU Pyro FX tools in Copernicus are production ready, matching SOP and DOP capabilities while enabling faster, GPU-native workflows using implicit surfaces."

---

## 一句话收束

<b>GPU + sparse 的秘诀不在碰撞，在粒度与布局</b>：以 VDB 原生 leaf（8³=512）为最小单位，块内密集喂饱 SIMD，块间用索引跳过；结构上用线性化无指针布局消除 GPU 的 pointer chasing 痛点；再把拓扑更新从隐式每帧重\_BUILD 变成显式的、按 substep 节流的独立节点，绕开线性结构"只读"的死穴。

<code>Pyro Configure</code> 待在 block 外面，不是 UI 洁癖，是这套架构的核心妥协——<b>在只读的 GPU 友好结构里，为动态拓扑留出的一个受控出口</b>。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://4013d285-4726-811c-bf2a-c4ad32c644d1/905c9d28-867d-40dc-9022-d1d10a444e01/4093d285-4726-80b8-b592-001c91cd04f4" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="inline" text-context="一、块级稀疏，不是逐...8³ = 512)。">
<comment id="4093d285-4726-8057-ad36-001dab113640" url="https://app.notion.com/p/4013d2854726811cbf2ac4ad32c644d1?d=4093d285472680b8b592001c91cd04f4&amp;pvs=42#905c9d28867d40dc9022d1d10a444e01" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-30T20:47:54.077Z" by-you="true">这其实是个正确的废话，leafnode都是8乘8乘8，然后按照leafnode再去搭建一层internal，再搭第二个层internal，以leafnode为最小单位建立三层索引查询机制</comment>
</discussion>
</discussions>
