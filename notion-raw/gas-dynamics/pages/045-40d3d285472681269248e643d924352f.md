<!-- notion-backup | exported 2026-12-23T11:38:01Z | id 40d3d285472681269248e643d924352f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40d3d285472681269248e643d924352f as of 2026-11-03T11:37:06.615Z:
<page url="https://app.notion.com/p/40d3d285472681269248e643d924352f">
<page-discussions discussion-count="1" url="pageDiscussions://40d3d285-4726-8126-9248-e643d924352f">
<example-discussions>
<discussion id="discussion://40d3d285-4726-8126-9248-e643d924352f/40d3d285-4726-8126-9248-e643d924352f/dff3d285-4726-8222-a371-835aeded6f4d" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-80e3-ae21-001dea3e64f3" url="https://app.notion.com/p/40d3d285472681269248e643d924352f?d=dff3d28547268222a371835aeded6f4d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T11:40:33.734Z">涉及到了整体，还是为解算器链条好清楚</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40d3d285472681269248e643d924352f","分类":"燃烧与发射源","名称":"flame 的消耗、补充与驱动链","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
flame 在 <mention url="https://app.notion.com/p/2923d285472680ca8920dad8b1466e01">Gas Burn</mention> 里只会被消耗，不会膨胀。它能一直存在，是因为 sourcing 在持续补；它能传到远处，是因为被速度场平流。

## 消耗与补充

- Gas Burn 每一步按 Flame Lifespan 消耗 flame，flame 只能靠 sourcing 补充
- 持续燃烧的火源（篝火、火盆）：Volume Source 每个子步用 Maximum 把源区域的 flame 刷回 1，根部永远是满的，被消耗的只是离开源、正在上升的部分
- 爆炸：只在开头 source 一次 burn，之后不补，flame 用完火球就熄，这就是"一次性"的感觉来源

## 火焰有多高

每一团 flame 从源出发，被速度场带着走，同时匀速减少。flame 值 f 要 Lifespan × f 秒才耗尽，所以：

火焰高度 ≈ 上升速度 × Lifespan × 源的 flame 值

例：上升 2 m/s、Lifespan 0.5、源值 1，火焰大约走 1 米消失。

## 为什么 temperature 和 flame 范围差不多

- 同一个源出发、被同一个速度场平流，形状本来就一样
- temperature 大部分是 flame 给的：Gas Burn 温度输出默认 Pull，flame 还在的地方就把温度拉向反应温度，温度基本在描 flame 的形状
- flame 耗尽后温度按 Cooling Rate 慢慢冷却，叠加温度扩散向四周模糊

所以 temperature = flame 的范围 + 一条冷却尾巴 + 一圈扩散边。

想让火焰明显比热空气短：

- 缩短 Flame Lifespan（最直接，高度和它成正比）
- 降低源的 flame 值
- 温度输出的 Flame Range 只放在寿命前段，flame 后半段不再加热，温度提前冷却
- 渲染时提高 Fire 的 Source Range 最小值，低 flame 值不发光，不用重新模拟
- 反过来，想让热空气走得更远（热浪扭曲），调低 Cooling Rate

## 膨胀不是 flame 在扩张

Gas Burn 的膨胀输出写的是 divergence，不是 flame。divergence 进入压力投影后让速度在那里向外流，再把所有场（包括 flame）平流出去。火球变大 = divergence 让速度向外 + 速度把 flame 带出去。

## 浮力推的是谁

都推，不是二选一。temperature 通过浮力给速度加向上的力，压力投影后，平流（Gas Advect Field 一类）把 density、temperature、flame 用同一个速度场一起带走，速度场也平流自己。火和烟跟着同一个速度场走，所以是连在一起的。

## 着色

- Pyro Bake Volume / Karma Pyro Shader 的 Fire 分量要指定 Intensity Volume（发光强度）和 Color Volume（颜色），常见做法是强度用 flame、颜色用 temperature（Color Ramp 或 Blackbody 都读这个场）
- Bake Fire Density：把火的发光以 maximum 叠到 smoke 场，只发光没有 density 的火渲染没有 alpha

## 整条链

1. sourcing 补充 flame 和 temperature
2. Gas Burn 消耗 flame，产出烟（→ density）、升温（→ temperature）、膨胀（→ divergence）
3. temperature 产生浮力、divergence 产生向外流动，共同决定速度场
4. 速度场把 density、temperature、flame 一起平流
5. 渲染：flame 管发光强度，temperature 管颜色，density 管吸收和散射
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://40d3d285-4726-8126-9248-e643d924352f/40d3d285-4726-8126-9248-e643d924352f/dff3d285-4726-8222-a371-835aeded6f4d" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-80e3-ae21-001dea3e64f3" url="https://app.notion.com/p/40d3d285472681269248e643d924352f?d=dff3d28547268222a371835aeded6f4d&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T11:40:33.734Z" by-you="true">涉及到了整体，还是为解算器链条好清楚</comment>
</discussion>
</discussions>
