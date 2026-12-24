<!-- notion-backup | exported 2026-12-23T06:39:10Z | id 21f3d2854726807ea122c16cd1edab0f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21f3d2854726807ea122c16cd1edab0f as of 2026-07-26T19:44:41.217Z:
<page url="https://app.notion.com/p/21f3d2854726807ea122c16cd1edab0f" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22d3d285-4726-808d-b9c6-007a5b95064d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21f3d2854726807ea122c16cd1edab0f","分类":"技巧","名称":"发射源Narrow Band优化步骤","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22d3d285-4726-808d-b9c6-007a5b95064d","name":"flipcontainer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/09f19eb6-e96d-457b-8881-b68fcdf27a77/flipcontainer.svg"}}</iconMetadata>
<content>
<bookmark source="https://www.sidefx.com/docs/houdini/fluid/narrowband.html" />

- <b>普通流程</b>：先把容器整块填满粒子，然后在第 1 帧再由 FLIP Solver 删除深层粒子。这样会瞬时占用大量内存，只是马上又被丢弃。
- <b>优化思路</b>：直接在 SOP 侧用一系列 VDB 节点构造 “窄带 SDF + 窄带粒子” 并写回 FLIP Object。这样第 0 帧就只有必要的粒子与体素，节省启动峰值内存，并让缓存体积与模拟域的真实工作集保持一致。

即使开启了 Narrow Band 求解器，在第 0 帧时依然会将整个体积填满粒子，然后在第 1 帧解算开始时，瞬间删掉几百万个内部粒子。这种做法会导致第 0 帧出现极端的内存峰值。

文档中展示的优化，是指在发射源（Source）生成的阶段，就直接利用 SDF 掩码，仅在窄带区域内散布粒子（如图右侧的恐龙轮廓），从而彻底避免了启动时的内存暴涨
</content>
</page>
