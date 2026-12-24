<!-- notion-backup | exported 2026-12-23T06:41:05Z | id 1e13d285472681ea87fec9eac88d2f3a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e13d285472681ea87fec9eac88d2f3a as of 2026-11-02T16:56:02.056Z:
<page url="https://app.notion.com/p/1e13d285472681ea87fec9eac88d2f3a">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e13d285472681ea87fec9eac88d2f3a","分类":"原理","名称":"Ramp","来源":"","状态":"曲线"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Ramp 是一组逐段多项式插值，在 Ramp 的 Interpolation 中有多种曲线类型，每种类型背后都对应着不同的基函数：

- 当选择 Bezier 时，使用标准的三次 Bézier 多项式在每段上进行插值，通过控制点的左右手柄（handles）来决定切线方向
- 选择 B‑spline 时，使用三次 B‑样条基函数（degree=3）和带首尾重数的 knot 向量来实现平滑过渡，保证各段之间具有 C2 连续性
- Catmull‑Rom／Monotone Cubic／Hermite 则是基于三次 Hermite 样条的不同切线策略

<table>
<tr>
<td>
类型
</td>
<td>
本质
</td>
</tr>
<tr>
<td>
<b>Constant</b>
</td>
<td>
阶跃（step）函数
</td>
</tr>
<tr>
<td>
<b>Linear</b>
</td>
<td>
一次多项式插值
</td>
</tr>
<tr>
<td>
<b>Catmull‑Rom</b>
</td>
<td>
特殊的三次 Hermite 样条
</td>
</tr>
<tr>
<td>
<b>Hermite</b>
</td>
<td>
用户可控切线的三次 Hermite 样条
</td>
</tr>
<tr>
<td>
<b>Monotone Cubic</b>
</td>
<td>
保单调的三次 Hermite 样条
</td>
</tr>
<tr>
<td>
<b>Bezier</b>
</td>
<td>
三次 <b>Bezier</b>曲线
</td>
</tr>
<tr>
<td>
<b>B‑spline</b>
</td>
<td>
三次均匀 B‑样条
</td>
</tr>
</table>

<p />
</content>
</page>
