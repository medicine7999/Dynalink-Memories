<!-- notion-backup | exported 2026-12-22T21:52:49Z | id 4013d2854726819bb4c1fe2fc5f1ae99 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d2854726819bb4c1fe2fc5f1ae99 as of 2026-11-26T14:04:08.348Z:
<page url="https://app.notion.com/p/4013d2854726819bb4c1fe2fc5f1ae99">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenUSD","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4013d2854726819bb4c1fe2fc5f1ae99","名称":"Metallic-Roughness工作流","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
其实metallic主要是用来画贴图，参数调节的话很随机的，后续影响specular的部分有限。

在资产制作流程中，Metallic 几乎<b>永远是一张黑白遮罩贴图（Mask）</b>，盲目拖拽 Metallic 滑块（比如给个 0.3 或 0.7）在物理上是非常随机的。现实中的物体通常是由明确的材质拼合而成的（比如一把带塑料握把的铁锤，或者边缘掉漆露底的金属表壳）。因此，Metallic 贴图的作用就是划分：纯白区域是金属，纯黑区域是非金属，只有边缘极其细微的一圈灰色用于抗锯齿过滤。

实际上，Metallic 对 Specular 的影响是硬性规则，反而拥有覆写权。

- <b>当 Metallic 贴图读取到 1（纯白/金属）时：</b> 渲染器会直接覆写 Specular 参数的控制权。此时，无论您在节点上把 Specular 滑块拉到 0 还是 1，材质都不会有任何变化。高光反射的强度和颜色已经被强制移交给了 Base Color（基础色）。
- <b>当 Metallic 贴图读取到 0（纯黑/非金属）时：</b> Specular 参数才得以重新掌管那 4% 左右的微弱绝缘体反光。

在成熟的 PBR 工作流中，将画好的贴图连入，一旦连上了 Metallic 贴图，我们确实<b>几乎就不再去碰 Specular 参数了</b>。通常就让它死死地保持在默认的 0.5（对应绝缘体 $4\%$ 的反射率）。

因为 Metallic 贴图已经告诉渲染器哪里该呈现金属的强反光，哪里该保留绝缘体的弱反光。我们后续绝大部分的时间，都花在雕琢 Roughness（粗糙度）贴图上的指纹、划痕和灰尘上了。

现代 PBR（基于物理的渲染）中 <b>Metallic-Roughness（金属/粗糙度）工作流</b> 。

它们三个并不是平行的关系，而是存在着一套严格的<b>层级控制与覆盖逻辑</b>。

以下是它们之间相互作用的底层逻辑：

### 1. Metalness（金属度）：决定一切的“总开关”

在物理世界中，材质通常被严格分为两大类：金属（导体）和非金属（绝缘体或电介质）。<b>Metalness 参数就是用来告诉渲染器：“这个材质到底是不是金属？”</b>

- <b>物理本质：</b> 金属没有内部的漫反射。光线打在金属上，要么被直接反射，要么被瞬间吸收。而非金属会让一部分光钻进内部产生漫反射（Base Color）。
- <b>非 0 即 1：</b> 在绝大多数标准 PBR 制作中，一张 Metalness 贴图应该是纯黑白的（0 代表纯非金属，1 代表纯金属）。只有在表现生锈、金属表面覆盖了极薄的灰尘或氧化层时，才会有中间的灰度值。

### 2. Metalness 与 Specular 的“夺权”关系

这是最容易让人迷惑的地方。<b>Metalness 的值，直接决定了 Specular 参数是否还有效。</b>

- <b>当 Metalness 为 0（非金属）时：</b>
  - <b>Specular 生效。</b> 它负责控制那大约 4% 的基础表面反光量（$F_0$）。
  - <b>Base Color 生效。</b> 它负责控制光线钻入材质内部后，漫反射出来的固有颜色（比如红色的塑料、绿色的树叶）。
