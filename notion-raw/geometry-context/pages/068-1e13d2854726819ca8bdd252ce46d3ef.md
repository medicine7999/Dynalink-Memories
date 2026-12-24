<!-- notion-backup | exported 2026-12-23T06:41:42Z | id 1e13d2854726819ca8bdd252ce46d3ef -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e13d2854726819ca8bdd252ce46d3ef as of 2026-02-05T13:05:05.006Z:
<page url="https://app.notion.com/p/1e13d2854726819ca8bdd252ce46d3ef">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e13d2854726819ca8bdd252ce46d3ef","分类":"原理","名称":"PolyFrame","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### PolyFrame 节点与 intrinsic <code>closed</code> 标记

<ul>
<li>
polyframe 不访问 point 层级 ，只按 primitive → vertex 层级遍历来计算 Tangent、Normal
</li>
<li>
首尾 vertex的关联方式 取决于 primintrinsic <code>"closed"</code> 
</li>
<li>
<code>closed = 1</code> polygon，<code>closed = 0</code>  polyline
</li>
</ul>

```c
setprimintrinsic(0, "closed", @primnum, 1);
```

## PolyFrame 计算流程

```c
foreach (primitive P)
{
    int Nv   = primvertexcount(0, P);
    int loop = primintrinsic(0, "closed", P);   // 0 or 1

    for (int i = 0; i < Nv; i++)
    {
        int v_prev = (!loop && i == 0   ) ? i       : (i-1+Nv) % Nv;
        int v_next = (!loop && i == Nv-1) ? i       : (i+1)    % Nv;

        vector T = normalize(@P[v_next] - @P[v_prev]); // 切线
        vector N = build_normal(T, {0,1,0});          // Gram–Schmidt 等

        setvertexattrib(0, "tangent", P, i, T, "set");
        setvertexattrib(0, "normal",  P, i, N, "set");
    }
}
```
</content>
</page>
