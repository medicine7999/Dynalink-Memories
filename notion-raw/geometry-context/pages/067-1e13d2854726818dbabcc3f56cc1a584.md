<!-- notion-backup | exported 2026-12-23T06:41:29Z | id 1e13d2854726818dbabcc3f56cc1a584 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584 as of 2026-02-05T11:10:19.088Z:
<page url="https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584">
<page-discussions discussion-count="1" url="pageDiscussions://1e13d285-4726-818d-babc-c3f56cc1a584">
<example-discussions>
<discussion id="discussion://1e13d285-4726-818d-babc-c3f56cc1a584/1e13d285-4726-818d-babc-c3f56cc1a584/d0d3d285-4726-8318-8a20-836620a7c5e0" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-8011-8eb0-001d53735d21" url="https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584?d=d0d3d285472683188a20836620a7c5e0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T19:05:00.739Z">group本质不改变几何体，仅仅做标记，标记就是他的语义</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584","分类":"原理","名称":"Group","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
- group 多种框选方式
- group expression 预设表达式
- group delete 删除
- loop selection 选中一个prim/edge/point，shift+a+鼠标中键
- growth selection shift-g
- shrink selection shift-s

## Tips

- group本身是属性的一种，输入group1，属性名字就是group\_group1，还是在声明一个属性，只是这个属性的作用于打组
- group expression和group节点提供了预设

```c
@ptnum == 0 || @ptnum == @numpt-1;//线首尾端点打组，基于点序号
len(neighbours(0,@ptnum))<2;//线首尾端点打组，基于连接点的数量
```

<p />
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1e13d285-4726-818d-babc-c3f56cc1a584/1e13d285-4726-818d-babc-c3f56cc1a584/d0d3d285-4726-8318-8a20-836620a7c5e0" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40d3d285-4726-8011-8eb0-001d53735d21" url="https://app.notion.com/p/1e13d2854726818dbabcc3f56cc1a584?d=d0d3d285472683188a20836620a7c5e0&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-11-03T19:05:00.739Z" by-you="true">group本质不改变几何体，仅仅做标记，标记就是他的语义</comment>
</discussion>
</discussions>
