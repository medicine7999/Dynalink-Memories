<!-- notion-backup | exported 2026-12-23T06:42:35Z | id 1e03d285472681f2a511e6c2389694f4 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4 as of 2026-12-07T14:11:42.170Z:
<page url="https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4">
<page-discussions discussion-count="1" url="pageDiscussions://1e03d285-4726-81f2-a511-e6c2389694f4">
<example-discussions>
<discussion id="discussion://1e03d285-4726-81f2-a511-e6c2389694f4/1e03d285-4726-81f2-a511-e6c2389694f4/40d3d285-4726-8052-8337-001c588798c8" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-80b6-81cf-001d3fdf2937" url="https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4?d=40d3d285472680528337001c588798c8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T21:38:29.437Z">要结合我之前检查的高频vex function，参考Claude的对话<br /></comment>
</discussion>
<discussion id="discussion://1e03d285-4726-81f2-a511-e6c2389694f4/1e03d285-4726-81f2-a511-e6c2389694f4/8c73d285-4726-83ba-8a54-0365295f3dd0" comment-count="1" resolved="true" type="comment" context="page">
<comment id="3073d285-4726-800a-bf4c-001d496cf2c5" url="https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4?d=8c73d285472683ba8a540365295f3dd0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-02-14T19:59:21.473Z">错了，还可以更细致</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4","主题":"索引·综述·术语","分类":"原理","分类 1":"HDK与VEX","名称":"VEX 与 VOP：按语义查找","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
VEX 是表达式语言；VOP 是用节点连接来构造程序的图形网络，Houdini 会将 VOP 网络编译成 VEX。两者相关，但不是一一对应：VOP 节点不一定对应同名 VEX 函数，VEX 函数也不一定有对应节点。[\[1\]](https://www.sidefx.com/docs/houdini/vex) [\[2\]](https://www.sidefx.com/docs/houdini/nodes/vop/index.html)

向量和数值运算可以跨几何与着色场景复用；属性读取、几何操作及可用函数则受 VEX 执行上下文影响。[\[3\]](https://www.sidefx.com/docs/houdini/vex/functions)

## 按问题查 VEX

| 要做什么 | 常见函数 / 写法 | 关键区别 |
| --- | --- | --- |
| 读写属性 | <code>@P</code>、<code>@N</code>；<code>point()</code>、<code>prim()</code>、<code>vertex()</code>、<code>detail()</code>、<code>attrib()</code>；<code>setpointattrib()</code> 等 | <code>@P</code> 是绑定属性的变量，不是函数；<code>primintrinsic()</code> / <code>detailintrinsic()</code> 读取内置属性。 |
| 查找空间位置 | <code>nearpoint()</code>、<code>nearpoints()</code>、<code>pcfind()</code>、<code>xyzdist()</code>、<code>minpos()</code>、<code>intersect()</code> | <code>pcfind()</code> 直接返回结果；<code>pcopen()</code> 返回句柄，再用 <code>pciterate()</code> / <code>pcimport()</code> 逐项读取。 |
| 查拓扑邻接 | <code>neighbours()</code>、<code>neighbourcount()</code>、<code>polyneighbours()</code>、<code>vertexnext()</code> | 查的是网格连接关系，不是空间半径内的近邻。 |
| 做数学与变换 | <code>dot()</code>、<code>cross()</code>、<code>length()</code>、<code>normalize()</code>；矩阵与四元数运算 | 适合向量、方向、旋转和坐标变换；相关线性代数见 <mention url="https://app.notion.com/p/2fd3d285472680f5abdaf93658da7975">向量的积：点积、外积、叉积</mention> 与 <mention url="https://app.notion.com/p/4063d28547268119bf60cc8ed65ade6e">矩阵：由线性映射规则推出的结构与变换编码</mention>。 |
| 重映射与插值 | <code>fit()</code>、<code>fit01()</code>、<code>efit()</code>、<code>clamp()</code>、<code>smooth()</code>、<code>chramp()</code>、<code>spline()</code>、<code>lerp()</code>、<code>slerp()</code> | <code>fit</code> 改变数值区间；<code>chramp</code> / <code>spline</code> 按曲线映射；插值在已知值之间求值。 |
| 分组与筛选 | <code>inpointgroup()</code>、<code>setpointgroup()</code>、<code>expandpointgroup()</code>；比较、逻辑与 <code>if</code> | mask 是数值选择信号；group 是几何元素集合。Connectivity / Cluster SOP 是节点，不是 VEX 函数。 |
| 创建或修改几何 | <code>addpoint()</code>、<code>addprim()</code>、<code>removeprim()</code>、<code>setpointattrib()</code> 等 | 几何写入与普通数值计算不同；应区分属性赋值、拓扑修改和 SOP 节点操作。 |
| 处理数组、字符串与字典 | <code>append()</code>、<code>find()</code>、<code>slice()</code>、<code>split()</code>、<code>sprintf()</code>、<code>keys()</code> | 这是数据组织与检索，不属于向量运算；VEX 函数索引按这些类型另有分类。 |
| 生成程序化信号 | <code>rand()</code>、<code>noise()</code>、<code>curlnoise()</code> | 随机值、连续噪声与向量场是不同用途；注意输入坐标、时间和上下文。 |
| 测量几何 | <code>distance()</code>、<code>getbbox()</code>、<code>primarclen()</code>、<code>surfacedist()</code> | 函数负责取值或计算；Measure SOP 等节点负责把测量流程封装成几何操作。 |

## VOP 节点层

| 节点用途 | 代表节点 | 读法 |
| --- | --- | --- |
| 算术与向量 | Add、Multiply、Length、Dot Product、Cross Product | 把基础表达式拆成可视化运算。 |
| 区间与曲线 | Fit Range、Mix / Lerp、Ramp、Bias、Gain | 节点名不保证存在同名 VEX 函数；例如 Bias / Gain 是 VOP 节点。 |
| 比较与分支 | Compare、And、Or、Not、Switch | 生成条件、选择或分支信号。 |
| 属性与上下文 | Bind、Global Variables、Attribute VOP 的输入/输出节点 | 从当前网络上下文取得数据，再把结果写回。 |
| 矩阵与旋转 | 构造、拆分、转换矩阵或四元数的节点 | 具体节点名随网络类型而异，先确认其输入输出类型。 |

## 使用时记住

- <b>先问它处理什么，再找名字</b>：数据读写、空间查询、数学映射、分组筛选、数据结构、几何修改。
- <b>区分四种对象</b>：VEX 函数、VEX 变量（如 <code>@P</code>）、VOP 节点、SOP 节点；它们可以协作，但不能混称。
- <b>核对上下文与版本</b>：VEX 函数是否可用取决于执行上下文；完整名称、签名和限制以 Houdini 22 函数索引为准。[\[3\]](https://www.sidefx.com/docs/houdini/vex/functions)
- 本页是语义地图，不是完整函数清单；索引覆盖数组、属性、几何、数学、字符串、USD 等更多类别。[\[3\]](https://www.sidefx.com/docs/houdini/vex/functions)
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://1e03d285-4726-81f2-a511-e6c2389694f4/1e03d285-4726-81f2-a511-e6c2389694f4/40d3d285-4726-8052-8337-001c588798c8" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-80b6-81cf-001d3fdf2937" url="https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4?d=40d3d285472680528337001c588798c8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T21:38:29.437Z" by-you="true">要结合我之前检查的高频vex function，参考Claude的对话<br /></comment>
</discussion>
<discussion id="discussion://1e03d285-4726-81f2-a511-e6c2389694f4/1e03d285-4726-81f2-a511-e6c2389694f4/8c73d285-4726-83ba-8a54-0365295f3dd0" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="3073d285-4726-800a-bf4c-001d496cf2c5" url="https://app.notion.com/p/1e03d285472681f2a511e6c2389694f4?d=8c73d285472683ba8a540365295f3dd0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-02-14T19:59:21.473Z" by-you="true">错了，还可以更细致</comment>
</discussion>
</discussions>
