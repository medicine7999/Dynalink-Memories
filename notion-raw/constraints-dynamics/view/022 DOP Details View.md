<!-- notion-backup | exported 2026-12-22T21:50:00Z | id 4013d285472681eeb7c2e5448b0eefed -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4013d285472681eeb7c2e5448b0eefed as of 2026-11-10T04:21:23.943Z:
<page url="https://app.notion.com/p/4013d285472681eeb7c2e5448b0eefed">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4013d285472681eeb7c2e5448b0eefed","主题分组":"约束网络与DOP","分类":"技巧","名称":"DOP Details View","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<b>DOP Details View</b> 里的：

```javascript
rbdpackedobject3
datatype = SIM_Object
```

DOP 的 Object 在底层是一个 SIM\_Object 数据结构

左边：

```javascript
rbdpackedobject3
```

右边：

```javascript
datatype = SIM_Object
```

这意味着：

- 这是一个 Object
- 它是 DOP 数据树中的一个节点
- 它下面可以挂 Data

如果你展开 <code>rbdpackedobject3</code>，你会看到：

```javascript
rbdpackedobject3
    ├── RigidBody
    ├── Position
    ├── BulletData
    ├── ...
```

这些 Data 都是挂在这个 SIM\_Object 下面的

Solver 内部逻辑是：

```javascript
遍历 SIM_Object
    读取它下面的 Data
    修改它下面的 Data
```

Solver 不会去：

```javascript
Object A 修改 Object B 的 Data
```

除非通过 Relationship Data。

```javascript
affectors
groundplane2
rbdpackedobject3
rbdpackedobject11
```

说明：

- Object 之间通过关系矩阵（Affector Matrix）建立影响
- 但 Data 仍然是归属在各自 Object 下

```javascript
SIM_Object
    owns
        SIM_Data
```

这不是语义问题，是树结构问题。

在 DOP 里，作用域就是 SIM\_Data 所属的 SIM\_Object 节点。

- Object 是数据树节点
- Data 是子节点
- Solver 是遍历系统
</content>
</page>
