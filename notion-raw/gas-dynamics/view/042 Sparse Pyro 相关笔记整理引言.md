<!-- notion-backup | exported 2026-12-23T11:36:49Z | id f333d285472683bab7fb01fbf169d1f6 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/f333d285472683bab7fb01fbf169d1f6 as of 2026-11-17T10:34:56.443Z:
<page url="https://app.notion.com/p/f333d285472683bab7fb01fbf169d1f6">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/f333d285472683bab7fb01fbf169d1f6","分类":"稀疏·GPU·性能","名称":"Sparse Pyro 相关笔记整理引言","状态":"文章"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
有，按相似度从高到低，最值得一起看的有：

1. <b>最接近：</b><mention url="https://app.notion.com/p/2953d285472680c0ababdf9c118739cb">从sparse pyro看数值工具的进化</mention>——讲 Sparse Pyro 的分层体素结构、活跃区域，以及它相对 Dense 的变化；和「nanovdb和cop pyro」有明显主题交集。
2. <b>求解器方向：</b><mention url="https://app.notion.com/p/1e53d2854726800fa120c0afd7afc66a">Gas Project Non Divergent Multigrid</mention>——深入讲压力投影、多重网格和 GPU/OpenCL 求解，和「GPU求解nanovdb」里的压力求解、并行限制相关。
3. <b>数据结构对比：</b><mention url="https://app.notion.com/p/4013d2854726817c9860c7c74bb940d2">SPGrid与openVDB</mention>——比较稀疏网格结构及其性能取舍，也涉及 Houdini 中 OpenVDB / NanoVDB 的用途。
4. <b>基础概念：</b><mention url="https://app.notion.com/p/2553d2854726807d8ea7e90f50ca6577">VDB Data Structure（配图重写） </mention>——简要介绍 VDB 的分层树、leaf 块和稀疏存储，适合作为「nanovdb和cop pyro」的数据结构背景。

其中第 1 篇最像；第 2 篇是<b>求解方法上的关联</b>，第 3、4 篇偏<b>数据结构背景</b>。
</content>
</page>
