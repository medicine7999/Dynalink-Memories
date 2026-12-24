<!-- notion-backup | exported 2026-12-22T22:05:30Z | id 2553d285472680c59d67cf6f081521e8 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d285472680c59d67cf6f081521e8 as of 2026-01-16T04:02:08.736Z:
<page url="https://app.notion.com/p/2553d285472680c59d67cf6f081521e8" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-809b-9740-007a2ac87d54">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d285472680c59d67cf6f081521e8","分类":"原理","名称":"Hash Grid ","来源":"","状态":"Volume"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-809b-9740-007a2ac87d54","name":"volume","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/7c03e04d-43a7-42ca-8c5e-7efc52fb6d5e/volume.svg"}}</iconMetadata>
<content>
<b><code>UT_HashGrid</code></b><b> 是 Houdini HDK 里一套“稀疏三维均匀网格（spatial hash grid）”实现，用来在固定半径 </b><i><b>r</b></i><b> 下快速完成近邻查询或碰撞检测；它的核心是用整数哈希把 </b><i><b>(i,j,k)</b></i><b> 格坐标映射到 </b><b><code>UT_Map<exint, exint></code></b><b>，每个格子只维护一串元素索引。</b>

---

## 1 整体设计要点

| 组件 | 作用 | 代码位置 / 备注 |
| --- | --- | --- |
| <b><code>UT_HashGridCell<utPtr></code></b> | 保存同一体素中所有元素“索引” | 每格一个 <code>UT_IntArray</code>，默认容量 50 ([SideFX](https://www.sidefx.com/docs/hdk/class_u_t___hash_grid_cell.html)) |
| <b><code>UT_HashGrid<utPtr></code></b> | 管理哈希表、全局坐标数组、元素数组 | 模板参数 <code>utPtr</code> 允许你存放 <code>GA_Offset*</code>、自定义 struct\* 等指针 |
| <b><code>myGridSet : UT_Map<exint, exint></code></b> | <i>key</i> = 线性化格坐标 → <i>value</i> = <code>myCellArray</code> 下标 | 稀疏网格，避免空格子的内存浪费 |
| <b><code>myPositions : UT_Vector3Array</code></b> | 与插入顺序一一对应的元素位置 | 方便回传“第 <i>idx</i> 个元素”位置 |
| <b><code>myElements : UT_ValArray<utPtr></code></b> | 与插入顺序一一对应的元素指针 | 支持“外部主数组 + HashGrid 做邻域索引” |

> 取名里的 Hash≠哈希函数复杂 —— 这里“哈希”只是把 (i,j,k) 三整数打包成 64 bit 键，真正的空间分块仍然是规则立方体格；因此查找复杂度期望 O(1)。

---

## 2 关键 API 行为

### 2.1 构造函数

```c++
UT_HashGrid(fpreal cellsize,
            const UT_Vector3 &origin,
            bool fullinit,
            unsigned sz = 0);

```

- <b><code>cellsize</code></b> = 建议取查询半径 <i>r</i> 或 2 r。
- <b><code>origin</code></b> = 网格坐标系零点。
- <b><code>fullinit</code></b>
  - <code>true</code> （<b>默认推荐</b>）：插入时把元素索引写入 <b>27 个</b> 相邻格子 → 查询时只检查“当前格”即可。
  - <code>false</code>：插入写入 <b>1 格</b> → 查询要扫 27 格；插入省时省内存，查询稍慢。
  - SideFX 文档已点出这是 <b>构建 VS 查询成本</b> 的权衡 ([SideFX](https://www.sidefx.com/docs/hdk/class_u_t___hash_grid.html))。

### 2.2 插入

```c++
bool insert(const UT_Vector3 &p, utPtr t);

```

1. 把 <code>p</code> 转化为 <i>(i,j,k)</i> = floor((p – origin) / cellsize)。
2. 调用 <code>getCell(i,j,k,true)</code>：
   - 若格子不存在，则在 <code>myCellArray</code> push\_back 新 cell，并在 <code>myGridSet</code> 建立映射。
3. 写入 <code>myPositions</code>, <code>myElements</code>，并把 “全局 index” 塞进目标 cell 的 <code>myIndices</code>。
4. 若 <code>fullinit</code> = true，再对 26 个邻格重复步骤 2/3。

时间复杂度：O(27) ≈ O(1)。

### 2.3 查找

```c++
void findCloseElements(const UT_Vector3 &p,
                       UT_Array<utPtr> &list) const;

```

- <code>fullinit</code> =true→仅取单格；否则取 27 格。
- 然后把 <code>myIndices</code> 里的 <i>global index</i> 映射回 <code>myElements[idx]</code> 存入返回数组。
- <b>注意：此函数本身</b> <i>不做距离阈值过滤</i>，仅保证候选集在半径 ≤ √3·cellsize 内，后续需自行二次距离判断。

---

## 3 算法复杂度与内存占用

| 操作 | 期望复杂度 | 说明 |
| --- | --- | --- |
| 插入 (<code>fullinit</code>=true) | O(27)=O(1) | 27 次 map&push |
| 插入 (<code>fullinit</code>=false) | O(1) | 单格 |
| 查询 (<code>fullinit</code>=true) | O(k) | k = 同格元素数 |
| 查询 (<code>fullinit</code>=false) | O(27 k) | 最坏 27 倍，但通常稀疏 |

内存：

- 网格稀疏，只有实际用到的 cell 会分配；
- 每 cell 一个 <code>UT_IntArray</code>（4 B × capacity + 元素）；
- 全局 <code>myPositions</code> + <code>myElements</code> 各存一次。
- <code>getMemoryUsage(bool inclusive)</code> 可递归统计 ([SideFX](https://www.sidefx.com/docs/hdk/class_u_t___hash_grid.html))。

---

## 4 在 Houdini 中的典型场景

| 模块 | 用途 | 例子 |
| --- | --- | --- |
| <b>POP / Vellum</b> | 邻居粒子查找 | 计算弹簧、碰撞候选对 |
| <b>GAS Solver (Pyro/FLIP)</b> | 体素级快速查找稀疏点样本 | 例：自适应采样的源注入 |
| <b>SOP HDA</b> | 自定义 SOP 缓存几何体中点索引 | 例如“查找半径内最近的 N 个点” |

相比 <b>BVH / KD-Tree</b>：

- <b>优点</b>：代码简单、内存局部性好、支持动态增删；
- <b>缺点</b>：半径必须固定，查询结果是“候选 superset”，稠密分布时单格元素数 <i>k</i> 增大。

---

## 5 使用范例（极简伪码）

```c++
// 假设你要存 GA_Offset（点号）
using Grid = UT_HashGrid<GA_Offset>;

Grid grid(r, bbox.minvec(), /*fullinit=*/true);

// 构建
for (GA_Offset ptnum : gdp->getPointRange()) {
    UT_Vector3 pos = gdp->getPos3(ptnum);
    grid.insert(pos, ptnum);
}

// 查询
UT_Array<GA_Offset> close;
grid.findCloseElements(queryP, close);

for (GA_Offset n : close) {
    UT_Vector3 npos = grid.getPos(n);  // 也可 gdp->getPos3(n)
    if ((npos - queryP).length2() < r2)
        process_pair(n);               // 真正的邻居
}

```

---

## 6 参考 Reference

- HDK Doxygen《UT\_HashGrid.h / .C》源码与类说明，SideFX 20.5 ([SideFX](https://www.sidefx.com/docs/hdk/class_u_t___hash_grid.html))
- Matthias Müller，《Blazing Fast Neighbor Search with Spatial Hashing》PDF，算法原理与性能对比 ([Matthias Research](https://matthias-research.github.io/pages/tenMinutePhysics/11-hashing.pdf?utm_source=chatgpt.com))
- Game Programming Patterns – Spatial Partition 章节（hash grid 与四叉树、KD-Tree 对比） ([gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/spatial-partition.html?utm_source=chatgpt.com))

<p />
</content>
</page>
