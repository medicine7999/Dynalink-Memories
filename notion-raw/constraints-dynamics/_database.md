<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" inline="false" icon="attachment:2d512d19-4de6-42f8-9cf3-c4ded196be2e:7724.svg">
The title of this Database is: Constraints Dynamics
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378">
The title of this Data Source is: Constraints Dynamics
The description of this Data Source is: Vellum · Bullet · Particle

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:2d512d19-4de6-42f8-9cf3-c4ded196be2e:7724.svg","name":"Constraints Dynamics","schema":{"主题分组":{"name":"主题分组","options":[{"color":"blue","name":"基础原理"},{"color":"orange","name":"Bullet约束"},{"color":"purple","name":"Vellum约束"},{"color":"gray","name":"约束网络与DOP"},{"color":"green","name":"约束生成与编辑"},{"color":"pink","name":"模拟案例与应用"},{"color":"yellow","name":"POP与粒子"}],"type":"select"},"分类":{"defaultOption":"原理","groups":{"complete":[{"color":"green","name":"粒子"}],"in_progress":[{"color":"blue","name":"技巧"}],"to_do":[{"color":"purple","name":"约束"},{"color":"yellow","name":"原理"}]},"name":"分类","type":"status"},"名称":{"name":"名称","type":"title"},"求解器":{"name":"求解器","options":[{"color":"purple","name":"Vellum"},{"color":"orange","name":"Bullet"},{"color":"blue","name":"POP"},{"color":"gray","name":"通用"}],"type":"select"},"约束层级":{"name":"约束层级","options":[{"color":"purple","name":"位置"},{"color":"orange","name":"速度"},{"color":"gray","name":"无约束"}],"type":"select"}},"url":"collection://1e53d285-4726-804f-8b72-000b28d55378"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1e53d285-4726-804f-8b72-000b28d55378" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"约束层级" TEXT, -- one of ["位置", "速度", "无约束"]
	"主题分组" TEXT, -- one of ["基础原理", "Bullet约束", "Vellum约束", "约束网络与DOP", "约束生成与编辑", "模拟案例与应用", "POP与粒子"]
	"求解器" TEXT, -- one of ["Vellum", "Bullet", "POP", "通用"]
	"名称" TEXT,
	"分类" TEXT -- one of ["约束", "原理", "技巧", "粒子"] Default: "原理".
)
</sqlite-table>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://e541978f-8422-4e4b-add4-19f86f91ab83">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1e53d285-4726-804f-8b72-000b28d55378","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"disableBoardColorColumns":false,"groupOrder":["Bullet约束","POP与粒子","Vellum约束","基础原理","模拟案例与应用","约束生成与编辑","约束网络与DOP",null],"hiddenGroups":[null],"hideEmptyGroups":true,"property":"主题分组","propertyType":"select","sort":{"type":"manual"}},"name":"看板","type":"board"}
</view>
<view url="view://40f3d285-4726-806e-b51e-000c44b42eff">
{"dataSourceUrl":"collection://1e53d285-4726-804f-8b72-000b28d55378","displayProperties":["名称","主题分组","分类","求解器","约束层级"],"name":"","type":"table"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378">
The title of this Data Source is: Constraints Dynamics
The description of this Data Source is: Vellum · Bullet · Particle

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:2d512d19-4de6-42f8-9cf3-c4ded196be2e:7724.svg","name":"Constraints Dynamics","schema":{"主题分组":{"name":"主题分组","options":[{"color":"blue","name":"基础原理"},{"color":"orange","name":"Bullet约束"},{"color":"purple","name":"Vellum约束"},{"color":"gray","name":"约束网络与DOP"},{"color":"green","name":"约束生成与编辑"},{"color":"pink","name":"模拟案例与应用"},{"color":"yellow","name":"POP与粒子"}],"type":"select"},"分类":{"defaultOption":"原理","groups":{"complete":[{"color":"green","name":"粒子"}],"in_progress":[{"color":"blue","name":"技巧"}],"to_do":[{"color":"purple","name":"约束"},{"color":"yellow","name":"原理"}]},"name":"分类","type":"status"},"名称":{"name":"名称","type":"title"},"求解器":{"name":"求解器","options":[{"color":"purple","name":"Vellum"},{"color":"orange","name":"Bullet"},{"color":"blue","name":"POP"},{"color":"gray","name":"通用"}],"type":"select"},"约束层级":{"name":"约束层级","options":[{"color":"purple","name":"位置"},{"color":"orange","name":"速度"},{"color":"gray","name":"无约束"}],"type":"select"}},"url":"collection://1e53d285-4726-804f-8b72-000b28d55378"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1e53d285-4726-804f-8b72-000b28d55378" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"约束层级" TEXT, -- one of ["位置", "速度", "无约束"]
	"主题分组" TEXT, -- one of ["基础原理", "Bullet约束", "Vellum约束", "约束网络与DOP", "约束生成与编辑", "模拟案例与应用", "POP与粒子"]
	"求解器" TEXT, -- one of ["Vellum", "Bullet", "POP", "通用"]
	"名称" TEXT,
	"分类" TEXT -- one of ["约束", "原理", "技巧", "粒子"] Default: "原理".
)
</sqlite-table>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://e541978f-8422-4e4b-add4-19f86f91ab83:
<view url="view://e541978f-8422-4e4b-add4-19f86f91ab83">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1e53d285-4726-804f-8b72-000b28d55378","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"disableBoardColorColumns":false,"groupOrder":["Bullet约束","POP与粒子","Vellum约束","基础原理","模拟案例与应用","约束生成与编辑","约束网络与DOP",null],"hiddenGroups":[null],"hideEmptyGroups":true,"property":"主题分组","propertyType":"select","sort":{"type":"manual"}},"name":"看板","type":"board"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://40f3d285-4726-806e-b51e-000c44b42eff:
<view url="view://40f3d285-4726-806e-b51e-000c44b42eff">
{"dataSourceUrl":"collection://1e53d285-4726-804f-8b72-000b28d55378","displayProperties":["名称","主题分组","分类","求解器","约束层级"],"name":"","type":"table"}
</view>
