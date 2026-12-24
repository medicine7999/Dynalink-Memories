<!-- notion-backup | exported 2026-12-22T21:47:35Z | id 41d3d285472681ce85bbeec359935569 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41d3d285472681ce85bbeec359935569 as of 2026-11-21T15:40:59.404Z:
<page url="https://app.notion.com/p/41d3d285472681ce85bbeec359935569">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"date:日期:start":"2026-11-19","url":"https://app.notion.com/p/41d3d285472681ce85bbeec359935569","分类":"原理","分类 1":"硬件","名称":"Attribute Cast","来源":"Claude 对话 2026-11-19","标签":["整理中"],"状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<embed source="../assets/41d3d285472681ce85bbeec359935569/fp16-vs-fp32-interactive.html" />

## 顺着原图理解精度

- <b>运算次数：</b> 原图以平流一个体素为例，FP16 与 FP32 都约 20 次；改变格式不会改变同一算法的步骤数。
- <b>存储与搬运：</b> 固定 512 位宽度时，原图对比为 FP16 可装 32 个数、FP32 可装 16 个数；每个值变宽，同一次传输能带的数便减少。
- <b>单次乘法：</b> 原图用尾数位数平方作近似比较：FP16 约 1 份，FP32 约 5 份。这是电路规模的量级示意，不等于整段程序耗时会恰好变成 5 倍。

浮点数的刻度并不均匀：FP32 的尾数比 FP16 多 13 位，在同一数值范围内刻度约细 2¹³（约 8000）倍；数值越大，格距也越粗。FP32 在 1 附近的间距约 0.00000012，在 100000 附近约 0.008。

## Houdini 中的用法

Attribute Cast 改变属性的存储宽度；读取 FP16 属性时，VEX 通常会扩展后再计算，写回 FP16 时则会再次舍入，已丢失的精度不会因扩展而恢复。<code>P</code>、<code>vel</code> 等需要稳定精度或反复累积的属性通常保留 32 位；最终缓存的 <code>density</code>、<code>temperature</code> 若受存储限制，可考虑降为 16 位。大坐标导致精度不足时，可将场景移近原点，或在需要时使用 64 位。
</content>
</page>
