<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" inline="false" icon="attachment:f4905ebc-6126-4d60-aafa-3698c5dbe748:7726.svg">
The title of this Database is: Geometry Context
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad">
The title of this Data Source is: Geometry Context

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:f4905ebc-6126-4d60-aafa-3698c5dbe748:7726.svg","name":"Geometry Context","schema":{"主题":{"name":"主题","options":[{"color":"gray","name":"线性空间与向量基础"},{"color":"blue","name":"线性映射与变换"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"},{"color":"brown","name":"索引·综述·术语"}],"type":"select"},"分类":{"defaultOption":"原理","groups":{"in_progress":[{"color":"blue","name":"技巧"}],"to_do":[{"color":"gray","name":"Vellum"},{"color":"purple","name":"约束"},{"color":"yellow","name":"原理"}]},"name":"分类","type":"status"},"分类 1":{"name":"分类 1","options":[{"color":"blue","name":"HDK与VEX"},{"color":"orange","name":"硬件"},{"color":"purple","name":"理论物理"},{"color":"green","name":"方法论"},{"color":"pink","name":"博客草稿"}],"type":"select"},"名称":{"name":"名称","type":"title"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"来源":{"name":"来源","type":"text"},"标签":{"name":"标签","options":[{"color":"red","name":"权重插值"},{"color":"blue","name":"整理中"},{"color":"green","name":"已完成"}],"type":"multi_select"},"状态":{"defaultOption":"Geometry","groups":{"complete":[{"color":"green","name":"曲线"}],"in_progress":[{"color":"blue","name":"项目"}],"to_do":[{"color":"gray","name":"OpenVDB"},{"color":"brown","name":"Volume"},{"color":"red","name":"Geometry"}]},"name":"状态","type":"status"}},"url":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"名称" TEXT,
	"分类 1" TEXT, -- one of ["HDK与VEX", "硬件", "理论物理", "方法论", "博客草稿"]
	"分类" TEXT, -- one of ["Vellum", "约束", "原理", "技巧"] Default: "原理".
	"来源" TEXT,
	"主题" TEXT, -- one of ["线性空间与向量基础", "线性映射与变换", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分", "索引·综述·术语"]
	"状态" TEXT, -- one of ["OpenVDB", "Volume", "Geometry", "项目", "曲线"] Default: "Geometry".
	"标签" TEXT -- JSON array with zero or more of ["权重插值", "整理中", "已完成"]
)
</sqlite-table>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://28e3d285-4726-802b-9c2b-000c7a5f09f1">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["项目","Geometry","Volume"],"hideEmptyGroups":false,"property":"状态","propertyType":"status","sort":{"type":"manual"}},"name":"","type":"board"}
</view>
<view url="view://40f3d285-4726-8021-9482-000c7e976fe1">
{"dataSourceUrl":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad","displayProperties":["名称","主题","分类","分类 1","日期","来源","标签","状态"],"name":"","type":"table"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad">
The title of this Data Source is: Geometry Context

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:f4905ebc-6126-4d60-aafa-3698c5dbe748:7726.svg","name":"Geometry Context","schema":{"主题":{"name":"主题","options":[{"color":"gray","name":"线性空间与向量基础"},{"color":"blue","name":"线性映射与变换"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"},{"color":"brown","name":"索引·综述·术语"}],"type":"select"},"分类":{"defaultOption":"原理","groups":{"in_progress":[{"color":"blue","name":"技巧"}],"to_do":[{"color":"gray","name":"Vellum"},{"color":"purple","name":"约束"},{"color":"yellow","name":"原理"}]},"name":"分类","type":"status"},"分类 1":{"name":"分类 1","options":[{"color":"blue","name":"HDK与VEX"},{"color":"orange","name":"硬件"},{"color":"purple","name":"理论物理"},{"color":"green","name":"方法论"},{"color":"pink","name":"博客草稿"}],"type":"select"},"名称":{"name":"名称","type":"title"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"来源":{"name":"来源","type":"text"},"标签":{"name":"标签","options":[{"color":"red","name":"权重插值"},{"color":"blue","name":"整理中"},{"color":"green","name":"已完成"}],"type":"multi_select"},"状态":{"defaultOption":"Geometry","groups":{"complete":[{"color":"green","name":"曲线"}],"in_progress":[{"color":"blue","name":"项目"}],"to_do":[{"color":"gray","name":"OpenVDB"},{"color":"brown","name":"Volume"},{"color":"red","name":"Geometry"}]},"name":"状态","type":"status"}},"url":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"名称" TEXT,
	"分类 1" TEXT, -- one of ["HDK与VEX", "硬件", "理论物理", "方法论", "博客草稿"]
	"分类" TEXT, -- one of ["Vellum", "约束", "原理", "技巧"] Default: "原理".
	"来源" TEXT,
	"主题" TEXT, -- one of ["线性空间与向量基础", "线性映射与变换", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分", "索引·综述·术语"]
	"状态" TEXT, -- one of ["OpenVDB", "Volume", "Geometry", "项目", "曲线"] Default: "Geometry".
	"标签" TEXT -- JSON array with zero or more of ["权重插值", "整理中", "已完成"]
)
</sqlite-table>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://28e3d285-4726-802b-9c2b-000c7a5f09f1:
<view url="view://28e3d285-4726-802b-9c2b-000c7a5f09f1">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["项目","Geometry","Volume"],"hideEmptyGroups":false,"property":"状态","propertyType":"status","sort":{"type":"manual"}},"name":"","type":"board"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://40f3d285-4726-8021-9482-000c7e976fe1:
<view url="view://40f3d285-4726-8021-9482-000c7e976fe1">
{"dataSourceUrl":"collection://1dd3d285-4726-80a5-8740-000b0d79c9ad","displayProperties":["名称","主题","分类","分类 1","日期","来源","标签","状态"],"name":"","type":"table"}
</view>
