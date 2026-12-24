<!-- notion-backup | exported 2026-12-22T22:03:30Z | id 2553d285472680e79a28e48c2b08f857 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d285472680e79a28e48c2b08f857 as of 2026-04-16T12:55:02.793Z:
<page url="https://app.notion.com/p/2553d285472680e79a28e48c2b08f857" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-809b-9740-007a2ac87d54">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d285472680e79a28e48c2b08f857","分类":"原理","名称":"<code>Volume Convolve</code> ","来源":"","状态":"Volume"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-809b-9740-007a2ac87d54","name":"volume","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/7c03e04d-43a7-42ca-8c5e-7efc52fb6d5e/volume.svg"}}</iconMetadata>
<content>
- 对输入的 <b>volume field</b>（例如密度 density、速度 velocity.x/y/z 等）进行 <b>卷积操作</b>。
- 卷积的意义就是把体积数据与一个 <b>kernel（卷积核）</b> 做滤波计算，得到新的体积结果。

常见用途：

- 模糊（blur）体积数据（比如把体积雾场 smoothing）。
- 锐化（sharpen）体积场。
- 检测边缘（edge detection）。
- 做类似图像处理里的高斯滤波、拉普拉斯算子，但对象是 <b>三维体素（voxels）</b>。
- 和 <b>Volume Blur</b> 节点相比：
  - Volume Blur 是内置好的 <b>高斯模糊卷积核</b>。
  - Volume Convolve 更通用，用户可以自己定义卷积核，做模糊、锐化、边缘检测等更多操作。

### 工作原理

数学形式上就是：

$V_{out}(x,y,z) = \sum_{i,j,k} V_{in}(x+i, y+j, z+k) \cdot K(i,j,k)$

其中：

- $V_{in}$ 是输入体积场。
- K 是卷积核（通常是 3×3×3 的权重矩阵，但在 Houdini 里可以设定更大）。
- 卷积核权重会决定滤波效果（模糊、锐化、边缘检测等）。

### 参数要点

- <b>Kernel Size</b>：卷积核的维度，控制计算区域大小。
- <b>Kernel Values</b>：卷积核的权重矩阵，可以自定义滤波行为。
- <b>Normalization</b>：是否对权重归一化，避免数值爆炸。
- <b>Mask/Filter</b>：可以只对特定 volume 进行卷积（例如仅对 density）。
</content>
</page>
