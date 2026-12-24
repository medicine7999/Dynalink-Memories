<!-- notion-backup | exported 2026-12-22T22:01:30Z | id 2553d28547268069bd63e09e44e536da -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/2553d28547268069bd63e09e44e536da as of 2026-01-16T04:02:08.736Z:
<page url="https://app.notion.com/p/2553d28547268069bd63e09e44e536da" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/21e3d285-4726-809b-9740-007a2ac87d54">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/2553d28547268069bd63e09e44e536da","分类":"原理","名称":"Volume Fuction ","来源":"","状态":"Volume"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"21e3d285-4726-809b-9740-007a2ac87d54","name":"volume","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/7c03e04d-43a7-42ca-8c5e-7efc52fb6d5e/volume.svg"}}</iconMetadata>
<content>
```c
// 标量场采样，读取density、temperature、mask 等
float dens = volumesample(0, "density", @P);

// 向量场采样，速度场、力场、位移场等
vector vel = volumesamplev(0, "vel", @P);

// 为 SDF 场做采样，返回"外为正，内为负"的距离。碰撞检测
float dist = volumesampleSDF(0, @P);

// 梯度（法线）计算，取标量场的空间梯度向量
vector grad = volumegradient(0, "density", @P);

// {ix, iy, iz}坐标→体素索引
int idx[] = volumeindex(0, "density", @P); 

// 体素索引转世界坐标
vector pos = volumeindextopos(0, "density", set(ix,iy,iz));

// 世界坐标转体素索引
vector3 idx = volumepostoindex(0, "density", @P);

// {nx, ny, nz} 获取 XYZ 体素数量；常用来计算步长或遍历网格
int res[] = volumeres(0, "density");
```
</content>
</page>
