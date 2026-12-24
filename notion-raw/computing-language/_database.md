<!-- notion-backup | exported 2026-12-23T11:46:07Z -->
<database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" inline="false" icon="attachment:cbf5ceaa-a679-4b88-9add-fe13ae5a789e:7720.svg">
The title of this Database is: Computing Language
<ancestor-path></ancestor-path>
Here are the Database's Data Sources:
You can use the "fetch" tool on the URL of any Data Source to see its full schema configuration.
<data-sources>
<data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863">
The title of this Data Source is: Computing Language
The description of this Data Source is: HDK、VEX 底层、GPU/硬件、理论物理与方法论笔记

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:cbf5ceaa-a679-4b88-9add-fe13ae5a789e:7720.svg","name":"Computing Language","schema":{"主题":{"name":"主题","options":[{"color":"gray","name":"线性空间与向量基础"},{"color":"blue","name":"线性映射与变换"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"},{"color":"brown","name":"索引·综述·术语"}],"type":"select"},"分类":{"name":"分类","options":[{"color":"blue","name":"HDK与VEX"},{"color":"orange","name":"硬件"},{"color":"green","name":"方法论"},{"color":"pink","name":"剧本"}],"type":"select"},"名称":{"name":"名称","type":"title"}},"url":"collection://697b9f7e-c7ec-4357-a529-69053fad7863"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://697b9f7e-c7ec-4357-a529-69053fad7863" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"分类" TEXT, -- one of ["HDK与VEX", "硬件", "方法论", "剧本"]
	"名称" TEXT,
	"主题" TEXT -- one of ["线性空间与向量基础", "线性映射与变换", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分", "索引·综述·术语"]
)
</sqlite-table>
</data-source>
</data-sources>
Here are the Database's Views:
You can use the "fetch" tool on the URL of any View to see its full configuration.
<views>
<view url="view://4023d285-4726-801a-8942-000cad235e2a">
{"cardLayoutMode":"default","dataSourceUrl":"collection://697b9f7e-c7ec-4357-a529-69053fad7863","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupOrder":["HDK与VEX","硬件","方法论","剧本",null],"hiddenGroups":[null],"hideEmptyGroups":false,"property":"分类","propertyType":"select","sort":{"type":"manual"}},"name":"","type":"board"}
</view>
<view url="view://40f3d285-4726-8050-8794-000cab0b6749">
{"dataSourceUrl":"collection://697b9f7e-c7ec-4357-a529-69053fad7863","displayProperties":["名称","主题","分类"],"name":"","type":"table"}
</view>
</views>
</database>

<!-- data-source -->
<data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863">
The title of this Data Source is: Computing Language
The description of this Data Source is: HDK、VEX 底层、GPU/硬件、理论物理与方法论笔记

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"icon":"attachment:cbf5ceaa-a679-4b88-9add-fe13ae5a789e:7720.svg","name":"Computing Language","schema":{"主题":{"name":"主题","options":[{"color":"gray","name":"线性空间与向量基础"},{"color":"blue","name":"线性映射与变换"},{"color":"purple","name":"矩阵性质与谱（Hessian/Jacobian/Laplacian）"},{"color":"green","name":"线性方程组与迭代求解"},{"color":"yellow","name":"微积分·插值·逼近"},{"color":"red","name":"PDE·算子·约束"},{"color":"orange","name":"离散化·对流·时间积分"},{"color":"brown","name":"索引·综述·术语"}],"type":"select"},"分类":{"name":"分类","options":[{"color":"blue","name":"HDK与VEX"},{"color":"orange","name":"硬件"},{"color":"green","name":"方法论"},{"color":"pink","name":"剧本"}],"type":"select"},"名称":{"name":"名称","type":"title"}},"url":"collection://697b9f7e-c7ec-4357-a529-69053fad7863"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://697b9f7e-c7ec-4357-a529-69053fad7863" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"分类" TEXT, -- one of ["HDK与VEX", "硬件", "方法论", "剧本"]
	"名称" TEXT,
	"主题" TEXT -- one of ["线性空间与向量基础", "线性映射与变换", "矩阵性质与谱（Hessian/Jacobian/Laplacian）", "线性方程组与迭代求解", "微积分·插值·逼近", "PDE·算子·约束", "离散化·对流·时间积分", "索引·综述·术语"]
)
</sqlite-table>
</data-source>

<!-- view -->
Here is the result of "fetch" for the View with URL view://4023d285-4726-801a-8942-000cad235e2a:
<view url="view://4023d285-4726-801a-8942-000cad235e2a">
{"cardLayoutMode":"default","dataSourceUrl":"collection://697b9f7e-c7ec-4357-a529-69053fad7863","displayProperties":["名称"],"fullWidthProperties":[],"groupBy":{"groupOrder":["HDK与VEX","硬件","方法论","剧本",null],"hiddenGroups":[null],"hideEmptyGroups":false,"property":"分类","propertyType":"select","sort":{"type":"manual"}},"name":"","type":"board"}
</view>

<!-- view -->
Here is the result of "fetch" for the View with URL view://40f3d285-4726-8050-8794-000cab0b6749:
<view url="view://40f3d285-4726-8050-8794-000cab0b6749">
{"dataSourceUrl":"collection://697b9f7e-c7ec-4357-a529-69053fad7863","displayProperties":["名称","主题","分类"],"name":"","type":"table"}
</view>
