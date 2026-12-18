# 空间哈希

空间哈希就是：把空间切成大小相同的格子，用格子坐标 (i, j, k) 当键，存进一张哈希表，每个格子只记一串落在里面的元素编号。查邻居时只看自己和周围的 27 个格子，所以插入和查询都期望 O(1)；代价是半径要事先定死，查出来的是候选的超集，还要自己再按距离筛一遍。

## 哈希表本身

哈希表是映射/索引类结构：用哈希函数把键映射到存储位置，平均 O(1) 插入和查询。存储上有两种处理冲突的办法：数组 + 链表（链地址法，冲突的元素在同一个桶里串成链），或开放寻址（线性探测、二次探测，冲突时往后找空位）。

核心问题有两个。一是哈希冲突，冲突多了性能下降，需要分布均匀的哈希函数（这里要的是又快又散的普通哈希，例如乘大质数再异或、FNV、Murmur 之类；原文写作"如 MD5、SHA"，那是密码学哈希，太慢，哈希表一般不用，这里改正）。二是负载因子，即元素数 / 桶数，超过阈值就要扩容并重新分桶（rehashing）。插入、删除、查找平均 O(1)，全部冲突时最坏 O(n)。常见用途：字典、缓存（Redis）、去重检测。

## 空间哈希：连续空间 → 离散键

空间哈希是两层结构叠在一起：底下是普通哈希表（key → bucket），上面加一层把空间坐标变成键的规则。在流体、碰撞检测里尤其高效。

```txt
空间坐标 (x, y, z)
↓
划分 mesh（离散化 / 体素化）
↓
计算 mesh 坐标 (i, j, k)
↓
计算哈希键 h(i, j, k)
↓
存入哈希表：hash_table[h].append(object)
```

术语约定：空间哈希明确是一种数据结构，只用于邻域搜索和碰撞检测的粗筛阶段（broad phase），不要叫它"算子"或"格式"。

## HDK 里的实现：UT_HashGrid

UT_HashGrid 是 HDK 里的稀疏三维均匀网格，用来在固定半径 r 下快速做近邻查询或碰撞检测。它的"哈希"一点也不复杂：只是把 (i, j, k) 三个整数打包成一个 64 位键，存进 UT_Map<exint, exint>；真正的空间分块仍是规则立方体格子，所以查找期望 O(1)。

它由几部分组成。UT_HashGridCell 是一个格子，里面一个 UT_IntArray 存这个格子里所有元素的编号（默认容量 50）。UT_HashGrid<utPtr> 管理整张表，模板参数 utPtr 允许存 GA_Offset、自定义结构指针等。myGridSet（UT_Map<exint, exint>）把线性化的格坐标映射到 myCellArray 的下标，空格子不分配，所以是稀疏的。myPositions（UT_Vector3Array）和 myElements（UT_ValArray<utPtr>）按插入顺序各存一份位置和元素，支持"外部主数组 + HashGrid 只做邻域索引"的用法。

构造：

```c
UT_HashGrid(fpreal cellsize,
            const UT_Vector3 &origin,
            bool fullinit,
            unsigned sz = 0);
```

cellsize 建议取查询半径 r 或 2r；origin 是 mesh 坐标零点。fullinit 是"建的时候多花，还是查的时候多花"的取舍：为 true（推荐）时，插入把元素编号写进自己和周围共 27 个格子，查询只看当前一格；为 false 时插入只写 1 格，省时省内存，但查询要扫 27 格。

插入 insert(p, t)：先算 (i, j, k) = floor((p − origin) / cellsize)；用 getCell(i, j, k, true) 取格子，不存在就在 myCellArray 新建并在 myGridSet 登记；把位置和元素写进 myPositions、myElements，再把全局编号塞进格子的 myIndices；fullinit 为 true 时对 26 个邻格重复一遍。代价 O(27)，即 O(1)。

查询 findCloseElements(p, list)：fullinit 为 true 只取一格，否则取 27 格，再把格子里的全局编号映射回 myElements 放进结果。注意它本身不做距离过滤：它保证距离 cellsize 以内的元素一个不漏，但候选里也可能混进更远的点（最远可到约 2√3·cellsize），之后必须自己再判一次距离（原文写作"候选集在半径 ≤ √3·cellsize 内"，候选的范围其实是周围 3×3×3 个格子，这里改正）。

复杂度：插入 fullinit=true 是 27 次 map 加 push，fullinit=false 是 1 次；查询 fullinit=true 是 O(k)，k 为同格元素数，fullinit=false 最坏 O(27k)，通常稀疏所以不大。内存上只有用到的格子才分配，每格一个 UT_IntArray，全局位置和元素各存一次，getMemoryUsage(inclusive) 可递归统计。

```c
// 假设要存 GA_Offset（点号）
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

典型场景：POP / Vellum 里找邻居粒子（弹簧、碰撞候选对），GAS 求解器（Pyro/FLIP）里体素级快速查找稀疏点样本，自定义 SOP 里缓存点号做"半径内最近 N 点"。VEX 里走同一类思路（均匀网格）的是 pgfind()，半径基本恒定时用那个半径当 divsize 最快（见 [加速结构与射线求交](accel-ray.md)）。和 BVH / KD-tree（见 [Point Cloud 半径查询](pc-query.md)）比，优点是代码简单、内存局部性好、支持动态增删；缺点是半径必须固定，结果是候选超集，点分布稠密时单格元素数 k 会变大。

参考：HDK Doxygen 的 UT_HashGrid 类说明；Matthias Müller《Blazing Fast Neighbor Search with Spatial Hashing》（Ten Minute Physics 第 11 讲）；Game Programming Patterns 的 Spatial Partition 章节。

## 多线程：无锁链表与哈希表

哈希表本质是数组 + 链表（或红黑树、无锁链表等冲突结构），理想 O(1)，冲突多时退化到 O(n)。多线程下的瓶颈在于：多个线程访问同一个桶时，如果用全局锁或桶级锁，很容易形成竞争热点。

无锁链表的目标是让插入、删除、查找都原子化、不阻塞，关键是 CAS（Compare-And-Swap，比较并交换）原子指令：只有在 prev->next 还没被别人改过时才写入成功，否则重来。

```c
bool insert(Node* head, int value) {
    Node* newNode = new Node(value);
    do {
        Node* prev = findPrev(head, value);
        Node* next = prev->next;
        newNode->next = next;
    } while (!CAS(&prev->next, next, newNode)); // 只有 prev->next 没被改动才成功
    return true;
}
```

CAS 有 ABA 问题：值从 A 变成 B 又变回 A，CAS 以为没变过。常见解决办法是带标记计数的指针（tagged pointer），或用危险指针（hazard pointer）/ 按纪元回收（epoch-based reclamation）来管理内存回收。

> 原笔记：哈希表（散列表 / 空间哈希 / 无锁）、Hash Grid
