# USD 相机与 Lens Model
<!-- refs: 2 -->

一个渲染用的相机分两层：标准相机参数（OpenUSD 的 UsdGeomCamera schema，所有渲染器都读）和可选的镜头层（Karma 专属，换渲染器会被忽略）。焦距、光圈、对焦、快门这些基础永远来自第一层；第二层只是在它之上改写"相机光线怎么生成"。

```txt
/cam_main                      UsdGeomCamera prim
  ├─ focalLength / horizontalAperture / focusDistance / fStop / shutter …   ← 标准参数（所有渲染器）
  └─ karma:camera:use_lensshader                                               ← Karma 可选镜头层
       ├─ karma:camera:material:binding   → ① 镜头材质（Lens Material）
       └─ karma:camera:lensshadervop      → ② CVEX 镜头着色器（如 Karma Physical Lens）
```

## 一、概念：相机是"生成主光线的规则"

渲染器从每个像素发出一条主光线（camera ray）。标准参数描述的是一个薄透镜（thin lens）：传感器 + 一枚理想透镜 + 光圈 + 快门。它决定视角（焦距 ÷ 传感器）、景深（光圈 + 对焦距离）、运动模糊（快门）。

镜头着色器（lens shader）和材质着色器是两类东西：材质着色器回答"光线打到表面后怎么反射 / 折射"；镜头着色器回答更前面一步——每条主光线从哪里出发、朝哪个方向、带多少权重（tint）、落在快门的哪个时刻、裁剪范围多少。所以它能做薄透镜做不到的：光圈叶片形状（多边形 bokeh）、畸变、色差、暗角、移轴、卷帘快门。

## 二、标准相机参数（UsdGeomCamera）

| 属性 | 单位 | 作用 |
| --- | --- | --- |
| `projection` | token | `perspective` / `orthographic` |
| `focalLength` | 场景单位的 1/10 | 焦距。场景单位是米时，40mm 存成 `0.4` |
| `horizontalAperture` / `verticalAperture` | 场景单位的 1/10 | 传感器宽 / 高。全画幅 36mm 存成 `0.36` |
| `horizontalApertureOffset` / `verticalApertureOffset` | 场景单位的 1/10 | 镜头平移（shift） |
| `focusDistance` | 场景单位 | 对焦距离 |
| `fStop` | 无 | 光圈数；`0` = 不做景深 |
| `clippingRange` | 场景单位 | 近 / 远裁剪 |
| `shutter:open` / `shutter:close` | 帧（相对当前帧） | 快门时间窗口，控制运动模糊 |
| `exposure` 一组（exposure / iso / time / fStop） | — | 相机曝光；Camera LOP 里 Exposure Time 是"传感器曝光的秒数" |

注意 focalLength 和 aperture 的单位是"场景单位的十分之一"：Houdini 用米做单位时，obj 相机的 Focal Length 40（mm）导进 USD 后读出来是 0.4。只要焦距和传感器用同一单位，比值不变，视角就对。

快门窗口控制的运动模糊和对象自己的 transform / deformation / velocity blur 设置是两层，后者写在几何 prim 上，见 [渲染设置](render-settings.md) 的运动模糊一节。

## 三、计算

视角只取决于焦距和传感器的比值：

```txt
FOV_h = 2·arctan( aperture_h / (2·f) )
FOV_v = 2·arctan( tan(FOV_h / 2) · res_y / res_x )
```

例：36mm 传感器配 40mm → 水平约 48.5°；配 35mm → 约 54.4°，横向多装进约 14%。16:9 下 40mm 的竖向半视角约 14.2°（原文写作约 14.1°，按上面的公式重算 arctan(0.45 × 9/16) ≈ 14.2°，这里改正）。

景深按薄透镜算：入瞳直径 D = f / N。对焦在 s_f 时，距离 s 处一点在传感器上的弥散圆直径

```txt
c = D · |s − s_f| / s · f / (s_f − f)
```

N（fStop）越小、f 越长、对焦越近，背景越虚。

## 四、可选镜头层（Karma）

打开 karma:camera:use_lensshader 后，Karma 不再按 USD 的 projection 生成主光线，改用下面两种之一。

① 镜头材质（Lens Material）。属性是 karma:camera:material:binding，指向一个镜头着色器材质（Camera LOP 参数旁的按钮可以直接建一个）。USD 把它当成普通的材质绑定处理，所以视口里关掉材质显示，镜头材质也会跟着失效。Karma 相机文档说 Karma Lens Material 具有与 Physical Lens VOP 相同的功能并有改进，镜头材质更高效、可动画化，VOP 则仍保留用于向后兼容（文档转述，待查）。

