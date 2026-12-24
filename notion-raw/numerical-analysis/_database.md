<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/1dd3d28547268070a8e0deb33a016219" inline="false" icon="attachment:a48ded8b-2fc2-434e-a178-14120eda2634:laplacian.svg">
The title of this Database is: Numerical Analysis
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5">
The title of this Data Source is: Numerical Analysis
The description of this Data Source is: 线性代数是数值分析的基石

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:a48ded8b-2fc2-434e-a178-14120eda2634:laplacian.svg","name":"Numerical Analysis","page_templates":[{"name":"Stencil Field","url":"https://app.notion.com/p/1e03d2854726809a9453ffe0b6164727"},{"name":"新页面","url":"https://app.notion.com/p/29c3d2854726809ba053fa1220d857d9"}],"schema":{"主题":{"name":"主题","options":[{"color":"blue","name":"线性代数：向量·映射·矩阵"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"}],"type":"select"},"名称":{"name":"名称","type":"title"}},"url":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"主题" TEXT, -- one of ["线性代数：向量·映射·矩阵", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分"]
	"名称" TEXT
)
</sqlite-table>

<templates>
<template id="1e03d285-4726-809a-9453-ffe0b6164727" name="Stencil Field"/>
<template id="29c3d285-4726-809b-a053-fa1220d857d9" name="新页面"/>
</templates>

<page-layout>
{"main":[{"type":"cover"},{"type":"title"},{"type":"properties"},{"type":"discussions"},{"type":"editor"}],"format":{"pageFullWidth":true}}
</page-layout>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://4013d285-4726-8085-9358-000c8fbdb0b4">
{"dataSourceUrl":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5","displayProperties":["名称","主题"],"name":"","type":"table"}
</view>
<view url="view://2983d285-4726-80b6-bb73-000cec4e30ce">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupOrder":["离散化·对流·时间积分","微积分·插值·逼近","矩阵性质与谱（Hessian/Jacobian/Laplacian）","线性方程组与迭代求解","PDE·算子·约束",null],"hiddenGroups":[null],"hideEmptyGroups":false,"property":"主题","propertyType":"select","sort":{"type":"manual"}},"name":"","type":"board"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://1dd3d285-4726-8027-87ce-000b8d46a3a5">
The title of this Data Source is: Numerical Analysis
The description of this Data Source is: 线性代数是数值分析的基石

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:a48ded8b-2fc2-434e-a178-14120eda2634:laplacian.svg","name":"Numerical Analysis","page_templates":[{"name":"Stencil Field","url":"https://app.notion.com/p/1e03d2854726809a9453ffe0b6164727"},{"name":"新页面","url":"https://app.notion.com/p/29c3d2854726809ba053fa1220d857d9"}],"schema":{"主题":{"name":"主题","options":[{"color":"blue","name":"线性代数：向量·映射·矩阵"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"}],"type":"select"},"名称":{"name":"名称","type":"title"}},"url":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-8027-87ce-000b8d46a3a5" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"主题" TEXT, -- one of ["线性代数：向量·映射·矩阵", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分"]
	"名称" TEXT
)
</sqlite-table>

<page-layout>
{"main":[{"type":"cover"},{"type":"title"},{"type":"properties"},{"type":"discussions"},{"type":"editor"}],"format":{"pageFullWidth":true}}
</page-layout>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://4013d285-4726-8085-9358-000c8fbdb0b4:
<view url="view://4013d285-4726-8085-9358-000c8fbdb0b4">
{"dataSourceUrl":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5","displayProperties":["名称","主题"],"name":"","type":"table"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://2983d285-4726-80b6-bb73-000cec4e30ce:
<view url="view://2983d285-4726-80b6-bb73-000cec4e30ce">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-8027-87ce-000b8d46a3a5","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupOrder":["离散化·对流·时间积分","微积分·插值·逼近","矩阵性质与谱（Hessian/Jacobian/Laplacian）","线性方程组与迭代求解","PDE·算子·约束",null],"hiddenGroups":[null],"hideEmptyGroups":false,"property":"主题","propertyType":"select","sort":{"type":"manual"}},"name":"","type":"board"}
</view>
