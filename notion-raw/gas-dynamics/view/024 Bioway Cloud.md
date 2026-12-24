<!-- notion-backup | exported 2026-12-23T06:37:16Z | id 2753d285472680dcb3d5d7ae1b751d21 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21 as of 2026-10-23T15:08:11.650Z:
<page url="https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<page-discussions discussion-count="1" url="pageDiscussions://2753d285-4726-80dc-b3d5-d7ae1b751d21">
<example-discussions>
<discussion id="discussion://2753d285-4726-80dc-b3d5-d7ae1b751d21/2753d285-4726-80dc-b3d5-d7ae1b751d21/2b23d285-4726-8069-95e8-001cfafef946" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2b23d285-4726-80d2-b9e2-001d2197310e" url="https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21?d=2b23d2854726806995e8001cfafef946&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-21T02:34:38.978Z">我反思了下积雨云的做法，根本还是缺少参考，导致一开始的大体动态就是全凭想象在做</comment>
</discussion>
<discussion id="discussion://2753d285-4726-80dc-b3d5-d7ae1b751d21/2753d285-4726-80dc-b3d5-d7ae1b751d21/7e93d285-4726-83c7-8794-031b2ab19efc" comment-count="1" resolved="true" type="comment" context="page">
<comment id="28b3d285-4726-802d-8de1-001deb3f5a21" url="https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21?d=7e93d285472683c78794031b2ab19efc&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-13T07:59:58.909Z">用disturb和turbulence高频扰动与多级噪声制造真实的云表面纹理。buoyancy和wind建立云体的整体轮廓与运动逻辑。</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21","分类":"燃烧与发射源","名称":"Bioway Cloud","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
<file source="../assets/2753d285472680dcb3d5d7ae1b751d21/billowy_cloud_sim.hip" />

### 动力学解算参数

首先调整基础参数——环境温度、Gas Dissipate、buoyancy 浮力、wind 风向和发射源设置，建立云体的整体轮廓与运动方向。然后添加 Gas Disturb、Gas Turbulence、Gas Configurement 等微解算器，通过高频扰动与多级噪声制造云表面纹理。

<image source="../assets/2753d285472680dcb3d5d7ae1b751d21/image.png" />

<image source="../assets/2753d285472680dcb3d5d7ae1b751d21/image.png" />

第1至13节涵盖以下内容：

- 发射源细节
- Turbulence 和 Disturb 的控制细节
- 为什么使用 Speed Field 作为 Disturbance 的控制场

解决这些问题后，进入第14至18节。

### 体积着色与灯光

<image source="../assets/2753d285472680dcb3d5d7ae1b751d21/屏幕截图_2025-10-25_045245.png" />

这是一个<b>体积云着色器</b>，按照正常的体积渲染衰减是达不到真实的衰减感，所以通过自定义密度曲线与各向异性曲线人为干涉光线穿透与散射层次，最终输入到 <code>kma_pyroshader1</code> 实现以下效果：

- 云层中心——高密度、强散射
- 云层边缘——密度衰减、散射柔和
- 通过多层各向异性模拟内亮外暗的层次

<image source="../assets/2753d285472680dcb3d5d7ae1b751d21/image.png">
通过snapshot来比对不同shader参数的影响
</image>

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="2" shown-count="2">
<discussion id="discussion://2753d285-4726-80dc-b3d5-d7ae1b751d21/2753d285-4726-80dc-b3d5-d7ae1b751d21/2b23d285-4726-8069-95e8-001cfafef946" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2b23d285-4726-80d2-b9e2-001d2197310e" url="https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21?d=2b23d2854726806995e8001cfafef946&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-11-21T02:34:38.978Z" by-you="true">我反思了下积雨云的做法，根本还是缺少参考，导致一开始的大体动态就是全凭想象在做</comment>
</discussion>
<discussion id="discussion://2753d285-4726-80dc-b3d5-d7ae1b751d21/2753d285-4726-80dc-b3d5-d7ae1b751d21/7e93d285-4726-83c7-8794-031b2ab19efc" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="28b3d285-4726-802d-8de1-001deb3f5a21" url="https://app.notion.com/p/2753d285472680dcb3d5d7ae1b751d21?d=7e93d285472683c78794031b2ab19efc&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-10-13T07:59:58.909Z" by-you="true">用disturb和turbulence高频扰动与多级噪声制造真实的云表面纹理。buoyancy和wind建立云体的整体轮廓与运动逻辑。</comment>
</discussion>
</discussions>
