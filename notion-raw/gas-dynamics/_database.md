<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" inline="false" icon="attachment:c232ddd5-1a26-4d64-be13-746d3c70523a:7723.svg">
The title of this Database is: Gas Dynamics
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15">
The title of this Data Source is: Gas Dynamics
The description of this Data Source is: Flip · Pyro · Ocean

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:c232ddd5-1a26-4d64-be13-746d3c70523a:7723.svg","name":"Gas Dynamics","schema":{"Status":{"defaultOption":"线性空间与代数结构","groups":{"complete":[{"color":"green","name":"矩阵谱理论、判定与分解"}],"in_progress":[{"color":"blue","name":"线性映射、变换与矩阵运算"}],"to_do":[{"name":"线性空间与代数结构"}]},"name":"Status","type":"status"},"Tags":{"name":"Tags","options":[{"color":"blue","name":"Flip Solver"},{"color":"red","name":"Pyro Solver"},{"color":"green","name":"Dynamics"}],"type":"multi_select"},"主题":{"name":"主题","options":[{"color":"blue","name":"频谱与波形"},{"color":"green","name":"求值与位移"},{"color":"orange","name":"泡沫与着色"},{"color":"gray","name":"代码实现"}],"type":"select"},"分类":{"defaultOption":"边界与碰撞约束","groups":{"complete":[{"color":"green","name":"理论方程"}],"in_progress":[{"color":"blue","name":"压力投影去散度"}],"to_do":[{"color":"gray","name":"ocean layer"},{"color":"orange","name":"技巧"},{"color":"pink","name":"Solver Pipeline（主流程）"},{"color":"default","name":"边界与碰撞约束"},{"color":"brown","name":"解算框架与DOP结构"},{"color":"purple","name":"速度与力场"},{"color":"red","name":"燃烧与发射源"},{"color":"yellow","name":"场运算与滤波"},{"color":"green","name":"稀疏·GPU·性能"},{"color":"orange","name":"渲染·Look·观察"}]},"name":"分类","type":"status"},"名称":{"name":"名称","type":"title"},"开始日期":{"date_format":"MM/DD/YYYY","name":"开始日期","querySqlColumns":{"columns":[{"name":"date:开始日期:start","sqlType":"TEXT"},{"name":"date:开始日期:end","sqlType":"TEXT"},{"name":"date:开始日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"状态":{"defaultOption":"空间离散化与插值","groups":{"complete":[{"color":"green","name":"边界、粒子与代码实现"}],"in_progress":[{"color":"blue","name":"时间积分与求解策略"}],"to_do":[{"color":"gray","name":"插值"},{"color":"gray","name":"文章"},{"color":"gray","name":"偏微分方程"},{"name":"空间离散化与插值"}]},"name":"状态","type":"status"}},"url":"collection://28a3d285-4726-80bf-ba18-000b15096a15"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://28a3d285-4726-80bf-ba18-000b15096a15" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"名称" TEXT,
	"状态" TEXT, -- one of ["插值", "文章", "偏微分方程", "空间离散化与插值", "时间积分与求解策略", "边界、粒子与代码实现"] Default: "空间离散化与插值".
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"date:开始日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:开始日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:开始日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"主题" TEXT, -- one of ["频谱与波形", "求值与位移", "泡沫与着色", "代码实现"]
	"分类" TEXT, -- one of ["ocean layer", "技巧", "Solver Pipeline（主流程）", "边界与碰撞约束", "解算框架与DOP结构", "速度与力场", "燃烧与发射源", "场运算与滤波", "稀疏·GPU·性能", "渲染·Look·观察", "压力投影去散度", "理论方程"] Default: "边界与碰撞约束".
	"Tags" TEXT, -- JSON array with zero or more of ["Flip Solver", "Pyro Solver", "Dynamics"]
	"Status" TEXT -- one of ["线性空间与代数结构", "线性映射、变换与矩阵运算", "矩阵谱理论、判定与分解"] Default: "线性空间与代数结构".
)
</sqlite-table>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://28b3d285-4726-80fc-8a21-000caccb0ff2">
{"cardLayoutMode":"default","dataSourceUrl":"collection://28a3d285-4726-80bf-ba18-000b15096a15","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["技巧","Solver Pipeline（主流程）","边界与碰撞约束","压力投影去散度","ocean layer","解算框架与DOP结构","速度与力场","燃烧与发射源","场运算与滤波","稀疏·GPU·性能","理论方程","渲染·Look·观察"],"hiddenGroups":["理论方程","渲染·Look·观察"],"hideEmptyGroups":false,"property":"分类","propertyType":"status","sort":{"type":"manual"}},"name":"","type":"board"}
</view>
<view url="view://4023d285-4726-801f-8343-000cb1db85ce">
{"columnWidths":{"Status":200,"Tags":200,"主题":200,"分类":200,"名称":280,"开始日期":200,"日期":200,"状态":200},"dataSourceUrl":"collection://28a3d285-4726-80bf-ba18-000b15096a15","displayProperties":["名称","Status","分类","Tags","主题","开始日期","日期","状态"],"name":"","type":"table"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15">
The title of this Data Source is: Gas Dynamics
The description of this Data Source is: Flip · Pyro · Ocean

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:c232ddd5-1a26-4d64-be13-746d3c70523a:7723.svg","name":"Gas Dynamics","schema":{"Status":{"defaultOption":"线性空间与代数结构","groups":{"complete":[{"color":"green","name":"矩阵谱理论、判定与分解"}],"in_progress":[{"color":"blue","name":"线性映射、变换与矩阵运算"}],"to_do":[{"name":"线性空间与代数结构"}]},"name":"Status","type":"status"},"Tags":{"name":"Tags","options":[{"color":"blue","name":"Flip Solver"},{"color":"red","name":"Pyro Solver"},{"color":"green","name":"Dynamics"}],"type":"multi_select"},"主题":{"name":"主题","options":[{"color":"blue","name":"频谱与波形"},{"color":"green","name":"求值与位移"},{"color":"orange","name":"泡沫与着色"},{"color":"gray","name":"代码实现"}],"type":"select"},"分类":{"defaultOption":"边界与碰撞约束","groups":{"complete":[{"color":"green","name":"理论方程"}],"in_progress":[{"color":"blue","name":"压力投影去散度"}],"to_do":[{"color":"gray","name":"ocean layer"},{"color":"orange","name":"技巧"},{"color":"pink","name":"Solver Pipeline（主流程）"},{"color":"default","name":"边界与碰撞约束"},{"color":"brown","name":"解算框架与DOP结构"},{"color":"purple","name":"速度与力场"},{"color":"red","name":"燃烧与发射源"},{"color":"yellow","name":"场运算与滤波"},{"color":"green","name":"稀疏·GPU·性能"},{"color":"orange","name":"渲染·Look·观察"}]},"name":"分类","type":"status"},"名称":{"name":"名称","type":"title"},"开始日期":{"date_format":"MM/DD/YYYY","name":"开始日期","querySqlColumns":{"columns":[{"name":"date:开始日期:start","sqlType":"TEXT"},{"name":"date:开始日期:end","sqlType":"TEXT"},{"name":"date:开始日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"状态":{"defaultOption":"空间离散化与插值","groups":{"complete":[{"color":"green","name":"边界、粒子与代码实现"}],"in_progress":[{"color":"blue","name":"时间积分与求解策略"}],"to_do":[{"color":"gray","name":"插值"},{"color":"gray","name":"文章"},{"color":"gray","name":"偏微分方程"},{"name":"空间离散化与插值"}]},"name":"状态","type":"status"}},"url":"collection://28a3d285-4726-80bf-ba18-000b15096a15"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://28a3d285-4726-80bf-ba18-000b15096a15" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"名称" TEXT,
	"状态" TEXT, -- one of ["插值", "文章", "偏微分方程", "空间离散化与插值", "时间积分与求解策略", "边界、粒子与代码实现"] Default: "空间离散化与插值".
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"date:开始日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:开始日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:开始日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"主题" TEXT, -- one of ["频谱与波形", "求值与位移", "泡沫与着色", "代码实现"]
	"分类" TEXT, -- one of ["ocean layer", "技巧", "Solver Pipeline（主流程）", "边界与碰撞约束", "解算框架与DOP结构", "速度与力场", "燃烧与发射源", "场运算与滤波", "稀疏·GPU·性能", "渲染·Look·观察", "压力投影去散度", "理论方程"] Default: "边界与碰撞约束".
	"Tags" TEXT, -- JSON array with zero or more of ["Flip Solver", "Pyro Solver", "Dynamics"]
	"Status" TEXT -- one of ["线性空间与代数结构", "线性映射、变换与矩阵运算", "矩阵谱理论、判定与分解"] Default: "线性空间与代数结构".
)
</sqlite-table>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://28b3d285-4726-80fc-8a21-000caccb0ff2:
<view url="view://28b3d285-4726-80fc-8a21-000caccb0ff2">
{"cardLayoutMode":"default","dataSourceUrl":"collection://28a3d285-4726-80bf-ba18-000b15096a15","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["技巧","Solver Pipeline（主流程）","边界与碰撞约束","压力投影去散度","ocean layer","解算框架与DOP结构","速度与力场","燃烧与发射源","场运算与滤波","稀疏·GPU·性能","理论方程","渲染·Look·观察"],"hiddenGroups":["理论方程","渲染·Look·观察"],"hideEmptyGroups":false,"property":"分类","propertyType":"status","sort":{"type":"manual"}},"name":"","type":"board"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://4023d285-4726-801f-8343-000cb1db85ce:
<view url="view://4023d285-4726-801f-8343-000cb1db85ce">
{"columnWidths":{"Status":200,"Tags":200,"主题":200,"分类":200,"名称":280,"开始日期":200,"日期":200,"状态":200},"dataSourceUrl":"collection://28a3d285-4726-80bf-ba18-000b15096a15","displayProperties":["名称","Status","分类","Tags","主题","开始日期","日期","状态"],"name":"","type":"table"}
</view>
