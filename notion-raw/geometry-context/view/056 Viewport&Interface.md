<!-- notion-backup | exported 2026-12-23T06:38:31Z | id 1fd3d285472680938d8bf53d409f289a -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1fd3d285472680938d8bf53d409f289a as of 2026-10-23T09:31:33.301Z:
<page url="https://app.notion.com/p/1fd3d285472680938d8bf53d409f289a">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1fd3d285472680938d8bf53d409f289a","分类":"原理","名称":"<b>Viewport&Interface</b>","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
## Vulkan <b>Viewport</b>

<image source="../assets/1fd3d285472680938d8bf53d409f289a/v2-1027298cf12d9fcf8f521e829da16430_720w.webp" />

1. z值即深度值（shadow map），z-fighting是两个mesh在一个像素点上深度值接近导致闪烁的错误
2. 物体被裁切，调整clip裁切距离（精度）
3. uvw-3d纹理坐标系，显示体积纹理

## <b>Interface</b>

详细见parameter edit界面

1. 隐藏ui ctrl-alt-s
2. 节点连线的曲直线切换 shift-s
3. 自动连线 tap-shift-enter
4. 按住 S 点击参数面板上的参数，跳转到内部封装节点（定位 HDA/封装节点里真正干活的那个节点）

## <b>Expression(Hscript)</b>

- abs(), sin(), cos(), sqrt(), fit(), lerp()
- centroid()（几何体质心）、bbox()（包围盒信息）
- bezier()、key()
- ch()
- noise()、rand()

## <b>bgeo</b>

.bgeo是Houdini的运行时格式，用于缓存，快捷键alt shift m打开cache manager管理缓存
</content>
</page>
