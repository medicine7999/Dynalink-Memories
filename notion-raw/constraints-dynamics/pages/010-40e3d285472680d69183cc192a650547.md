<!-- notion-backup | exported 2026-12-22T21:52:10Z | id 40e3d285472680d69183cc192a650547 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40e3d285472680d69183cc192a650547 as of 2026-11-10T23:05:07.516Z:
<page url="https://app.notion.com/p/40e3d285472680d69183cc192a650547">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/40e3d285472680d69183cc192a650547","主题分组":"Bullet约束","分类":"原理","名称":"bullet GPU化"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Bullet 默认的求解思路天生偏串行，能改造成 GPU 版本，但不是把循环搬到 GPU 上就行。

先看它一步大致在做什么：

```txt
pairs    = broadphase(aabb)          // 粗筛：适合 GPU
contacts = narrowphase(pairs)        // 窄相：一般
for it in iterations:
    for c in contacts:               // 求解：核心矛盾
        v = solve(c, v)              // 立刻写回，下一个约束读到新值
pos, rot = integrate(v)              // 积分：非常适合 GPU
```

矛盾在中间的循环。

Bullet 用的是 Gauss-Seidel，每解完一个约束就马上更新速度，下一个约束读到的是刚更新的值，所以修正能沿着接触链一路传下去，收敛快、堆叠稳。

但 GPU 要的是大家同时算，两个约束如果共用同一个刚体，就会同时写它的速度，于是产生冲突。

解决办法主要有两种。一种是图着色：把互不共用刚体的约束分到一组，同组并行，组与组之间串行。这正是 Vellum 的做法，但布料的拓扑基本不变，颜色算一次就能反复用，每个点的邻居数也差不多。

刚体的接触每帧都在变，所以要每帧重新分组。如果一块碎片压着几十块碎片，这个物体的约束就要分到很多组里，并行度也被拖低。不过地面这类静态物体不会被写入，所以不构成这种冲突。

另一种是 Jacobi：所有约束都读旧值，算完再平均合并，这很容易并行，但修正传得慢，高堆叠容易软和抖，得靠更多迭代补回来。

第二个难点是窄相。

GJK/EPA 的迭代次数因形状而异，分支多，每对物体生成的接触点数量也不固定，而 GPU 喜欢整齐统一的计算。实际做法通常是按形状类型分桶处理，或者换成更规整的算法，并预留固定大小的接触缓冲区。

GPU 刚体代价是单次迭代的收敛通常更差，要靠规模和更多迭代换回来。这很适合大量松散碎片，但高堆叠和强胶合约束这类场景最考验它，而这又恰好是破碎里最常见的情况。
</content>
</page>
