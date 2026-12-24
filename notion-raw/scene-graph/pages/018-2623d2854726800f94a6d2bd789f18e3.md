<!-- notion-backup | exported 2026-12-23T01:35:43Z | id 2623d2854726800f94a6d2bd789f18e3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2623d2854726800f94a6d2bd789f18e3 as of 2026-11-26T16:37:58.810Z:
<page url="https://app.notion.com/p/2623d2854726800f94a6d2bd789f18e3">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/2623d2854726800f94a6d2bd789f18e3","名称":"render geometry setting","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## <b>RenderSettings </b>

- <b>影响对象</b>：<b>所有 Geometry</b>默认都会按照这里的设置去渲染
- <b>典型用途</b>：
  - 给全场统一开/关运动模糊
  - 统一体积步长、Volume Filter、采样质量

## <b>RenderGeometrySettings</b>

- <b>作用范围</b>：<b>匹配到的某个集合（Collection）或 prim 路径</b>
- <b>典型用途</b>：
  - 主角角色用更高采样，背景角色低采样
  - 只对流体体积调低步长
  - 某个物体关闭运动模糊

渲染时先找<b>有没有匹配的 RenderGeometrySettings</b> 有的话用它，如果没有匹配 <b>回退到 RenderSettings </b>

<p />
</content>
</page>