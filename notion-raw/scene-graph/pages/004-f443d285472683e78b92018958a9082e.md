<!-- notion-backup | exported 2026-12-22T21:50:01Z | id f443d285472683e78b92018958a9082e -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/f443d285472683e78b92018958a9082e as of 2026-11-28T20:37:05.033Z:
<page url="https://app.notion.com/p/f443d285472683e78b92018958a9082e">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/f443d285472683e78b92018958a9082e","名称":"Solaris 渲染设置：Render Settings、Render Geometry Settings 与 VEX","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<h3>
Render Settings 
</h3>

它创建或编辑 <code>/Render</code> 下的 <code>UsdRenderSettings</code> prim，描述一次渲染的配置，例如相机、分辨率、输出产品、渲染目的，以及 Karma 等渲染器的设置。Karma 的 <code>Default Geometry Settings</code> 是其中一个子类用途：为对象级几何属性提供默认值。它不等于“所有属性都只是全局几何参数”。[\[1\]](https://www.sidefx.com/docs/houdini/nodes/lop/rendersettings.html) [\[2\]](https://openusd.org/release/user_guides/schemas/usdRender/overview.html)

<h3>
Render Geometry Settings 
</h3>

它针对匹配的几何 prim 设置渲染器专属属性。Karma 的对象属性包括采样质量、几何细分、运动模糊，以及 diffuse/reflection/refraction 等 ray limit。它写的是目标 prim 上的对象级属性，不是另一个通用的 <code>UsdRenderSettings</code> schema prim。

<b>作用范围</b>：<code>Render Settings</code> 负责整次渲染的配置，也能为 Karma 的几何属性提供默认值；<code>Render Geometry Settings</code> 则把渲染器专属属性写到选中的几何 prim 上。两者有些属性家族相同，但一个是渲染级/默认值，一个是对象级/局部值。接着从 USD 中看这些值分别落在哪个 prim 上，最后用 LOP Attribute Wrangle 的 VEX 函数直接写一个局部属性。

### 同一类属性可以有全局默认和局部值

例如 Karma 的反射次数：Render Settings 中的 <code>Default Geometry Settings</code> 可以为对象设默认值；Render Geometry Settings 可以只给主角镜面物体设更高的局部 <code>Reflection Limit</code>，其他对象继续用默认值。通常对象上的本地值优先；Karma 的 <code>Override Geometry Settings</code> 可以对指定属性改成由全局值覆盖对象值。

<code>Reflection Limit</code> / <code>Refraction Limit</code> 控制 ray path 最多继续多少次反射/折射，不是材质表面反射率或粗糙度。要让表面更像镜子，应调整材质；要让镜面间的多次反射继续传播，才考虑提高 limit。

运动模糊也有不同作用范围：相机快门和全局开关影响整次渲染；几何对象的 transform/deformation/velocity blur 设置控制特定对象如何参与模糊。景深主要由相机参数控制，Render Settings 也可全局关闭景深。

### 从 USD schema prim 看数据落点

```txt
/Render/MainSettings         UsdRenderSettings prim
  ├─ 渲染相机、分辨率、产品等
  └─ Karma 几何属性默认值

/World/Hero                  UsdGeomXform 或 UsdGeomMesh prim
  └─ primvars:karma:object:reflectlimit  （对象级局部值）
```

<code>UsdRenderSettings</code> 是 OpenUSD 渲染配置 schema；Karma 的对象属性是渲染器专属约定，Karma 将几何渲染属性作为 primvars 使用。Primvar 可以放在父级 Xform 上并由子级几何继承；如果只想影响一个 Mesh，就把值写在那个 Mesh prim 上。

### 用 LOP Attribute Wrangle 写一个局部值

在 Attribute Wrangle LOP 的 <code>Primitives</code> 中指定目标 prim，例如 <code>/World/Hero/mesh</code>，VEX 可以直接写：

```c
usd_setprimvar(0, @primpath, "karma:object:reflectlimit", 4.0);
usd_setprimvar(0, @primpath, "karma:object:refractlimit", 6.0);
```

<code>@primpath</code> 是当前被处理的 USD prim 路径；<code>0</code> 表示当前 stage。传给 <code>usd_setprimvar()</code> 的名称不带 <code>primvars:</code> 前缀，USD 中最终对应 <code>primvars:karma:object:...</code>。

<h3>
补充：ROP USD Render 
</h3>

USD Render ROP 不是另一种设置节点：它读取 LOP Stage、写出 USD，并启动 <code>husk</code> 等渲染进程。本质上在对接USD的Hydra接口
</content>
</page>
