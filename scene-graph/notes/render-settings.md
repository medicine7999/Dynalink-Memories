# 渲染设置：Render Settings、Render Geometry Settings 与 VEX
<!-- refs: 3 -->

渲染设置这一层归根到底还是在描述场景，不做计算：Render Settings 在 /Render 下写一个 UsdRenderSettings prim，描述整次渲染的配置，也给 Karma 的几何属性提供默认值；Render Geometry Settings 把渲染器专属属性作为 primvar 写到选中的几何 prim 上，是对象级的局部值。真正的计算从 ROP USD Render 把 Stage 交给 Hydra 那一下才开始。

你在旧的 Render Settings 页上留了三条评论，这一页就按它们当主线：

> 归根到底还是在做场景的描述，不涉及到计算
>
> 从schema prim角度去理解，参考AI对话，我觉得会非常简单
>
> USD Stage 构建完成 → ROP USD Render 调用 Hydra API → Hydra Delegate 调用对应渲染器的 C++ 实现（动态库）去执行渲染计算。

> 【按建议先定】Gas Dynamics 的"速度场缩放后如何匹配运动模糊"是否搬来、放在哪；这里先按建议并进本页的运动模糊一节，你要改就说。

## 从 Stage 到渲染器

整条后端调用写成流水线就是：

```txt
Render Settings LOP  →  在 Stage 中写入 UsdRenderSettings Prim
             ↓
ROP USD Render   →  指定要用哪个 UsdRenderSettings
             ↓
Hydra Render Delegate (Karma XPU/CPU)
             ↓
调用 C++ 渲染核心 → CPU 线程池 / GPU Kernels
```

Render Settings LOP 只是在 USD 里定义一堆变量；ROP USD Render 触发 Hydra 渲染管线，把 USD 的设置传给对应的渲染器，调用后端；Hydra Delegate 才是真正调用光线追踪、采样、降噪的底层实现。所以 Render Settings 是一个 USD Stage 的配置节点，它不直接执行计算，只往当前 LOP Stage 添加或修改参数数据，形成一个带渲染设置的 USD 文件或 Stage，这些设置符合 USD 的 UsdRender schema。写进去的属性大致三类：渲染参数（光线反射 / 折射次数、采样率、噪声阈值等），特性开关（运动模糊、景深、Caustics 等），渲染器特定参数（Karma、Hydra、RenderMan、Arnold 等各自的扩展属性）。

## Render Settings 与 Render Geometry Settings

Render Settings 创建或编辑 /Render 下的 UsdRenderSettings prim，描述一次渲染的配置，例如相机、分辨率、输出产品、渲染目的，以及 Karma 等渲染器的设置。Karma 的 Default Geometry Settings 是其中一个子类用途：为对象级几何属性提供默认值。它不等于"所有属性都只是全局几何参数"。（旧页写作"影响对象：所有 Geometry 默认都会按照这里的设置去渲染"，这里按新页改正：Default Geometry Settings 只是 Render Settings 的一个子用途，给出的是可以被对象局部值盖掉的默认值。）

Render Geometry Settings 针对匹配的几何 prim（某个集合 Collection 或 prim 路径）设置渲染器专属属性。Karma 的对象属性包括采样质量、几何细分、运动模糊，以及 diffuse / reflection / refraction 等 ray limit。它写的是目标 prim 上的对象级属性，不是另一个通用的 UsdRenderSettings schema prim。典型用途：主角角色用更高采样、背景角色低采样；只对流体体积调低步长；某个物体关闭运动模糊。对应地，Render Settings 那边的典型用途是给全场统一开 / 关运动模糊，统一体积步长、Volume Filter、采样质量。

两者有些属性家族相同，但一个是渲染级 / 默认值，一个是对象级 / 局部值。渲染时先看对象上有没有 Render Geometry Settings 写下的局部值，有就用它，没有就回退到 Render Settings 的默认值。

## 同一类属性可以有全局默认和局部值

例如 Karma 的反射次数：Render Settings 中的 Default Geometry Settings 可以为对象设默认值；Render Geometry Settings 可以只给主角镜面物体设更高的局部 Reflection Limit，其他对象继续用默认值。通常对象上的本地值优先；Karma 的 Override Geometry Settings 可以对指定属性改成由全局值覆盖对象值。

Reflection Limit / Refraction Limit 控制 ray path 最多继续多少次反射 / 折射，不是材质表面反射率或粗糙度。要让表面更像镜子，应调整材质；要让镜面间的多次反射继续传播，才考虑提高 limit。

