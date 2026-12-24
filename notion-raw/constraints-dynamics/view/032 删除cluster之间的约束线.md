<!-- notion-backup | exported 2026-12-22T22:02:00Z | id 2d73d285472680d08f0cd1d2215cb0eb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb as of 2026-11-10T04:21:24.233Z:
<page url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb">
<page-discussions discussion-count="2" url="pageDiscussions://2d73d285-4726-80d0-8f0c-d1d2215cb0eb">
<example-discussions>
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/2d73d285-4726-80d0-8f0c-d1d2215cb0eb/40a3d285-4726-80e2-b822-001c90de08b8" comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-807c-89dd-001df89585c9" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=40a3d285472680e2b822001c90de08b8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T19:20:54.376Z">和voronoifracture又有什么关系呢</comment>
</discussion>
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/1e43d285-4726-80d0-a5ff-fdf392955088/1fe3d285-4726-80a5-a377-001c3e5bbb83" comment-count="1" resolved="false" type="comment" context="inline" text-context="primpoint">
<comment id="1fe3d285-4726-80ae-b08c-001d8e00f88f" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=1fe3d285472680a5a377001c3e5bbb83&amp;pvs=42#1e43d285472680d0a5fffdf392955088" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-05-25T15:11:02.813Z">vertex？？</comment>
</discussion>
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/2d73d285-4726-80d0-8f0c-d1d2215cb0eb/9213d285-4726-836b-b1f5-03c4bfe72386" comment-count="1" resolved="true" type="comment" context="page">
<comment id="40a3d285-4726-8091-b6ca-001da1ac555a" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=9213d2854726836bb1f503c4bfe72386&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T19:15:00.278Z">似乎已经被新cluster节点取代了</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb","主题分组":"约束生成与编辑","分类":"技巧","名称":"<b>删除cluster之间的约束线</b>","求解器":"Bullet"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
在现在的版本里，这两种手动操作都已经被新版节点取代了，不再需要自己写 VEX 或者去打开节点修改。

其实在新节点并没有发明什么新东西，它只是把老的功能在新节点里面去整合了。 思路依然是那个思路，就是进行的 operation 是一模一样的，它删除、选中这个操作是一样的。

无论是过去手动写 VEX、修改节点，还是现在的新节点都是基于点上的分类属性去对约束线进行判断、打组或删除。

新节点的主要作用是将这些原本需要分散处理的手动步骤进行了标准化封装，减少了重复编写代码和拆解资产的繁琐流程。

1 glue cluster节点的cluster and cluster strength设定一个固定值，再根据此固定值删除约束，实际上是对<span discussion-urls="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/1e43d285-4726-80d0-a5ff-fdf392955088/1fe3d285-4726-80a5-a377-001c3e5bbb83">primpoint</span>做判断,与下文相同

```c++
int pt0 = primpoint(0,@primnum,0);
int pt1 = primpoint(0,@primnum,1);

int class0 = point(0,"class",pt0);
int class1 = point(0,"class",pt1);

if(class0!=class1) removeprim(0,@primnum,0);
```

2 my\_name != other\_name 将connectadjustpiece中的== 修改为！=即可删除相邻的约束，这也是很多工程把这个节点打开的原因
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="3" shown-count="3">
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/2d73d285-4726-80d0-8f0c-d1d2215cb0eb/40a3d285-4726-80e2-b822-001c90de08b8" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="40a3d285-4726-807c-89dd-001df89585c9" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=40a3d285472680e2b822001c90de08b8&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T19:20:54.376Z" by-you="true">和voronoifracture又有什么关系呢</comment>
</discussion>
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/1e43d285-4726-80d0-a5ff-fdf392955088/1fe3d285-4726-80a5-a377-001c3e5bbb83" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="inline" text-context="primpoint">
<comment id="1fe3d285-4726-80ae-b08c-001d8e00f88f" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=1fe3d285472680a5a377001c3e5bbb83&amp;pvs=42#1e43d285472680d0a5fffdf392955088" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-05-25T15:11:02.813Z" by-you="true">vertex？？</comment>
</discussion>
<discussion id="discussion://2d73d285-4726-80d0-8f0c-d1d2215cb0eb/2d73d285-4726-80d0-8f0c-d1d2215cb0eb/9213d285-4726-836b-b1f5-03c4bfe72386" comment-count="1" total-comment-count="1" resolved="true" type="comment" context="page">
<comment id="40a3d285-4726-8091-b6ca-001da1ac555a" url="https://app.notion.com/p/2d73d285472680d08f0cd1d2215cb0eb?d=9213d2854726836bb1f503c4bfe72386&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2026-10-31T19:15:00.278Z" by-you="true">似乎已经被新cluster节点取代了</comment>
</discussion>
</discussions>
