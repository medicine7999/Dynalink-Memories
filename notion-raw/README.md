# Notion 原样备份（2026-12-22 至 12-23 导出）

六个库的原样备份，作为还没审核、没融入讲解页的原料。每个库一个目录：

- `index.md`：全部页面清单，顺序和 Notion 表格视图一致，标出评论、附件数和最后编辑时间。
- `pages/`：每页原样文件，`序号-页面id.md`。内容是 Notion 原文（Notion 风格 Markdown：属性 JSON、mention、callout、颜色标签、LaTeX 原样），评论接在文件末尾 `<!-- notion-backup: comments -->` 之后。
- `view/`：便于阅读的副本，文件名是标题，图片和附件引用改成指向 `assets/` 的相对路径。
- `assets/<页面id>/`：图片和附件原文件。`assets-map.json` 是 Notion 文件引用到本地路径的对照。
- `_database.md`：数据库本身的定义（属性、选项、视图设置）。

| 库 | 页面 | 有评论的页 | 图片和附件 |
|---|---|---|---|
| Geometry Context | 72 | 10 | 17 |
| Constraints Dynamics | 57 | 13 | 24 |
| Gas Dynamics | 92 | 20 | 44 |
| Numerical Analysis | 43（另有 2 个页面模板在 templates/） | 6 | 7 |
| Scene Graph | 26 | 1 | 10 |
| Computing Language | 59 | 3 | 11 |

文中的 app.notion.com 链接指向原来的私人工作区，外人打不开，只作出处记录。
