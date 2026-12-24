<!-- notion-backup | exported 2026-12-22T21:52:24Z | id 4193d285472681b29de3fb7d5f1fe66d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4193d285472681b29de3fb7d5f1fe66d as of 2026-11-21T08:30:04.100Z:
<page url="https://app.notion.com/p/4193d285472681b29de3fb7d5f1fe66d">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4193d285472681b29de3fb7d5f1fe66d","主题":"索引·综述·术语","分类":"HDK与VEX","名称":"Houdini 数学库架构"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Houdini 的数学库是SideFX 自己的一套分层 C++ 库，DLL 名就是层名。第三方数学库都嵌在自有层的底部。以下除注明外，均在本机 Houdini 22.0.368（Windows）上解析 DLL 导入/导出表和节点内部实测确认。

| 层 | DLL | SideFX 自写部分 | 嵌入的第三方库 |
| --- | --- | --- | --- |
| SYS | libSYS | 平台抽象、<code>SYSsin</code> 等标量函数包装、safe / Unsafe 版本 | CORE-MATH（22 起，导出 81 个 <code>cr_</code> 函数） |
| VM | libVM | SIMD 向量数学 | 无 |
| UT | libUT | <code>UT_Matrix</code>、<code>UT_SparseMatrix</code>、<code>UT_MatrixSolver</code>、<code>UT_Eigen</code> 包装层 | Eigen、Spectra、MKL（PARDISO、LAPACKE） |
| GA / GEO / GU | libGU 等 | 几何数据结构与算法 | MKL / LAPACKE |
| KIN | libKIN | 骨骼运动学 | MKL / LAPACKE |
| SOP / VEX | libSOP、libVEX | 节点层；VEX 语言（沿袭 RenderMan Shading Language） | LLVM（VEX 编译） |

22 之前 <code>SYSsin</code> 等只是内联调用系统 libm（Linux 是 glibc，Windows 是 UCRT，macOS 是 Apple Libm），各平台实现不同都不保证正确舍入。

22 起换成 CORE-MATH，结果正确舍入、跨平台逐位一致。

VEX function 的数学调用全部可以从 libVEX 的导入表里查到：

| 来源 | 导入数量 | 函数 |
| --- | --- | --- |
| libSYS（CORE-MATH） | 61 | <code>cr_sin</code> <code>cr_cos</code> <code>cr_tan</code> <code>cr_exp</code> <code>cr_log</code> <code>cr_pow</code> <code>cr_atan2</code> <code>cr_sinpi</code> <code>cr_sincos</code> 等，另有不带前缀的 sin / exp / pow |
| 系统 UCRT | 4 | sqrt、sqrtf、frexp、ldexp（本来就精确：sqrt 由硬件按 IEEE 正确舍入，frexp / ldexp 只拆指数） |
| SVML | 0 | 无 |
| MKL / LAPACK | 0 | 无（24 种特征全部零命中） |

SOP 层的矩阵计算是一条流水线：Laplacian（VEX 组装稀疏矩阵）→ Linear Solver（Eigen / Spectra / PARDISO 求解）。Laplacian SOP 是 HDA，内部全是 wrangle，用点属性存稀疏矩阵：每个点是一行，<code>i[]@col</code> 存非零元列号，<code>f[]@value</code> 存值。diffusion 输出 I + cL，separatemass 把质量矩阵单独放到 <code>f@mass</code>。

| Laplacian 模式 | 实现 |
| --- | --- |
| Cotan | 一个 wrangle 直接算权重 |
| Mean Value | 一个 wrangle 直接算权重 |
| Tutte | 一个 wrangle，邻居取 1、对角取负的度数 |
| Wachspress | 内部调用 Linear Solver SOP，用 SVD 解权重（Meyer et al. 2002） |

Linear Solver SOP 是 C++ 节点，菜单直接暴露底层库的类名：

