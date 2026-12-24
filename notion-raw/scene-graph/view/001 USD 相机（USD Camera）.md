<!-- notion-backup | exported 2026-12-22T21:47:48Z | id 4263d285472681f6bd24d71b0143b6cb -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4263d285472681f6bd24d71b0143b6cb as of 2026-11-28T14:07:31.234Z:
<page url="https://app.notion.com/p/4263d285472681f6bd24d71b0143b6cb">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"OpenUSD","date:日期:is_datetime":0,"url":"https://app.notion.com/p/4263d285472681f6bd24d71b0143b6cb","名称":"USD 相机（USD Camera）","网址":""}
</properties>
<iconMetadata>null</iconMetadata>
<content>
一个渲染用的相机分两层：<b>标准相机参数</b>（OpenUSD 的 <code>UsdGeomCamera</code> schema，所有渲染器都读）和<b>可选的镜头层</b>（Karma 专属，换渲染器会被忽略）。焦距、光圈、对焦、快门这些基础永远来自第一层；第二层只是在它之上改写“相机光线怎么生成”。

```txt
/cam_main                      UsdGeomCamera prim
  ├─ focalLength / horizontalAperture / focusDistance / fStop / shutter …   ← 标准参数（所有渲染器）
  └─ karma:camera:use_lensshader                                               ← Karma 可选镜头层
       ├─ karma:camera:material:binding   → ① 镜头材质（Lens Material）
       └─ karma:camera:lensshadervop      → ② CVEX 镜头着色器（如 Karma Physical Lens）
```

## 一、概念：相机是“生成主光线的规则”

渲染器从每个像素发出一条主光线（camera ray）。标准参数描述的是一个<b>薄透镜（thin lens）</b>：传感器 + 一枚理想透镜 + 光圈 + 快门。它决定视角（焦距 ÷ 传感器）、景深（光圈 + 对焦距离）、运动模糊（快门）。

镜头着色器（lens shader）和材质着色器是两类东西：材质着色器回答“光线打到表面后怎么反射 / 折射”；镜头着色器回答<b>更前面一步</b>——每条主光线从哪里出发、朝哪个方向、带多少权重（tint）、落在快门的哪个时刻、裁剪范围多少。所以它能做薄透镜做不到的：光圈叶片形状（多边形 bokeh）、畸变、色差、暗角、移轴、卷帘快门。

## 二、标准相机参数（UsdGeomCamera）

| 属性 | 单位 | 作用 |
| --- | --- | --- |
| <code>projection</code> | token | <code>perspective</code> / <code>orthographic</code> |
| <code>focalLength</code> | 场景单位的 1/10 | 焦距。场景单位是米时，40mm 存成 <code>0.4</code> |
| <code>horizontalAperture</code> / <code>verticalAperture</code> | 场景单位的 1/10 | 传感器宽 / 高。全画幅 36mm 存成 <code>0.36</code> |
| <code>horizontalApertureOffset</code> / <code>verticalApertureOffset</code> | 场景单位的 1/10 | 镜头平移（shift） |
| <code>focusDistance</code> | 场景单位 | 对焦距离 |
| <code>fStop</code> | 无 | 光圈数；<code>0</code> = 不做景深 |
| <code>clippingRange</code> | 场景单位 | 近 / 远裁剪 |
| <code>shutter:open</code> / <code>shutter:close</code> | 帧（相对当前帧） | 快门时间窗口，控制运动模糊 |
| <code>exposure</code> 一组（exposure / iso / time / fStop） | — | 相机曝光；Camera LOP 里 Exposure Time 是“传感器曝光的秒数” |

注意 <code>focalLength</code> 和 aperture 的单位是“场景单位的十分之一”：Houdini 用米做单位时，obj 相机的 Focal Length 40（mm）导进 USD 后读出来是 <code>0.4</code>。只要焦距和传感器用同一单位，比值不变，视角就对。

## 三、计算

<b>视角</b>（只取决于焦距和传感器的比值）：

$$
\text{FOV}_h = 2\arctan\frac{\text{aperture}_h}{2f}
$$

$$
\text{FOV}_v = 2\arctan\left(\tan\frac{\text{FOV}_h}{2}\cdot\frac{\text{res}_y}{\text{res}_x}\right)
$$

例：36mm 传感器配 40mm → 水平约 48.5°；配 35mm → 约 54.4°，横向多装进约 14%。16:9 下 40mm 的竖向半视角约 14.1°。

<b>景深</b>（薄透镜）：入瞳直径 $D = f/N$。对焦在 $s_f$ 时，距离 $s$ 处一点在传感器上的弥散圆直径

$$
c = D\cdot\frac{|s - s_f|}{s}\cdot\frac{f}{s_f - f}
$$

$N$（fStop）越小、$f$ 越长、对焦越近，背景越虚。

## 四、可选镜头层（Karma）

打开 <code>karma:camera:use_lensshader</code> 后，Karma 不再按 USD 的 projection 生成主光线，改用下面两种之一：

### ① 镜头材质（Lens Material）

- 属性：<code>karma:camera:material:binding</code>，指向一个镜头着色器材质（Camera LOP 参数旁的按钮可以直接建一个）。
- USD 把它当成普通的材质绑定处理，所以视口里关掉材质显示，镜头材质也会跟着失效。

