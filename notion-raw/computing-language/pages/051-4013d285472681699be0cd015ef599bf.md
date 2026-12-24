<!-- notion-backup | exported 2026-12-22T21:53:50Z | id 4013d285472681699be0cd015ef599bf -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681699be0cd015ef599bf as of 2026-10-22T03:03:46.378Z:
<page url="https://app.notion.com/p/4013d285472681699be0cd015ef599bf">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681699be0cd015ef599bf","分类":"硬件","名称":"FinFET晶体管"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在相同的晶圆代工工艺节点（如台积电 N5 或 N4）下，单个 FinFET 晶体管的基础物理几何结构（如鳍高 $H_{fin}$、鳍宽 $W_{fin}$、鳍间距 Fin Pitch 及栅极介质层材料）遵循相同的工艺设计套件（PDK），在底层物理制造原理上没有本质区别。

但在实际芯片设计与制造落地中，CPU 与 GPU 由于设计目标（单核极致延迟与主频 vs. 海量并行吞吐与能效）不同，其所调用的 FinFET 在<b>器件电学特性、标准单元结构、工艺子版本及工作参数</b>上存在明确差异：

### 1. 阈值电压等级（$V_t$ 选型与分布）

同一工艺节点会提供多种不同阈值电压（$V_t$）的 FinFET 器件，通过调整功函数金属层（Work Function Metal）或通道掺杂来实现：

- <b>CPU 中的 FinFET</b>：关键路径（Critical Path）大量采用 <b>uLVT（超低阈值电压）</b> 和 <b>eLVT（极低阈值电压）</b>。此类器件的开关速度快，饱和导通电流（$I_{on}$）大，但静态漏电流（$I_{off}$）呈指数级上升。
- <b>GPU 中的 FinFET</b>：由于包含大量并行执行单元，总晶体管数量极大，若静态漏电过高会导致芯片超出功耗上限（TDP）。因此 GPU 逻辑电路上主要采用 <b>SVT（标准阈值电压）</b>、<b>HVT（高阈值电压）</b> 乃至 <b>UHVT（超高阈值电压）</b>，仅在极少数关键时序路径上使用低 $V_t$ 器件。

### 2. 标准单元高度与单管 Fin 数量（Drive Strength vs. Density）

FinFET 的有效沟道宽度是离散化的，由鳍的数量 $N_{fin}$ 决定：

$$
W_{eff} = N_{fin} \cdot (2H_{fin} + W_{fin})
$$

- <b>CPU（性能优先库）</b>：通常选用 <b>High-Performance（HP）标准单元库</b>（例如 9-Track 或 7.5-Track）。其单元高度较大，允许单个晶体管并联 2 个、3 个或更多 Fin，以提供更大的驱动电流（$I_{drive}$）并充放电寄生电容，从而支持 5 GHz 以上的运行频率。
- <b>GPU（密度优先库）</b>：通常选用 <b>High-Density（HD）标准单元库</b>（例如 6-Track 或更低）。其单元高度被压缩，限制了每个晶体管的 Fin 数量（多为单 Fin 或双 Fin），以换取更高的晶体管集成度（MTr/$\text{mm}^2$），降低大面积算力阵列的芯片制造成本。

| <b>比较维度</b> | <b>CPU 中的 FinFET 应用倾向</b> | <b>GPU 中的 FinFET 应用倾向</b> |  |
| --- | --- | --- | --- |
| <b>主导器件类型</b> | uLVT / LVT（低阈值、高速度） | SVT / HVT（高阈值、低漏电） |  |
| <b>标准单元高度</b> | 高轨（如 7.5T / 9T HP 库） | 低轨（如 6T / 5.5T HD 库） |  |
| <b>单管 Fin 数量</b> | 较多（2 至 3+ Fin/Transistor） | 较少（1 至 2 Fin/Transistor） |  |
| <b>典型工作电压（</b><b>$V_{dd}$</b><b>）</b> | 动态超频时可达 1.2V - 1.4V | 通常稳定在 0.7V - 0.95V 高效区间 |  |
| <b>优化核心指标</b> | 门延迟最小化、峰值工作频率 | 能效比（Perf/Watt）、集成密度（Gates/$\text{mm}^2$） |  |
</content>
</page>
