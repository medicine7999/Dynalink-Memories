<!-- notion-backup | exported 2026-12-22T21:47:07Z | id 4013d285472681ae8c31f8f139b47e77 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681ae8c31f8f139b47e77 as of 2026-10-22T02:55:28.135Z:
<page url="https://app.notion.com/p/4013d285472681ae8c31f8f139b47e77">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d285472681ae8c31f8f139b47e77","分类":"原理","名称":"remesh","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
```javascript
* 三角形 大小接近
* 角度接近正三角形
* 边长 ≈ 目标长度 h

### 核心算法框架（循环迭代流程）

Edge Split (边分裂: |e| > 4/3 h)
  ↓
Edge Collapse (边坍缩: |e| < 4/5 h)
  ↓
Edge Flip (边翻转: 满足 Delaunay 条件，最大化最小角)
  ↓
Vertex Relocation (顶点重定位)
  ├─→ Laplacian smoothing
  └─→ 投影回原始曲面（保持形状）
  ↓
(循环执行上述步骤直至收敛)

---

> 参考文献：Botsch & Kobbelt, "A Remeshing Approach to Multiresolution Modeling"

**特点**
* 局部、稳定
* 不需要全局参数化
* CG 工业事实标准
```
</content>
</page>