② CVEX 镜头着色器（Lens Shader VOP）。属性 karma:camera:lensshadervop 指向一个镜头着色器 VOP，最常用的是自带的 Karma Physical Lens（`kma_physicallens`）。USD 目前没法把镜头着色器直接交给渲染器，所以 Houdini 把它编码成一串字符串写进 karma:camera:lensshader（文档标为内部使用）：`opdef:/Vop/kma_physicallens?VflCode bokeh_shape "poly" numsides 5 …`，引用的是外部 HDA 里的 VEX 代码加参数值。自己写的镜头着色器也要做成 HDA 并勾 Save cached code。

镜头着色器的输入：像素坐标 ix / iy、focal、focus、fstop、aperture、orthowidth、viewport 等相机参数；输出：光线起点、方向、tint、快门时刻、裁剪范围。

SideFX 文档给的 VOP 挂法是四步：在 Solaris（例如 /stage）中创建或选择要渲染的相机；在相机旁创建 Material Network，在其中创建 Karma Physical Lens 节点并设置镜头效果；回到相机的 Karma 选项卡，启用 Use lens shader，在 Lens shader VOP 中指定该节点；从 Karma 视角检查渲染结果。这条路在 headless 下要注意字符串生成，见第五节。

Karma Physical Lens 能做：bokeh 形状（圆 / 多边形 / 贴图）+ 多边形边数、旋转 + 各向异性；畸变（多种投影方式，无畸变、二次 / 三次曲率 curvature 或曲率贴图）和色差；Tint、Tint 贴图、Exposure、Intensity 和暗角；移轴（Tilt X/Y 倾斜焦平面，Shift X/Y 移动镜头）；卷帘快门（time offset / time scale，滚动快门方向、渐变 / 贴图控制和自定义快门曲线）。Lens Model 笔记从文档补了三条这里原来没写的：可以启用 OpenCV 相机内参畸变参数，径向 k1–k6 和切向 p1、p2；焦点映射，用贴图逐像素控制 F-stop 和焦点距离，并通过 near / far 范围映射贴图值；Time Scale 是影响时间随机采样范围和模糊程度的控制量，不要把它直接等同于相机的 shutter:open / shutter:close。

CPU 和 XPU 的差别：Houdini 22 的 Karma 相机指南说 Karma CPU 支持更多种类的镜头着色器，也支持自定义镜头着色器；Karma XPU 目前不支持自定义镜头着色器。这条限制针对的是"自定义"的镜头着色器，不是预制的 Physical Lens：下面第五节的实测里，Physical Lens 在 XPU 下可以渲，只要字符串写全。

## 五、实现与踩坑（bullet time 项目实测，Houdini 22 / Karma XPU）

这些踩坑来自化学仪器子弹时间（bullet time）工程。

Camera LOP 的编辑模式会写默认值：用 Camera LOP 编辑 /cam_main 只想挂镜头，即使把所有 control 设成不改，它仍写入了自己的默认焦距 50mm、fStop 0、对焦 5m，覆盖了从 obj 导入的相机。改用 LOP Attribute Wrangle 只写镜头两个属性。（v017 起不再编辑导入的相机，直接用 Camera LOP 创建模式新建相机，见下条。）

karma:camera:lensshader 字符串由界面回调生成：只对 Attribute Wrangle 的挂法成立——无界面的 hython（headless）里用 Wrangle 写 lensshadervop，不会自动生成 karma:camera:lensshader，要自己拼。用 Camera LOP（创建模式）就不用拼：打开 Use Lens Shader，Lens Shader VOP 填镜头节点路径，隐藏的 lensshader 参数是 shaderString() 表达式，headless 下也会生成完整字符串（含三条 ramp）。镜头 VOP 可以放在 Material Library 里（会多出一个同名材质 prim，不影响渲染）。bullet time v017 起用这种做法，渲染结果和 Wrangle 版一致。

字符串必须写全：只写 bokeh / 畸变 / 色差 / 暗角几项，漏掉三条 ramp（`aramp_*`、`toffset_ramp_*`、`shutter_curve_*`）时，Karma XPU 直接崩溃（exit 139）。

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

项目里的取值（参考 lighting.hip）：五边形光圈、旋转 77.8°、二次畸变 curvature -0.01、色差 0.01、暗角 1、lens exposure 0.803。桶形畸变会让画面轻微放大，想要和无镜头时同样的取景就把 curvature 归零。

## 六、和旧 Lens Model 笔记的关系

旧的 Lens Model 笔记里写的 `karma:physical:*` 属性和 `camera:lens = "karma:physical"`，在 Houdini 22 自带的全部帮助文档里都搜不到；实际在 stage 上看到、并且能渲染的是本页第二、四节的属性。Lens Model 后来已按文档删掉了那张属性表，它从文档补充的几条已经并进第四节，所以那一页不再需要单独看。

相机是 UsdGeomCamera 这个 schema 的一个 prim，和 /Render 下的 UsdRenderSettings 是同一种"往 Stage 上写 prim 和属性"的描述，见 [OpenUSD 场景图：数据层、合成运算、语义层](usd-compose.md)。

> 原笔记：USD 相机（USD Camera）、Lens Model
