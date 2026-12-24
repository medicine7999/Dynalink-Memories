<!-- notion-backup | exported 2026-12-23T11:38:37Z | id 40c3d285472681a08948d180b41dc8c4 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40c3d285472681a08948d180b41dc8c4 as of 2026-11-03T10:10:28.273Z:
<page url="https://app.notion.com/p/40c3d285472681a08948d180b41dc8c4">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40c3d285472681a08948d180b41dc8c4","分类":"渲染·Look·观察","名称":"Karma Pyro Shader 的曲线映射","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
用 Source Range 选定一段温度，映射到曲线的横轴上，再用曲线高度决定这段温度的亮度或颜色。

曲线跟这个 temperature 的值。 source range 从左到右会根据我输入的这个值去 temp 把 temperature 场这一这一排的数组给映射进去。如果说它 temperature 场它高于二，那我这个场就映射不到，那我这个曲线就映射不到了。

<embed source="../assets/40c3d285472681a08948d180b41dc8c4/pyro_ramp_source_range_mapping.html" />

## 调曲线

- 高温更强：拉高右边
- 低温更弱：压低左边
- 中温更亮：抬高中间
- 火变细：左端压到 0，或提高 Source Range 最小值

## Source Range

曲线两端对应 Source Range 这两个固定数值，不是每帧场的最小值和最大值，不会自动归一化。范围固定，同一温度在每帧才是同一亮度，火变冷时自然变暗。

- 高于最大值：钳到最右端，仍然发光，但彼此没有亮度差别
- 低于最小值：钳到最左端，最左端高度为 0 时不发光
- 最大值设太大：曲线右段用不到，调了没反应
- 最大值设太小：高温全被钳平，火芯糊成一片

最大值用 Compute Range（Pyro Bake Volume / Pyro Solver SOP）查，它只算当前帧，要多看几个关键帧；也可以用 Volume Reduce。最小值不必照抄，按想要的火焰边缘调。

## 补充

- 设计目的：模拟和外观分开，改曲线不用重新模拟。Pyro 的 temperature 通常不是真实开尔文温度
- 映射出的 Le 是体积发光系数。像素亮度还要沿光线累加，并受透射率影响：L = ∫ T(s) \* Le(x(s)) ds
- Blackbody 模式下颜色不走 ramp；Planck Blackbody 高温时功率增长很快，可能要压低强度

<p />
</content>
</page>
