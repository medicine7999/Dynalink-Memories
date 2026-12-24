<!-- notion-backup | exported 2026-12-22T21:55:10Z | id 4013d285472681759d3ddd21ffbb98cf -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681759d3ddd21ffbb98cf as of 2026-11-04T21:32:54.054Z:
<page url="https://app.notion.com/p/4013d285472681759d3ddd21ffbb98cf">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681759d3ddd21ffbb98cf","分类":"HDK与VEX","名称":"MOC · HDK 与 VEX"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
想搞明白一个成熟的语言和编译器是怎么搭起来的。

获得一个 VEX 并行运算的心智模型。

借 HDK 这个复杂系统当标本柜，把抽象的计算机知识挂载到一个摸得着的东西上。

| 页 | 内容 |
| --- | --- |
| <mention url="https://app.notion.com/p/40d3d285472681af8b59ec924b016dbe">编译栈：VEX 表达式 → 执行</mention> | DSO 注册 · 签名语法 · VexOp 回调与纯度声明 · vcc 前端与 AST · 上下文裁剪 · 纯函数约束 · 运行时与 LLVM JIT · 并行与 SIMD 后端 |
| <mention url="https://app.notion.com/p/40d3d28547268188826ff1e3d6e0e0e0">数据栈：模拟状态 → 字节</mention> | 纵链 SIM\_Geometry → 页 · 属性与 ATI · 内存布局 · 分页与写时复制 · 索引映射与命名陷阱 · 并行调度 · 访问档位与间接层代价 · 几何遍历 · 状态与上下文绑定 · 内核与调度分离 · 查询结构 · 内存墙 · CS 标本柜 |

```javascript
编译栈（符号 → 地址）
  DSO + newVEXOp ──弹出──▶ 函数表（签名 → 函数指针）
  VEX 代码 → vcc（词法 · AST · 语义查表）→ 字节码 → 运行时（指针；可选 LLVM 4.0.1 JIT）→ TBB 多线程 · SIMD
                         ▲
              接缝一：函数表（函数名 ↔ C++ 代码）
              接缝二：属性绑定（变量名 ↔ 页数据）
                         ▼
数据栈（索引 → 字节）
  SIM_Geometry → GU_DetailHandle → GEO_Detail → GA_Detail → AttributeDict → GA_ATINumeric → GA_PageArray
  GA_Index → GA_Offset → 页号 + 页内偏移（1024 元素 / 页，tuple 交错，写时复制，常量页）
  SplittableRange 不跨页 → UTparallelFor / GAparallelForEachPage
  查询结构：点 BVH · 图元 BVH · R-tree · 点云缓存（KD-tree） · VDB 树 · 分 tile 稠密网格 · 空间哈希
```

I. 解析：每一层都在做同一件事，把上一层的名字降级成下一层的地址。编译栈是"函数名 → 签名 → 函数指针"，数据栈是"GA\_Index → GA\_Offset → 页 + 页内偏移"，两条栈是这个模式的两次实例化。推论是解析的时刻可以移动：存储层把决定往后拖到写入时才定，换来增删的灵活；访问层再把决定往前挪，数据栈第 7 节的六个访问档位就是同一个"提前承诺换速度"动作的六档。

II. 注册：一切扩展点都是"构建一次 → 登记进表 → 按名查询"，如 <code>newVEXOp</code>、<code>newSopOperator</code>、<code>GA_AttributeDict</code>。两条栈之间的接缝有两处：函数表把函数名接到 C++ 代码上，属性绑定把变量名接到页数据上。空间加速结构是"首次查询时构建、之后缓存"，属于缓存，而不是注册。

III. 局部性：所有性能设计都在对抗数据搬运，而不是算力。分页、不跨页切分、按页批读写、tuple 交错、写时复制、VDB 固定深度块、内存墙下的宽向量空转，都是一个原因的不同表现。

