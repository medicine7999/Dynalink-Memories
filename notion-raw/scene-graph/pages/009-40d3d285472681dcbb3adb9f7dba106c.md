<!-- notion-backup | exported 2026-12-22T21:51:11Z | id 40d3d285472681dcbb3adb9f7dba106c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40d3d285472681dcbb3adb9f7dba106c as of 2026-11-26T14:04:03.003Z:
<page url="https://app.notion.com/p/40d3d285472681dcbb3adb9f7dba106c">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenUSD","date:日期:is_datetime":0,"date:日期:start":"2026-11-03","url":"https://app.notion.com/p/40d3d285472681dcbb3adb9f7dba106c","名称":"LOP 约束节点的实现：VEX 与 CHOP","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
基于 Houdini 22.0.368 的实测。这些 LOP 约束节点只有一半用 VEX 重写，Parent、Look At、Align、Pin 在 LOP 层用 VEX 计算，Blend、Follow Path、Points、Surface 内部仍是 CHOP 解算。

菜单里的 8 个约束只对应 6 个节点。Align 和 Pin 不是节点类型，只是 shelf 工具，都创建 parentconstraint：Align 关掉 position、scale、shear，只留旋转；Pin 关掉 rotation、scale、shear，只留位置。

Parent 和 Look At 内部没有 chopnet，核心是 LOP 层的 attribwrangle（parent、lookat）：用 usd\_worldtransform 取世界矩阵，算出新矩阵，再用 usd\_addtransform 写回。Look At 用 VEX 的 lookat() 和 maketransform()。内部 sopnet 从代码看只服务点实例目标，Parent 的 sopnet\_offset 服务 keep offset。普通 prim 的测试里这些 SOP wrangle 没有 cook，只 cook 了 LOP 层那一个 wrangle。

除 Blend 外，这几个的输入都有 constraintgetworldspace，Blend 用 10 个 geometry CHOP 做输入。使用 snippet 或逐 prim 变化时，走 foreach1 里的同款 CHOP，结果从 OUT\_VARIATION 读出。

Follow Path 容易被看成 SOP 层 VEX，因为 SOP 里有 get\_pos 这个 wrangle。但它只是把 position 夹到合法范围，再作为 pos 参数交给 constraintpath，真正沿曲线求位置的是这个 CHOP。

| 约束 | 是否转成 SOP | 计算方式 |
| --- | --- | --- |
| Look At | 否（点实例目标才用内部 sopnet） | LOP 层 VEX |
| Parent | 否（点实例目标、keep offset 才用内部 sopnet） | LOP 层 VEX |
| Align、Pin | 同 Parent | LOP 层 VEX（工具预设，实际就是 Parent Constraint） |
| Follow Path | 是 | Constraint Path CHOP |
| Points | 是 | Constraint Points CHOP |
| Surface | 是 | Constraint Surface CHOP |
| Blend | 是 | Constraint Blend CHOP |
</content>
</page>
