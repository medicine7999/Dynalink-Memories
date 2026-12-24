# LOP 约束节点的实现：VEX 与 CHOP
<!-- refs: 1 -->

这里的约束是变换约束，把一个 prim 的变换绑到另一个 prim 上（Parent、Look At、沿曲线走这一类），不是 Constraints Dynamics 里 Bullet / Vellum 的动力学约束，两者只是名字相同。下面的正文是原页原文，一字未改，图把它的结论画成菜单项 → 节点 → 实现的对照（补写）。

基于 Houdini 22.0.368 的实测。这些 LOP 约束节点只有一半用 VEX 重写，Parent、Look At、Align、Pin 在 LOP 层用 VEX 计算，Blend、Follow Path、Points、Surface 内部仍是 CHOP 解算。

菜单里的 8 个约束只对应 6 个节点。Align 和 Pin 不是节点类型，只是 shelf 工具，都创建 parentconstraint：Align 关掉 position、scale、shear，只留旋转；Pin 关掉 rotation、scale、shear，只留位置。

Parent 和 Look At 内部没有 chopnet，核心是 LOP 层的 attribwrangle（parent、lookat）：用 usd_worldtransform 取世界矩阵，算出新矩阵，再用 usd_addtransform 写回。Look At 用 VEX 的 lookat() 和 maketransform()。内部 sopnet 从代码看只服务点实例目标，Parent 的 sopnet_offset 服务 keep offset。普通 prim 的测试里这些 SOP wrangle 没有 cook，只 cook 了 LOP 层那一个 wrangle。

除 Blend 外，这几个的输入都有 constraintgetworldspace，Blend 用 10 个 geometry CHOP 做输入。使用 snippet 或逐 prim 变化时，走 foreach1 里的同款 CHOP，结果从 OUT_VARIATION 读出。

Follow Path 容易被看成 SOP 层 VEX，因为 SOP 里有 get_pos 这个 wrangle。但它只是把 position 夹到合法范围，再作为 pos 参数交给 constraintpath，真正沿曲线求位置的是这个 CHOP。

| 约束 | 是否转成 SOP | 计算方式 |
| --- | --- | --- |
| Look At | 否（点实例目标才用内部 sopnet） | LOP 层 VEX |
| Parent | 否（点实例目标、keep offset 才用内部 sopnet） | LOP 层 VEX |
| Align、Pin | 同 Parent | LOP 层 VEX（工具预设，实际就是 Parent Constraint） |
| Follow Path | 是 | Constraint Path CHOP |
| Points | 是 | Constraint Points CHOP |
| Surface | 是 | Constraint Surface CHOP |
| Blend | 是 | Constraint Blend CHOP |

> 原笔记：LOP 约束节点的实现：VEX 与 CHOP