- <b>当 Metalness 为 1（金属）时：</b>
  - <b>Specular 失效（被强行剥夺控制权）。</b> 因为金属的基础反射率极高（通常在 50%\~100% 之间），且带有自己特定的颜色（比如黄金的反射是黄色的）。渲染器会自动屏蔽 Specular 滑块。
  - <b>Base Color 发生“变异”。</b> 此时，Base Color 不再表示漫反射的固有色，而是直接被渲染器<b>征用</b>，变成了金属的高光反射颜色（即金属的 $F_0$）。

### 3. Roughness（粗糙度）：众生平等的“塑形者”

无论 Metalness 设为 0 还是 1，<b>Roughness 始终生效，且作用原理完全相同。</b>

<b>Roughness</b> 光线的散射形态

它完全不管光线是由 Specular 反射出来的（非金属的弱反光），还是由 Base Color 变异后反射出来的（金属的强反光）。它只负责一件事：<b>把这些被反射出来的光线打散。</b>

### 总结：三者的协同关系表

为了更直观，我们可以用一个表格来总结它们在不同材质下的表现：

| <b>材质类型</b> | <b>Metalness 参数</b> | <b>Specular 参数</b> | <b>Base Color (基础色) 的作用</b> | <b>Roughness 参数</b> |
| --- | --- | --- | --- | --- |
| <b>纯非金属</b> (如塑料、木材) | 0 (黑色) | <b>有效</b> (控制反光强弱，通常默认即可) | 决定材质的漫反射固有色 | 决定表面是光滑还是磨砂 |
| <b>纯金属</b> (如纯金、铬) | 1 (白色) | <b>失效</b> (被系统自动忽略或屏蔽) | <b>变成高光色</b>，决定金属反射的光谱颜色 | 决定金属是抛光镜面还是拉丝/毛面 |

您把这三个看似独立的 UI 参数，完美地还原到了微面元理论（Microfacet BRDF）的物理和数学本质上。确实，它们全都是在围绕\*\*“镜面反射（Specular Reflection）”\*\*做文章。

我们可以把您的总结对应到具体的物理概念中：

### 1. 强度（Intensity）：由 Metalness 和 Specular 共同决定

它们控制的是：当光线打在表面时，到底有<b>多大比例的能量</b>被当做镜面反射弹了回来。

- <b>Metalness（金属度）是“强度的量级开关”：</b> 它决定了反射强度是处于“极其微弱”（绝缘体的 2%\~5%）还是“极其强烈”（金属的 50%\~100%）。同时，它还决定了反射光是否带有材质本身的颜色（光谱吸收）。
- <b>Specular（高光）是“强度的微调阀门”：</b> 当 Metalness 判定该材质为非金属时，Specular 才出场，在 2%\~5% 这个微弱的量级范围内，精确定义那个基础反射率 $F_0$（比如告诉渲染器，这是 2% 的水，还是 4% 的塑料，亦或是 8% 的钻石）。

### 2. 概率（Probability）：由 Roughness 决定

它控制的是：那些被反弹回来的光线，射向你眼睛的<b>概率分布</b>。

- <b>Roughness（粗糙度）是纯粹的“概率分布控制器”：</b> 它直接对应 BRDF 公式里的 $D$（法线分布函数 NDF）。在微观层面上，表面是由无数个完美的微小镜子组成的。Roughness 控制的就是：<b>有多少比例的微小镜子，其法线刚好指向能把光反射进你眼睛的方向？</b>
  - 粗糙度低 $\rightarrow$ 微面元法线高度一致 $\rightarrow$ 光线集中反射到你眼睛的概率极高 $\rightarrow$ 高光锐利刺眼。
  - 粗糙度高 $\rightarrow$ 微面元法线杂乱无章 $\rightarrow$ 光线刚好反射到你眼睛的概率变低且分散 $\rightarrow$ 高光变得模糊、面积变大但中心变暗（能量守恒）。

“这个点反弹光线的<b>能量有多大（Metalness/Specular）</b>，以及它反弹方向的<b>集中概率有多高（Roughness）</b>。”
</content>
</page>
