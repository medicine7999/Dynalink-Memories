<!-- notion-backup | exported 2026-12-22T22:01:00Z | id 2db3d2854726802aaceceb2d6ed7aae9 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2db3d2854726802aaceceb2d6ed7aae9 as of 2026-11-10T04:21:25.286Z:
<page url="https://app.notion.com/p/2db3d2854726802aaceceb2d6ed7aae9">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2db3d2854726802aaceceb2d6ed7aae9","主题分组":"模拟案例与应用","分类":"技巧","名称":"<b>对</b>rbd packed object<b>使用pop wrangle/pop wind等</b>","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
rbd packed object里的sop geometry/data name可对应识别

在simdata中找到geometry

更准确的说，bullet solver的data name就有一个点的对象，所以pop系列都可以使用

dop流程：bulletsolver用mutiply solver串连pop wind/pop wrangle

<p />

## 待办

- [ ] RBD Packed Object 在 DOP 里也是一种带有点级别运动属性的 DOP Object，因此 POP Solver 和operator能操作
</content>
</page>
