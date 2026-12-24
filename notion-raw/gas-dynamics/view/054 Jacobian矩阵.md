<!-- notion-backup | exported 2026-12-23T06:40:31Z | id 21b3d28547268019b6bddc13671a343f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21b3d28547268019b6bddc13671a343f as of 2026-10-31T09:57:16.373Z:
<page url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<page-discussions discussion-count="1" url="pageDiscussions://21b3d285-4726-8019-b6bd-dc13671a343f">
<example-discussions>
<discussion id="discussion://21b3d285-4726-8019-b6bd-dc13671a343f/21b3d285-4726-8019-b6bd-dc13671a343f/5dc3d285-4726-8201-8ccd-036d758494c7" comment-count="2" resolved="false" type="comment" context="page">
<comment id="2573d285-4726-807a-b89b-001d56b2c7f7" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T18:07:05.688Z">本质上是利用波动的<b>梯度方向</b>计算水平位移：高度场的梯度就是水平运动方向。在实现上，有时会乘一个比例因子（chop amount）来控制水平位移强度。chop的来源！</comment>
<comment id="2573d285-4726-80f9-bfeb-001dd20e0767" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T18:57:27.508Z">而位移场最后再驱动网格的点displacement</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21b3d28547268019b6bddc13671a343f","主题":"求值与位移","分类":"ocean layer","名称":"<b>Jacobian矩阵</b>","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
<p>
Jacobian 发生在 <b>Ocean Evaluate</b> <code>oceanSampleLayers()</code> 
</p>

- <b>Ocean Spectrum</b>：
  <p>
  只负责在频谱域生成波高场（height spectrum）、水平位移场（displacement spectrum）、以及可选的法线谱和 Jacobian 相关的频谱（梯度频谱）。
  </p>

  <p>
  如果在 Spectrum 节点启用了 <b>Compute Normals </b>或 <b>Compute Foam</b>，它会额外存储 X/Z 位移的偏导频谱（这是 Jacobian 在频域的输入数据）。
  </p>
- <b>Ocean Evaluate</b>：
  <p>
  在 IFFT 将频谱转换到空间域之后，会在采样位置计算
  </p>

  <p>
  $\frac{\partial D_x}{\partial x},\quad \frac{\partial D_x}{\partial z},\quad \frac{\partial D_z}{\partial x},\quad \frac{\partial D_z}{\partial z}$
  </p>

  <p>
  这四个值组成 2×2 Jacobian 矩阵。
  </p>

  <p>
  这个 Jacobian 会直接用于：
  </p>

  1. 计算 shading 法线（切向量叉积）
  2. 计算局部面积变化（泡沫 mask）
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://21b3d285-4726-8019-b6bd-dc13671a343f/21b3d285-4726-8019-b6bd-dc13671a343f/5dc3d285-4726-8201-8ccd-036d758494c7" comment-count="6" total-comment-count="6" resolved="false" type="comment" context="page">
<comment id="2573d285-4726-807a-b89b-001d56b2c7f7" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T18:07:05.688Z" by-you="true">本质上是利用波动的<b>梯度方向</b>计算水平位移：高度场的梯度就是水平运动方向。在实现上，有时会乘一个比例因子（chop amount）来控制水平位移强度。chop的来源！</comment>
<comment id="2573d285-4726-80f9-bfeb-001dd20e0767" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T18:57:27.508Z" by-you="true">而位移场最后再驱动网格的点displacement</comment>
<comment id="2573d285-4726-8090-a469-001dbc03db25" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T19:00:45.180Z" by-you="true">FFT洋面模拟中，频谱是不包含时间的也就是速度场依靠空间域中，对位移场做时间的微分得速度场</comment>
<comment id="2573d285-4726-8013-8a59-001dc3a52132" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T19:38:47.238Z" by-you="true">色散关系在频谱阶段的作用<br />色散关系  在频谱阶段就算好，是为了：<br />在时间推进时直接查表 ，避免重复开方、tanh 计算。<br />还能做频率域的裁剪或滤波（例如浅水波、抗 aliasing）。<br /><br />所以频谱阶段“定义”了色散关系，但不会用它立刻去改动幅度或相位——它只是为后续时间演化提供参数。</comment>
<comment id="2573d285-4726-8086-875b-001d975f57b5" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-08-22T19:42:57.212Z" by-you="true">IFFT 的优势是降低了整体合成的复杂度（从  到 ），并且让色散关系查表的次数固定为“模式数”而不是“模式数 × 采样点数”。所以它间接减少了查表量，但本质上它的目的是批量高效地把频域结果变成空间域结果。</comment>
<comment id="2b03d285-4726-806f-9f54-001d346c60bc" url="https://app.notion.com/p/21b3d28547268019b6bddc13671a343f?d=5dc3d285472682018ccd036d758494c7&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-19T07:33:52.609Z" by-you="true"><b>cos/sin</b> 只是 IFFT 展开的数学工具<br /><br /></comment>
</discussion>
</discussions>
