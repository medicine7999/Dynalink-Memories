<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" inline="false" icon="attachment:4b0e89eb-f726-4e9c-8981-44908b9d4975:7719.svg">
The title of this Database is: Scene Graph
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6">
The title of this Data Source is: Scene Graph

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:4b0e89eb-f726-4e9c-8981-44908b9d4975:7719.svg","name":"Scene Graph","schema":{"Status":{"defaultOption":"灯光","groups":{"to_do":[{"color":"gray","name":"OpenPBR"},{"color":"default","name":"灯光"},{"color":"green","name":"OpenUSD"},{"color":"orange","name":"Task"}]},"name":"Status","type":"status"},"名称":{"name":"名称","type":"title"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"网址":{"name":"网址","type":"url"},"问题 2":{"name":"问题 2","options":[{"color":"blue","name":"选项 1"}],"type":"multi_select"}},"url":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-805b-977c-000b3a7c78e6" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Status" TEXT, -- one of ["OpenPBR", "灯光", "OpenUSD", "Task"] Default: "灯光".
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"网址" TEXT,
	"名称" TEXT,
	"问题 2" TEXT -- JSON array with zero or more of ["选项 1"]
)
</sqlite-table>

<page-layout>
{"main":[{"type":"cover"},{"type":"title"},{"type":"properties"},{"type":"discussions"},{"type":"editor"}],"format":{"pageFullWidth":true}}
</page-layout>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://2a33d285-4726-803a-8897-000c55457cbe">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["灯光","合成","Task operator","OpenUSD"],"hideEmptyGroups":false,"property":"Status","propertyType":"status","sort":{"type":"manual"}},"name":"看板","type":"board"}
</view>
<view url="view://4013d285-4726-8006-a631-000cf2077646">
{"dataSourceUrl":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6","displayProperties":["名称","Status","日期","网址","问题 2"],"name":"","type":"table"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6">
The title of this Data Source is: Scene Graph

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:4b0e89eb-f726-4e9c-8981-44908b9d4975:7719.svg","name":"Scene Graph","schema":{"Status":{"defaultOption":"灯光","groups":{"to_do":[{"color":"gray","name":"OpenPBR"},{"color":"default","name":"灯光"},{"color":"green","name":"OpenUSD"},{"color":"orange","name":"Task"}]},"name":"Status","type":"status"},"名称":{"name":"名称","type":"title"},"日期":{"name":"日期","querySqlColumns":{"columns":[{"name":"date:日期:start","sqlType":"TEXT"},{"name":"date:日期:end","sqlType":"TEXT"},{"name":"date:日期:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"网址":{"name":"网址","type":"url"},"问题 2":{"name":"问题 2","options":[{"color":"blue","name":"选项 1"}],"type":"multi_select"}},"url":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://1dd3d285-4726-805b-977c-000b3a7c78e6" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Status" TEXT, -- one of ["OpenPBR", "灯光", "OpenUSD", "Task"] Default: "灯光".
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"网址" TEXT,
	"名称" TEXT,
	"问题 2" TEXT -- JSON array with zero or more of ["选项 1"]
)
</sqlite-table>

<page-layout>
{"main":[{"type":"cover"},{"type":"title"},{"type":"properties"},{"type":"discussions"},{"type":"editor"}],"format":{"pageFullWidth":true}}
</page-layout>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://2a33d285-4726-803a-8897-000c55457cbe:
<view url="view://2a33d285-4726-803a-8897-000c55457cbe">
{"cardLayoutMode":"default","dataSourceUrl":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupBy":"option","groupOrder":["灯光","合成","Task operator","OpenUSD"],"hideEmptyGroups":false,"property":"Status","propertyType":"status","sort":{"type":"manual"}},"name":"看板","type":"board"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://4013d285-4726-8006-a631-000cf2077646:
<view url="view://4013d285-4726-8006-a631-000cf2077646">
{"dataSourceUrl":"collection://1dd3d285-4726-805b-977c-000b3a7c78e6","displayProperties":["名称","Status","日期","网址","问题 2"],"name":"","type":"table"}
</view>