### ② CVEX 镜头着色器（Lens Shader VOP）

- 属性：<code>karma:camera:lensshadervop</code> 指向一个镜头着色器 VOP，最常用的是自带的 <b>Karma Physical Lens</b>（<code>kma_physicallens</code>）。
- USD 目前没法把镜头着色器直接交给渲染器，所以 Houdini 把它编码成一串字符串写进 <code>karma:camera:lensshader</code>（文档标为内部使用）：<code>opdef:/Vop/kma_physicallens?VflCode bokeh_shape "poly" numsides 5 …</code>，引用的是外部 HDA 里的 VEX 代码加参数值。自己写的镜头着色器也要做成 HDA 并勾 Save cached code。
- 镜头着色器的输入：像素坐标 <code>ix</code> / <code>iy</code>、<code>focal</code>、<code>focus</code>、<code>fstop</code>、<code>aperture</code>、<code>orthowidth</code>、<code>viewport</code> 等相机参数；输出：光线起点、方向、tint、快门时刻、裁剪范围。
- Karma Physical Lens 能做：bokeh 形状（圆 / 多边形 / 贴图）+ 旋转 + 各向异性、色差、畸变（curvature）、暗角、镜头曝光、移轴（tilt / shift）、卷帘快门（time offset / time scale）。

## 五、实现与踩坑（bullet time 项目实测，Houdini 22 / Karma XPU）

- <b>Camera LOP 的编辑模式会写默认值</b>：用 Camera LOP 编辑 <code>/cam_main</code> 只想挂镜头，即使把所有 control 设成不改，它仍写入了自己的默认焦距 50mm、fStop 0、对焦 5m，覆盖了从 obj 导入的相机。改用 LOP Attribute Wrangle 只写镜头两个属性。（v017 起不再编辑导入的相机，直接用 Camera LOP 创建模式新建相机，见下条。）
- <b><code>karma:camera:lensshader</code></b><b> 字符串由界面回调生成</b>：只对 Attribute Wrangle 的挂法成立——无界面的 hython（headless）里用 Wrangle 写 <code>lensshadervop</code>，不会自动生成 <code>karma:camera:lensshader</code>，要自己拼。用 <b>Camera LOP（创建模式）</b>就不用拼：打开 Use Lens Shader，Lens Shader VOP 填镜头节点路径，隐藏的 lensshader 参数是 <code>shaderString()</code> 表达式，headless 下也会生成完整字符串（含三条 ramp）。镜头 VOP 可以放在 Material Library 里（会多出一个同名材质 prim，不影响渲染）。bullet time v017 起用这种做法，渲染结果和 Wrangle 版一致。
- <b>字符串必须写全</b>：只写 bokeh / 畸变 / 色差 / 暗角几项，漏掉三条 ramp（<code>aramp_*</code>、<code>toffset_ramp_*</code>、<code>shutter_curve_*</code>）时，Karma XPU 直接崩溃（exit 139）。

```c
// LOP Attribute Wrangle，Primitives = /cam_main
string L = "/stage/LENS/kma_physicallens1/";
string shader = sprintf("opdef:/Vop/kma_physicallens?VflCode bokeh_shape \"%s\" numsides %d bokeh_rot %g "
                        "curv_type \"%s\" curvature %g aberration %g lens_exposure %g vignetting %g "
                        "aramp_the_basis_strings ( \"linear\" \"linear\" ) aramp_the_key_positions ( 0 1 ) aramp_the_key_values ( 1 0 ) "
                        "toffset_ramp_the_basis_strings ( \"linear\" \"linear\" ) toffset_ramp_the_key_positions ( 0 1 ) toffset_ramp_the_key_values ( 0 1 ) "
                        "shutter_curve_the_basis_strings ( \"linear\" ) shutter_curve_the_key_positions ( 1 ) shutter_curve_the_key_values ( 1 )",
                        chs(L + "bokeh_shape"), chi(L + "numsides"), chf(L + "bokeh_rot"),
                        chs(L + "curv_type"), chf(L + "curvature"), chf(L + "aberration"),
                        chf(L + "lens_exposure"), chf(L + "vignetting"));
usd_addattrib(0, @primpath, "karma:camera:use_lensshader", "bool");
usd_setattrib(0, @primpath, "karma:camera:use_lensshader", 1);
usd_setattrib(0, @primpath, "karma:camera:lensshader", shader);
```

- 项目里的取值（参考 lighting.hip）：五边形光圈、旋转 77.8°、二次畸变 curvature -0.01、色差 0.01、暗角 1、lens exposure 0.803。桶形畸变会让画面轻微放大，想要和无镜头时同样的取景就把 curvature 归零。

## 六、和已有笔记的关系

<mention url="https://app.notion.com/p/22f3d285472680b4992ae8f37ebd7cb7">Lens Model</mention> 里写的 <code>karma:physical:*</code> 属性和 <code>camera:lens = "karma:physical"</code>，在 Houdini 22 自带的全部帮助文档里都搜不到；实际在 stage 上看到、并且能渲染的是本页第二、四节的属性。那一页可能需要对照本页更正。
</content>
</page>