| 类别 | 选项 | 来源库 |
| --- | --- | --- |
| 稠密直接法 | PartialPivLU、FullPivLU、HouseholderQR、ColPivHouseholderQR、FullPivHouseholderQR、CompleteOrthogonalDecomposition、LLT、LDLT、BDCSVD、JacobiSVD、EigenSolver、SelfAdjointEigenSolver | Eigen |
| 稀疏直接法 | LLT、LDLT、LU、QR | PARDISO（MKL，Windows / Linux）或 Accelerate（macOS），也可选 Eigen |
| 迭代法 | GMRES、DGMRES、MINRES、ConjugateGradient、LeastSquaresConjugateGradient、BiCGSTAB、IDRS | Eigen（含 unsupported 模块） |
| 预条件 | Identity、Diagonal、IncompleteLUT、IncompleteCholesky | Eigen |
| 特征值 | GenEigsSolver、SymEigsSolver、GenEigsRealShiftSolver、SymEigsShiftSolver | Spectra |
| 矩阵存储 | 位置：Volume / Points / Primitives / Detail；编码：稠密行主序、稠密列主序、COO、LIL | Houdini 自有 |

外部库各自的定位：

| 库 | 是什么 | 平台 | 在 Houdini 中 |
| --- | --- | --- | --- |
| CORE-MATH | INRIA 项目，math.h 标量函数的正确舍入实现（≤ 0.5 ulp，四种舍入模式），含 erf / erfc / lgamma / tgamma，不含 Bessel、椭圆积分、zeta；MIT 开源，定位是给 glibc、LLVM-libc、各家 libm 当上游零件 | 可移植 C | libSYS 内嵌，VEX 标量数学走这里 |
| Intel MKL | 整套数值库：BLAS / LAPACK、FFT、稀疏、随机数、向量数学 VM；VM 用 HA ≈ 1 ulp、LA ≈ 4 ulp 等档位拿精度换吞吐 | x86；Intel 走最优路径，AMD 上能跑但不保证最优 | 静态链接，PARDISO 与 LAPACKE |
| Intel Math Library | 编译器自带的 libimf / SVML，Intel 体系里真正和 CORE-MATH 对标的东西 | Intel 编译器 | 未使用 |
| Apple Accelerate | Apple 的 MKL 对应物：BLAS / LAPACK、vDSP、vForce、稀疏求解；能用 M 系列矩阵单元，稀疏和随机数较弱 | 仅 Apple | macOS 上的稀疏直接法后端 |
| AMD AOCL | AMD 的 MKL 对应物：BLIS、libFLAME、LibM、FFTW、Sparse、RNG，针对 Zen 调优 | AMD Zen | 不使用 |

Houdini 只能用自带的 MKL，但对 AMD 机器影响不大：FLIP、Pyro、Vellum、VDB、VEX 用的是 SideFX 自己的代码 + TBB + OpenCL，MKL 只在 PARDISO、LAPACK 分解这类路径上。

实用上记住"哪一层用哪个库"就够了：选求解器时直接查 Eigen / Spectra 文档；Laplacian SOP 可以打开抄、改权重或边界条件，"点属性存稀疏矩阵行"的套路可以复用；Zen 5 上大规模稀疏求解偏慢时可把后端从 PARDISO 换成 Eigen 或迭代法；新旧版本出现最后一位差异时知道是 CORE-MATH 的原因。尚未测试：单点 wrangle 和大批量 wrangle 的 <code>sin()</code> 是否逐位一致。

参考：[HDK 22.0 Major Changes](https://www.sidefx.com/docs/hdk/_h_d_k__changes_22_0.html) · [CORE-MATH](https://core-math.gitlabpages.inria.fr/) · [LWN: glibc 2.43](https://lwn.net/Articles/1055819/) · [oneMKL 指令集分发](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/instruction-set-specific-dispatch-on-intel-archs.html)
</content>
</page>
