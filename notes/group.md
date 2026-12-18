# 组就是属性

group 本身是属性的一种：打一个组，其实还是在声明一个属性，只是这个属性的作用是打组，每个元素存 0 或 1，表示在不在组里。所以组能用 VEX 读写、能用表达式生成，和别的属性没有本质区别。

输入 group1，在 VEX 里就用 @group_group1 读写它（原文写作"属性名字就是 group_group1"，更准确地说组名仍是 group1，group_ 是 VEX 访问组时加的前缀），在 Wrangle 里写 @group_group1 = 1 就把当前元素加进组。

Group 节点提供多种框选方式，Group Expression 和 Group 节点都带了预设表达式，Group Delete 用来删组。视口里的选择快捷键：loop selection 是选中一个 prim/edge/point 后 shift+a+鼠标中键；growth selection 是 shift+g；shrink selection 是 shift+s。

两种给线的首尾端点打组的写法：

```c
@ptnum == 0 || @ptnum == @numpt-1;   // 线首尾端点打组，基于点序号
len(neighbours(0, @ptnum)) < 2;      // 线首尾端点打组，基于连接点的数量
```

第一种靠点序号，只对单条线成立，几何里有多条线时中间那些线的端点就漏了。第二种靠连接关系，端点只有一个邻居，多条线也都对，孤立点（邻居数 0）也会被选进来；邻居怎么查见 [mesh 的半边与邻接](mesh-halfedge.md)。

> 原笔记：Group
