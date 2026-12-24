<!-- notion-backup | exported 2026-12-22T21:57:00Z | id 4013d285472681fabf0edcbb9dc17bb4 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681fabf0edcbb9dc17bb4 as of 2026-11-22T14:22:19.247Z:
<page url="https://app.notion.com/p/4013d285472681fabf0edcbb9dc17bb4">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681fabf0edcbb9dc17bb4","分类":"硬件","名称":"Prefill Decode 内存"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Prefill与 Decode 较慢的原因是内存带宽瓶颈。

- <b>Decode 阶段</b>：完全受限于<b>内存带宽（Memory Bandwidth）</b>。LLM 逐字生成时需要将全部权重从内存加载到 GPU，LPDDR5x 的带宽（通常在 200–800 GB/s 之间）远低于高阶 Blackwell 显卡（达数 TB/s），导致 Decode 速度拉胯。
- <b>Prefill 阶段</b>：Prefill 是<b>计算密集型</b>与<b>内存/缓存密集型</b>任务，需要并行处理长 Context。当统一内存带宽不足、且 KV Cache 占用过高导致内存调度拥堵时，Prefill 同样会出现明显的延迟。

<b>LPDDR5X 的性能远未接近 GDDR7，两者的性能差距依然呈倍数级。</b>

LPDDR5X 能够打平 RTX 4060是因为 AMD 395 拿 <b>256-bit 位宽的 LPDDR5X</b> 去对比了上一代 <b>128-bit 低位宽的 GDDR6</b>。

如果放在<b>相同位宽</b>和同代技术下对比

| <b>参数 / 维度</b> | <b>LPDDR5X (如 LPDDR5X-8533/9600)</b> | <b>GDDR7 (显存标准)</b> | <b>性能差距</b> |
| --- | --- | --- | --- |
| <b>单针脚速率 (Data Rate)</b> | <b>8.5 - 9.6 Gbps</b> | <b>28 - 40 Gbps</b> | <b>GDDR7 快约 3 - 4 倍</b> |
| <b>信号传输编码</b> | NRZ (单周期 1 bit) | <b>PAM3</b> (单周期 1.5 bit) | GDDR7 传输效率提升 50% |
| <b>单颗粒位宽</b> | 16-bit / 32-bit | 32-bit | - |
| <b>单颗粒带宽 (以 32-bit 计算)</b> | <b>\~38 GB/s</b> | <b>112 - 160 GB/s</b> | <b>GDDR7 高出 3 - 4 倍</b> |

### 128-bit 同等位宽下的总带宽对比

如果将两者置于笔记本电脑常见的 <b>128-bit</b> 显存/内存位宽下来看：

- <b>128-bit LPDDR5X-8533</b>：总带宽约为 <b>136 GB/s</b>
- <b>128-bit GDDR7 (28 Gbps)</b>：总带宽高达 <b>448 GB/s</b>
- <b>128-bit GDDR7 (32 Gbps)</b>：总带宽高达 <b>512 GB/s</b>

> <b>结论</b>：在相同位宽下，GDDR7 的理论带宽是顶级 LPDDR5X 的 <b>3.7 倍</b> 以上。

### 为何 LPDDR5X 无法取代 GDDR7？

1. <b>底层编码技术的代差</b>：LPDDR5X 使用的是传统的 <b>NRZ 信号</b>，在高频下的功耗和发热飙升极其严重，9.6 Gbps 基本已接近物理极限；而 GDDR7 采用了 <b>PAM3 编码</b>，以更低的物理频率实现了高达 32–40 Gbps 的传输速度。
2. <b>定位侧重完全相反</b>：
   - <b>LPDDR5X</b> 的核心指标是极致低功耗（Low Power）和待机续航，主要用于手机、轻薄本和 CPU 主内存。
   - <b>GDDR7</b> 的核心指标是<b>极致吞吐量（High Bandwidth）</b>，不惜增加单颗粒功耗来保障 GPU 几何与并行矩阵计算的高速吞吐。

AMD 395 是通过<b>翻倍物理通道（拼出 256-bit 巨大位宽）</b>，才勉强在总带宽上达到了上一代入门级 GDDR6（128-bit）的水平。如果面对搭载 GDDR7 的新一代独立显卡，LPDDR5X 在带宽上的劣势依然巨大。

<p />
</content>
</page>