IV. 内核与调度分离：同一个纯内核，可以放进不同尺度的调度里。VEX 内核只读快照、只写自己；SOP 计算一次，DOP 放进子步循环，PDG 把整个计算当作一个任务。SOP 与 Gas 共用容器和运算原语，调度外壳各写各的。纯函数是这条规律成立的前提：VEX 禁止闭包与全局访问，不是语言缺陷，而是并行能力的前提。

## 切问题的方法：先找出被混在一起的两个成本

遇到为什么 A 比 B 快这类问题，单轴只能排序，得到的是一条要死记的经验；

找出被混在一起的两个成本，就能定位它落在哪个象限，进而推出它在什么情况下会输。每组轴的两端都不能同时最优，所以判断不是"选哪个更好"，而是"这次落在哪边"。

数据搬运、稳定与紧凑、表达与可分析，是元规律 I（解析）的切面。

一次与每次、共享与隔离，是元规律 II（注册）的代价侧。

搬运、空间时间、算术访存、分支谓词，是元规律 III（局部性）的展开。

表达与可分析同时是元规律 IV 的前提。

| 两个成本 | 判断规则 | 落点 |
| --- | --- | --- |
| 数据搬运 × 间接寻址 | 顺序访问时两者一起降，<code>GA_PageHandle</code> 全占；随机访问只能降间接寻址，此时 <code>GA_Handle</code> 更好（依据：HDK GA Users Guide） | 数据栈 §7 |
| 一次成本 × 每次成本 | 查询次数 × 单次节省 > 构建成本，建索引、建缓存、切并行才划算，否则是负优化；<code>GA_SplittableRange</code> 的构造本身有成本，范围太小就别切（依据：同上） | 数据栈 §6、§11 |
| 稳定标识 × 紧凑存储 | 要跨帧、跨操作追踪同一元素，用稳定标识（<code>@id</code>）；只关心当前遍历，用紧凑序号（<code>@ptnum</code>、<code>GA_Index</code>）。两者不可兼得，所以必须有一张表来翻译，<code>GA_IndexMap</code> 就是这张表。<code>GA_Offset</code> 只在不整理碎片时稳定，defragment 会改变 vertex 的 offset（依据：同上） | 数据栈 §5、§9 |
| 表达力 × 可分析性 | 语言每给一份自由，就夺走一份编译器能做的优化：纯函数 → 无副作用 → 无共享状态 → 能无锁按页切块 → 能批量执行 | 编译栈 §6 |
| 空间换时间 × 时间换空间 | 稀疏场的两个流派：SPGrid 向系统申请巨大连续虚拟地址（<code>mmap</code> / <code>VirtualAlloc</code>），换来近乎稠密数组的固定步长对齐加载，能吃满 AVX-512 的 512 位带宽，代价是依赖 OS 特性、难以跨平台和上 GPU；OpenVDB 用分层树按需分配，省内存、跨平台、拓扑可变，代价是沿树解引用指针、向量化密度低 | 数据栈 §11、§12；几何库 <mention url="https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2">SPGrid与openVDB</mention> |
| 算术强度 × 访存强度 | 算术强度低时加宽向量没有用，ALU 空转；算术强度高（矩阵迭代、光线求交）才有接近线性的加速。宽指令还可能拉低整颗 CPU 的频率许可等级，拖累同进程里的标量代码 | 编译栈 §8；数据栈 §12 |
| 分支 × 谓词 | 分歧粒度小、两条路径都便宜，用谓词（掩码，全部算完按掩码选）反而更省；一边极贵或分歧粒度大，用分支。AVX-512 的 8 个掩码寄存器让几乎所有运算都能条件执行 | 编译栈 §8 |
| 共享 × 隔离 | 读多写少就共享，写频繁就隔离，或者用写时复制把隔离推迟到真正写入时 | 数据栈 §4；<code>GU_DetailHandle</code>、sim data 被多个 sim object 引用 |
</content>
</page>
