<!-- notion-backup | exported 2026-12-23T06:40:43Z | id 1e53d2854726818885f5c6e37221036a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d2854726818885f5c6e37221036a as of 2026-10-24T05:15:04.986Z:
<page url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-8188-85f5-c6e37221036a">
<example-discussions>
<discussion id="discussion://1e53d285-4726-8188-85f5-c6e37221036a/1e53d285-4726-8188-85f5-c6e37221036a/7aa3d285-4726-82bd-b1af-03891537f378" comment-count="2" resolved="false" type="comment" context="page">
<comment id="4033d285-4726-80de-b164-001d7e03179b" url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a?d=7aa3d285472682bdb1af03891537f378&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T05:07:41.374Z">说白了让烟雾有了质量，可以浮起和落地</comment>
<comment id="4033d285-4726-8083-9613-001d210af18f" url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a?d=7aa3d285472682bdb1af03891537f378&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T05:07:56.827Z">浮力是加速度，不是力。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d2854726818885f5c6e37221036a","分类":"速度与力场","名称":"Gas Buoyancy","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
Gas Buoyancy 就是<b>变密度 N-S 方程在 Boussinesq 近似下残留下来的那个浮力项</b>，Houdini 把它简化成"直接往 <code>vel</code> 场上加一个沿 up 方向的加速度"，在压力投影之前施加。

密度差 → 重力 → 加速度这条链的输入

Houdini 的 Gas Buoyancy 几乎是逐字照抄一篇 2001 年 SIGGRAPH 论文里的一个公式。

<b>Fedkiw, Stam, Jensen — "Visual Simulation of Smoke", SIGGRAPH 2001, pp. 15–22</b>（PDF 在 Stanford：<code>graphics.stanford.edu/courses/cs448-01-spring/papers/fedkiw.pdf</code>）

原文的浮力公式跟 Houdini Gas Buoyancy 的内部计算<b>完全同构</b>：

| Houdini 参数 | 论文符号 |
| --- | --- |
| Buoyancy Lift | $\beta$ |
| Buoyancy Density | $\alpha$ |
| Ambient Temperature | $T_{amb}$ |
| density 场 | $\rho$ |

环境温度和参考温度：由python的参数栏表达式对lift生成一组系数<br />重力gravity：实际binding了gas buoyancy的一个lift参数和DIR指向

<b>Ambient Temperature（环境温度）会影响流体上升或下降，它参与了浮力（buoyancy）力的计算</b>。

## 与 density gravity 配合：蘑菇云与散度问题

<code>Gas Buoyance</code> 和 <code>density_gravity</code> 是配合使用的，它们共同模拟了流体力学中的现象——热对流（Convection）与蘑菇云形态。

- <b>爆炸核心（高温、低密度）：</b> <code>Gas Buoyance</code> 占据主导，极高的温度产生巨大的向上推力，带着中心的烟雾急速升腾。
- <b>外围与冷却区（低温、高密度粉尘）：</b> 随着烟雾上升，温度逐渐冷却耗散（<code>temperature</code> 降低），<code>Gas Buoyance</code> 的向上推力减弱；此时如果伴有大量的尘土（<code>density</code> 极高），<code>density_gravity</code> 的向下坠力开始占据主导。
- <b>视觉结果：</b> 中间的热气往上冲，边缘的重灰往下降，这两股力量在速度场中一“搓”，就自然而然卷出了标志性的“蘑菇状涡环（Vortex Ring）”。

<code>Gas Buoyance</code> 往上推，<code>density_gravity</code> 往下拉，<code>Gas Turbulence</code> 在里面乱搅和，<code>Gas Disturb</code> 还在边缘撕扯。

这些力全部以 $\Delta\mathbf{v}$ 的形式粗暴地加到了速度场上，这会导致一个问题：<b>速度场在数学上“碎裂”了</b>。有些地方的向量会疯狂挤在一起（导致流体体积无限压缩变小），有些地方的向量会向四面八方发散（导致流体无限膨胀爆炸）。这在物理上违背了不可压缩流体（Incompressible Fluid）的守恒定律。

所以，在最后，Houdini 必须执行一步强制修正：压力投影（Pressure Projection / Gas Project Non Divergent）
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-8188-85f5-c6e37221036a/1e53d285-4726-8188-85f5-c6e37221036a/7aa3d285-4726-82bd-b1af-03891537f378" comment-count="3" total-comment-count="3" resolved="false" type="comment" context="page">
<comment id="4033d285-4726-80de-b164-001d7e03179b" url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a?d=7aa3d285472682bdb1af03891537f378&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T05:07:41.374Z" by-you="true">说白了让烟雾有了质量，可以浮起和落地</comment>
<comment id="4033d285-4726-8083-9613-001d210af18f" url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a?d=7aa3d285472682bdb1af03891537f378&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T05:07:56.827Z" by-you="true">浮力是加速度，不是力。</comment>
<comment id="4033d285-4726-80b8-ade7-001db8b130bc" url="https://app.notion.com/p/1e53d2854726818885f5c6e37221036a?d=7aa3d285472682bdb1af03891537f378&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-24T05:08:08.802Z" by-you="true">根据这个温度差来计算一个向上的一个加速度</comment>
</discussion>
</discussions>
