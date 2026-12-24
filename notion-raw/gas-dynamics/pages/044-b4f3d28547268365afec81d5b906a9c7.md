<!-- notion-backup | exported 2026-12-23T11:37:30Z | id b4f3d28547268365afec81d5b906a9c7 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/b4f3d28547268365afec81d5b906a9c7 as of 2026-11-17T08:24:37.412Z:
<page url="https://app.notion.com/p/b4f3d28547268365afec81d5b906a9c7">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/b4f3d28547268365afec81d5b906a9c7","分类":"边界与碰撞约束","名称":"FLIP 窄带字段的有效域","状态":"文章"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## 核心记录

> 域内只有 <code>surface</code> SDF 是真实的。<code>vel</code>、<code>pressure</code>、<code>surfaceweights</code> 都只在它的 $|\phi| < \text{bandwidth}$ 内有效；出了带就是“未解算”（unresolved / inactive）。

## 理解

- <code>surface</code> SDF（$\phi$）定义液面附近的有符号距离场与窄带范围。
- <code>vel</code>、<code>pressure</code>、<code>surfaceweights</code> 在该窄带内才有可解释的求解数据。
- 带外的值应视为未激活或未求解，不应直接当成物理上的零值。

> 这条记录强调的是窄带字段的有效范围；具体哪些字段被激活、如何外推，仍以对应 FLIP Solver 配置为准。
</content>
</page>