## 从 USD schema prim 看数据落点

```txt
/Render/MainSettings         UsdRenderSettings prim
  ├─ 渲染相机、分辨率、产品等
  └─ Karma 几何属性默认值

/World/Hero                  UsdGeomXform 或 UsdGeomMesh prim
  └─ primvars:karma:object:reflectlimit  （对象级局部值）
```

UsdRenderSettings 是 OpenUSD 渲染配置 schema；Karma 的对象属性是渲染器专属约定，Karma 将几何渲染属性作为 primvars 使用。Primvar 可以放在父级 Xform 上并由子级几何继承；如果只想影响一个 Mesh，就把值写在那个 Mesh prim 上。这就是"从 schema prim 角度去理解"落到实处的样子：设置不是飘在节点里的参数，而是 Stage 上某个 prim 的某个属性，看一眼 Scene Graph Tree 就知道它写在哪、谁会继承它（补写）。schema 本身是什么，见 [OpenUSD 场景图：数据层、合成运算、语义层](usd-compose.md)。

## 用 LOP Attribute Wrangle 写一个局部值

在 Attribute Wrangle LOP 的 Primitives 中指定目标 prim，例如 /World/Hero/mesh，VEX 可以直接写：

```c
usd_setprimvar(0, @primpath, "karma:object:reflectlimit", 4.0);
usd_setprimvar(0, @primpath, "karma:object:refractlimit", 6.0);
```

@primpath 是当前被处理的 USD prim 路径；0 表示当前 stage。传给 usd_setprimvar() 的名称不带 primvars: 前缀，USD 中最终对应 primvars:karma:object:...。Render Geometry Settings 节点做的也就是这件事，只是多了界面和匹配规则（补写）。

## 运动模糊

运动模糊也有不同作用范围：相机快门和全局开关影响整次渲染；几何对象的 transform / deformation / velocity blur 设置控制特定对象如何参与模糊。景深主要由相机参数控制，Render Settings 也可全局关闭景深。快门窗口 shutter:open / shutter:close 写在相机 prim 上，见 [USD 相机与 Lens Model](camera.md)。

体积做速度模糊时有一个容易踩的坑，是你看篝火教程时问的：

> 教程作者他把它放大到了一米就是一个篝火的发射源他放大了一米左右。很多作者都是固定一米左右来模拟，这样参数确实很省心。但想知道它后面渲染的时候怎么运动模糊重新缩放回来而保持能匹配上原来运动因为这个运动模糊，用到这个速度曲线好像是比例变量的

答案：把体积缩小后，速度场 vel 里的数值不会自动跟着缩小。运动模糊直接读 vel 的数值，所以几何缩小了 10 倍、速度却还是原来的大小，拖尾就会长 10 倍，对不上原来的运动。Karma 做速度模糊时，每个体素的位移大约是

```txt
位移 ≈ vel × 快门时长（帧） / fps
```

只要 vel 和几何按同一个比例缩放，模糊就和原来的运动匹配。比如按 1 米模拟、渲染时整体缩小到 0.1，就在缩放几何的同时把 vel 也乘 0.1（例如在 Volume Wrangle 里写 `v@vel *= 0.1;`）（补写）。体积怎么被渲染器采样、velocity blur 在体积上怎么用，见 [Volume 着色](volume-shading.md)。

## ROP USD Render 做了什么

USD Render ROP 不是另一种设置节点：它读取 LOP Stage、写出 USD，并启动 husk 等渲染进程。本质上在对接 USD 的 Hydra 接口。它负责：

1. 从指定的 LOP 网络输出（Stage）获取 USD 数据
2. 确认渲染设置（Render Settings Prim Path）
3. 调用对应的 Hydra Delegate / 渲染器后端（如 Karma CPU/XPU、HdStorm、Arnold Hydra、RenderMan Hydra 等）
4. 控制帧范围、输出文件路径、渲染模式（交互 / 离线批量）

执行时，它解析 Render Settings 里的参数，通过 USD / Hydra API 把这些参数交给渲染器，渲染器再调用自己的 C++ / GPU / CPU 代码去做光线追踪、采样、降噪等实际计算。到这里才离开"描述"进入"计算"。

> 原笔记：Solaris 渲染设置：Render Settings、Render Geometry Settings 与 VEX、Render Settings 和 ROP USD Rendering、速度场缩放后如何匹配运动模糊
