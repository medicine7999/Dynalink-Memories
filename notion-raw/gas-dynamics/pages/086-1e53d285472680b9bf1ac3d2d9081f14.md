<!-- notion-backup | exported 2026-12-23T11:38:06Z | id 1e53d285472680b9bf1ac3d2d9081f14 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14 as of 2026-01-12T18:49:01.411Z:
<page url="https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<page-discussions discussion-count="1" url="pageDiscussions://1e53d285-4726-80b9-bf1a-c3d2d9081f14">
<example-discussions>
<discussion id="discussion://1e53d285-4726-80b9-bf1a-c3d2d9081f14/1e53d285-4726-80b9-bf1a-c3d2d9081f14/7fe3d285-4726-82ab-b843-83611fed9141" comment-count="1" resolved="false" type="comment" context="page">
<comment id="1e53d285-4726-8043-a45c-001d0ef6e9c5" url="https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14?d=7fe3d285472682abb84383611fed9141&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-04-30T17:20:01.082Z">Gas advect field就是在对surface场进行更新</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14","分类":"ocean layer","名称":"输出Surface Field（SDF）","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
在 Houdini 的 FLIP 流程里，<code>surface</code> 是水体的 SDF（Signed Distance Field）维持表面的那一层场

每帧把由 Ocean Spectrum/Ocean Evaluate 生成的 <code>surface</code> 场引入 DOP，相当于告诉求解器这里本来就有一层 0 等位面的水

如果不引入surface场，流体粒子就会在重力的作用下坠落

即使手动删除粒子，下个时间步仍会根据 SDF Reseeding，表面形状因此被持续撑住

<p />

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e53d285-4726-80b9-bf1a-c3d2d9081f14/1e53d285-4726-80b9-bf1a-c3d2d9081f14/7fe3d285-4726-82ab-b843-83611fed9141" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="1e53d285-4726-8043-a45c-001d0ef6e9c5" url="https://app.notion.com/p/1e53d285472680b9bf1ac3d2d9081f14?d=7fe3d285472682abb84383611fed9141&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-04-30T17:20:01.082Z" by-you="true">Gas advect field就是在对surface场进行更新</comment>
</discussion>
</discussions>
