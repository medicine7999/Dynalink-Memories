# Scene Graph 分拣清单

2026-12-22 读完全部 26 篇（库里没有子页面），页面上的评论也读了：只有 Render Settings 和 ROP USD Rendering 一页有，3 条，都是你写的。这份清单只是建议，Notion 里一个字都没动。每篇只出现一次。合并时主页留下，其余页面的要点并进主页，"要保留"后面写的是并过去时不能丢的东西，多半是你自己的原话、直觉和实测设置。

总数：丢掉 1 篇；合并 7 组（7 篇主页吸收 12 篇）；单独做成 HTML 讲解页 1 篇（另有 5 组合并后也建议做成 HTML）；单独重写 0 篇；原样保留 2 篇；迁到库外 2 篇；待你拍板 1 篇，另加 4 个要你定的问题。

另外这个库还要接收别库迁来的 5 篇（不计入上面的数）：Gas Dynamics 的 4 篇渲染页（ocean材质编译、Karma Pyro Shader 的曲线映射、渲染器如何渲染烟雾体积、速度场缩放后如何匹配运动模糊）和 Computing Language 的"贴图绘制与后期合成"。各自落在哪一格见骨架表和"和已分拣三库重叠"。

## 这个库的骨架

一帧从场景描述走到最终图像，就是下面这串函数，每篇笔记落在其中一步。调度器不在这条链里面，它把整条链当成一个个任务去展开、排队和恢复。

```
stage    = compose(layers)                  # 场景描述：Layer 堆叠 + Prim 与 Layer 合成运算 = Scene Graph Tree
settings = render_settings(stage)           # 渲染设置：/Render 下的 UsdRenderSettings prim + 对象级 primvar
bsdf     = material(prim)                   # 材质：一个界面 + 一种内部介质，再按覆盖率混合
rays     = camera(stage); lights            # 相机与灯光：UsdGeomCamera + Karma 镜头层；布光
image    = hydra_render(stage, settings)    # 渲染器：ROP USD Render → Hydra Delegate → C++ 核心（真正的计算在这里）
out      = write(color_manage(composite(aovs)))   # 输出与合成：分层合成、ACES / OCIO、拍屏
# 调度：Task Graph 把上面整条展开成 work item，ready → schedule → cook，靠文件恢复
```

| 一步 | 本库页面 | 描述还是计算 | 从别库接收 |
| --- | --- | --- | --- |
| 场景描述 | Composition Arcs、Scene Graph Tree、Flatten、Schema；LOP 约束节点的实现 | 描述（LOP 约束内部有 VEX / CHOP 计算，但输出只是写回变换） | 无 |
| 渲染设置 | Solaris 渲染设置、Render Settings 和 ROP USD Rendering、render geometry setting | 描述，ROP 是交给 Hydra 的那一下 | Gas：速度场缩放后如何匹配运动模糊 |
| 材质 | OpenPBR、DFG 锚点、界面/介质/混合、标准曲面、法线分布函数、概率密度函数、Metallic-Roughness；Standard Volume、Whitewater Shader | 描述为主，程序化材质和镜头着色器带着代码 | Gas：ocean材质编译、Karma Pyro Shader 的曲线映射、渲染器如何渲染烟雾体积 |
| 相机与灯光 | USD 相机、Lens Model；人脸打光 | 标准参数是描述，镜头着色器是 CVEX 代码 | 无 |
| 渲染器 | CPU 渲染器为什么还活着（建议迁 Computing Language，这里留链接） | 计算 | Computing Language：异构运算一句"xpu 类渲染器就是异构运算但不是 UMA"留在那边，这里链接 |
| 输出与合成 | nuke的原子操作、ACES；拍屏流程 | 合成是像素计算，色彩管理是映射规则 | Computing Language：贴图绘制与后期合成 |
| 调度 | Task Graph 调度模型 | 计算的组织，不是计算本身 | Dynalink：节点图设计迁出，Task Graph 被 Dynalink 链接 |

三个判断，迁移时写在入口页：

1. 你在 Render Settings 页留的评论"归根到底还是在做场景的描述，不涉及到计算"，加上"从schema prim角度去理解"，可以当整个库的分界线。从 compose 到 camera，每一步都只是往 Stage 上写 prim 和属性：渲染设置是 UsdRenderSettings prim，Karma 几何属性是 primvar，相机是 UsdGeomCamera，材质是交给 Hydra 读的参数。真正的计算只在 hydra\_render 那一步（CPU 渲染器那篇讲的就是它）和调度。你在 OpenPBR 页自己留了限定："不能完全归为描述，因为 scatter、程序化材质等操作仍涉及计算"。这条线落到页面上就是：镜头着色器是写进字符串属性的 CVEX 代码，MaterialX 节点要编译，Gas 迁来的 ocean材质编译里你的评论"复杂材质的编译和计算还得靠 CPU"也是同一件事。所以我的看法是：描述里一旦夹带代码，那段代码归渲染器执行，本库只记"代码写在哪个属性、怎么生成"。
2. 材质这一格两条主线可以拼起来。"纯态负责物理正确，混合负责表示现实材料的不均匀"（界面/介质/混合页）管参数结构；"Roughness 是一个概率相关的参数"和"所有的渲染器优化……都是在寻找更好的概率密度函数"（OpenPBR 页）管一个纯态里算的是什么。Metallic-Roughness 页你那句总结正好是两者的桥："这个点反弹光线的能量有多大（Metalness/Specular），以及它反弹方向的集中概率有多高（Roughness）"，前者落在 F，后者落在 D。Standard Volume 是"没有介电界面的内部介质"，Whitewater 是它的一个用法。所以材质拆成两篇（积分与概率 / 参数结构）加一篇 Volume，不按 OpenPBR、Metallic-Roughness 这种来源名分。
3. 输出这一侧，你在 Nuke 页写的"大多数都是多个基础节点的变体或组合"和 Computing Language 那篇"相同像素代数，不同计算模型"是同一个思路，也和 Dynalink 的原子节点设计一致。拍屏流程是一份固定配方，Task Graph 是它背后的通用规则：singletask 就是"一个 work item 描述整段帧"，viz\_expand 就是 Work Item Expand，viz\_wait 就是按帧分区收拢。所以 Task Graph 讲解页里拿拍屏流程当实例链接过去，拍屏流程本身一个字不动。

## 先看这几条

1. 合并收益最大的是材质：7 篇 OpenPBR 相关页并成两篇互相链接的讲解页。"界面、内部介质与混合（草稿）"是最新也最成体系的一篇，当参数结构那篇的骨架；OpenPBR 页前半是你自己的话，当积分与概率那篇的主页。
2. OpenUSD 有三篇几乎空页（Scene Graph Tree、Flatten、Schema），但每一句都是你自己写的，并进 Composition Arcs 做一篇"合成与层"讲解页，三句原话逐字保留，LIVRPS 画成分层覆盖图。
3. 工作流程页的具体设置全部不动：拍屏流程原样保留；USD 相机的 VEX、三条 ramp 漏写导致 XPU 崩溃（exit 139）、Camera LOP 编辑模式写默认值这些踩坑全文保留；Task Graph 的 240 帧表、28920 帧实测、Resume 伪代码和 7 条使用原则全文保留；LOP 约束节点的 22.0.368 实测表、usd\_setprimvar 两行、Whitewater 的搭建要点都保留。
4. 有一处和规范矛盾要在合并时改：Metallic-Roughness 说"Metallic=1 时 Specular 怎么拉都没变化"，这是旧 Disney / UE 式说法，DFG 锚点页按 OpenPBR 写的是金属分支的 Specular Weight / Color 仍然控制边缘色调。
5. 迁出 2 篇（CPU 渲染器 → Computing Language，节点图设计 → Dynalink UI），迁入 5 篇。只丢 1 篇：render geometry setting，它和 Render Settings 页中间一段逐字重复，而且那句"RenderSettings 影响所有 Geometry"已经被 Solaris 渲染设置页更正。
6. 坏公式集中在 Standard Volume（行内公式里插了 `<br />`，单位被 $ 包进了中文括号），另外 Metallic-Roughness 的转义加粗坏了、标准曲面的 `<b>$D$</b>` 拆在标签里。还有 5 篇在用 LaTeX，迁移时统一改纯文本。

## 合并（7 组）

1. 材质的积分与概率。主页 [OpenPBR](https://app.notion.com/p/4013d28547268109ab50c5a7523ef522)，并入 [标准曲面材质合并openpbr](https://app.notion.com/p/4013d285472681bf98b2f88b50e4201f)、[概率密度函数](https://app.notion.com/p/4013d285472681469cc7e666c92ad604)、[法线分布函数](https://app.notion.com/p/4013d285472681279d02e8152dfa3ada)。建议标题"调材质就是在定义积分里的 fr：漏斗、法线分布与概率密度"。要保留：OpenPBR 页前半你的原话全部，尤其"所有的渲染器优化包括多重重要性采样 MIS、光子映射，实际上都是在数学层面上寻找更好的概率密度函数，试图用最少的采样数量，来降低这个数值积分的方差 Variance（在画面上表现为噪点）"，"我时常疑惑为什么 Base/Specular/Subsurface/Fuzz 都有一个 Roughness 的调节，实际上这是一个概率相关的参数，调节的是不同基础底层的微表面法线朝向的概率密度分布"，漏斗直觉（选定微表面 dA → 朝光源设计立体角漏斗 dωi → 算流入辐射通量 Li → 按 BRDF 扣除能量 → 剩下的沿指向相机的漏斗 dωo 发出，即 Lo），OpenPBR 和 OpenUSD 一样定位是描述、参数由 Hydra 读、渲染器负责积分，MaterialX 节点"会与原有的 VOP 运算重复"、底层和 vexfunction 一样用 coremath，"OpenUSD 说到底，是尽可能将描述与计算分离，但又不能完全归为描述"，物理上不存在 50% 金属、美术考量才允许 0–1 混合，镜面三种参数是"用美术的绘制手段来作假"，电介质三成分和例子（木材、混凝土、墙漆 / 塑料、大理石、皮肤 / 玻璃、液体）；标准曲面页两句"标准曲面材质的本质，是在微观几何体上对半球面进行积分求解"和"与其说我们在调材质，不如说我们是在用统计学和数值积分，来近似模拟微观几何体与光子的碰撞概率"，渲染方程 Lo = Le + ∫ fr·Li·(ωi·n) dωi，D 是法线朝向的概率、G 是遮挡、(ωi·n) 是余弦投影面积；概率密度函数页只留一句"PDF 是指导随机样本如何生成的工具"；法线分布函数页你的原话"各向同性和各向异性都是对 NDF 弹出一个参数，实际上是一种公式的不同参数设定 coefficient，修改的公式的都是 NDF"，两条公式改纯文本：D\_iso(h) = α² / (π·((n·h)²·(α²−1) + 1)²)，D\_aniso(h) = 1 / (π·αt·αb·((t·h/αt)² + (b·h/αb)² + (n·h)²)²)，αt = αb = α 时退化成各向同性。要改：OpenPBR 页后半"公式层"（F82-tint、IOR 重标定、薄膜干涉，结论"三组参数都插在 F 位置，D + G 骨架不变"）是参数怎么改 F 的问题，挪到合并组 2 当附录；"声明式语言……scheme 就是一个类，variant 就是变体"那段挪到合并组 3；标准曲面页没讲 F，补一句"F 决定反射多少、进入多少"并链接合并组 2；`<b>$D$</b>` 修掉，全部 LaTeX 改纯文本；人名术语换成描述性叫法（Cook–Torrance → 微表面镜面反射公式（Cook–Torrance），Fresnel → 界面反射比（Fresnel），Smith → 微表面遮蔽函数（Smith），Lambert 余弦定律 → 余弦投影定律，Monte Carlo → 随机抽样积分）；3 张知乎外链图我们看不到，迁移前确认还在不在。随机抽样积分的一般理论放 Numerical Analysis，这里只留渲染里的用法。合并后建议做成 HTML 讲解页：一个 α 滑杆看法线分布变扁、各向异性拉成椭圆，一张漏斗图，一个"均匀抽样 vs 按 D 抽样"噪点对比（这几个图是我的建议）。
2. OpenPBR 参数结构。主页 [OpenPBR：界面、内部介质与混合（草稿）](https://app.notion.com/p/4413d285472683c18e2b0116167473c5)，并入 [OpenPBR：以 DFG 为锚点理解材质模型](https://app.notion.com/p/7b93d2854726830e84d481c3586e25d5)、[Metallic-Roughness工作流](https://app.notion.com/p/4013d2854726819bb4c1fe2fc5f1ae99)。主页的"界面 + 内部介质 + 混合"当正文骨架，DFG 页的参数表当附录。要保留：主页"纯态负责物理正确，混合负责表示现实材料的不均匀"放开头，每个纯态 = "一个界面 + 一种内部介质"，Metalness 和各 Weight 是覆盖率或开关不是物质成分，"DFG 描述的是整个粗糙界面"、反射拿 F 进入拿 1−F，内部介质纯态表（漫反射基底 / 次表面 / 透射 / 金属），"次表面与透射同一类物理，两套参数"和"漫反射基底是次表面散射的极限"，和 Standard Volume 的三行对照表（链接合并组 6），薄壁模式，嵌套 mix 伪代码，"不存在既像玻璃又像玉石的均匀材料"，翡翠玻璃种 vs 糯种用遮罩分区、起雾 / 冰融化 / 生锈用权重过渡这几个例子，使用规则"纯材料权重取 0 或 1，中间值只来自遮罩、过滤、过渡"，读参数四步；DFG 页的方法句"节点参数是面向创作的控制接口，不是 D、F、G 三个公式项的同义词"，"DFG 只是微表面镜面反射的计算配方"，"粗糙度……主要改变 D 的法线分布，并与 G 的遮蔽计算联动"，Houdini 分支版本参数不是多层叠加，Base / Specular / Transmission / Subsurface / Fuzz / Coat / Thin Film / Emission / Geometry 各参数表和总流程图；Metallic-Roughness 你的开头"其实 metallic 主要是用来画贴图，参数调节的话很随机的，后续影响 specular 的部分有限"，黑白 Mask 只在边缘一圈灰（和主页"Metalness 贴图只在剥落、划痕边缘和 mipmap 时出现小数"是同一个观点，合成一句），铁锤塑料握把和掉漆表壳的例子，成熟流程里几乎不碰 Specular、时间都花在 Roughness 贴图的指纹划痕灰尘上，你的总结"这个点反弹光线的能量有多大（Metalness/Specular），以及它反弹方向的集中概率有多高（Roughness）"；合并组 1 挪来的公式层结论。要改："Metallic=1 时无论 Specular 拉到 0 还是 1 都不会有任何变化"按 OpenPBR 改（金属分支的 Specular Weight / Color 仍控制边缘色调）；"0.5 对应 4%"注明是 Standard Surface / UE 的约定；"2% 水、4% 塑料、8% 钻石""金属 50%\~100%"标成经验值；Gemini 腔（"您把这三个看似独立的 UI 参数完美地还原到了……"）删；转义坏掉的 `\*\*“镜面反射（Specular Reflection）”\*\*` 和用 `$\rightarrow$` 写的箭头修掉；标题去掉"草稿"；Metallic-Roughness 的分类从 OpenUSD 改到 OpenPBR；人名术语换掉（Walter 2007 → 粗糙界面透射模型，Beer 定律 → 指数衰减吸收，Abbe Number → 色散系数，Belcour–Barla → 薄膜干涉公式，Schlick → 反射比近似式）；对规范和 SideFX 文档的转述见"要核实的说法"。两个 HTML 附件看不到，导出后可能直接就是要用的交互图。合并后建议做成 HTML 讲解页：一张"参数 → 哪个界面 / 哪种介质 / 是否覆盖率 / 是否叠层"的可点查表，一个遮罩分区示意（纯态只取 0 和 1，过渡带才有小数）。
3. OpenUSD 合成与层。主页 [Composition Arcs](https://app.notion.com/p/4103d2854726804eaf85e28b2a034d88)，并入 [Scene Graph Tree](https://app.notion.com/p/2623d285472680ef9f96d0425137c51f)、[Flatten](https://app.notion.com/p/26a3d2854726806e9a6adccdf439bb4a)、[Schema](https://app.notion.com/p/22e3d285472680e7ad74da0e5dcfbacb)。要保留：开头放你的定义原文"Scene Graph Layers（磁盘文件堆叠） ＋ Prim 与 Layer 合成运算 ＝ Scene Graph Tree"；LIVRPS 六种规则和各自用途（Local & Sublayers、Inherits 批量改同类、Variant Sets 多分支开关、References 只存路径、Payload 延迟加载、Specializes 只在下游没有覆盖时生效）；Flatten 的 ASCII 图和你的话"flatten 的作用单位是 layer"；Schema 两句原文"Schema 决定了某种类型的 Prim 拥有哪些默认字段（Property），这些字段包括 Attribute 和 Relationship"和"Schema 将数据层赋予了语义"；从合并组 1 挪来的那段"它是一种纯粹的声明式语言，同时包含面向对象语言的全部操作：schema 就是一个类，variant 就是变体，并具备封装、继承和多态"。要改：原文写的 scheme 是笔误，改成 schema；我建议补两个具体 schema 当例子，UsdGeomCamera（合并组 5）和 UsdRenderSettings（合并组 4），把"从 schema prim 角度理解"落到实处。合并后建议做成 HTML 讲解页：LIVRPS 画成一摞层，上层盖下层；Flatten 画成几层压成一层。
4. 渲染设置。主页 [Solaris 渲染设置：Render Settings、Render Geometry Settings 与 VEX](https://app.notion.com/p/f443d285472683e78b92018958a9082e)，并入 [Render Settings 和 ROP USD Rendering](https://app.notion.com/p/2623d285472680d281fce21187ddb0f3)。要保留：Render Settings 页你的 3 条评论原文放开头当主线（"归根到底还是在做场景的描述，不涉及到计算"，"从schema prim角度去理解，参考AI对话，我觉得会非常简单"，"USD Stage 构建完成 → ROP USD Render 调用 Hydra API → Hydra Delegate 调用对应渲染器的 C++ 实现（动态库）去执行渲染计算。"），后端流程图和 ROP USD Render 的职责清单；主页"Render Settings 描述一次渲染的配置，Karma 的 Default Geometry Settings 只是其中一个子用途"，Render Geometry Settings 写的是对象级渲染器属性、不是另一个 UsdRenderSettings prim，局部值通常优先、Override Geometry Settings 可反过来，"要让表面更像镜子，应调整材质；要让镜面间的多次反射继续传播，才考虑提高 limit"，运动模糊三层作用范围，数据落点图（/Render/MainSettings vs /World/Hero 的 primvars:karma:object:reflectlimit），primvar 可放父级 Xform 由子级继承，VEX 原样 `usd_setprimvar(0, @primpath, "karma:object:reflectlimit", 4.0); usd_setprimvar(0, @primpath, "karma:object:refractlimit", 6.0);`（Primitives 指向 /World/Hero/mesh，名字不带 primvars: 前缀），你手写的补充"本质上在对接 USD 的 Hydra 接口"。要改：旧页"RenderSettings 影响所有 Geometry"按主页更正；两页重复的 RenderSettings / RenderGeometrySettings 匹配规则只留一份；分类从 Task 改成渲染设置。Gas 迁来的"速度场缩放后如何匹配运动模糊"放进运动模糊那一节（结论"vel 和几何按同一比例缩放"和你的提问原文）。合并后建议做成 HTML 讲解页，主图就是那张数据落点图：一棵 Stage 树，/Render 和 /World/Hero 两处高亮，标出哪个属性写在哪。
5. 相机。主页 [USD 相机（USD Camera）](https://app.notion.com/p/4263d285472681f6bd24d71b0143b6cb)，并入 [Lens Model](https://app.notion.com/p/22f3d285472680b4992ae8f37ebd7cb7)。这是工作流程页，主页内容全部保留，Lens Model 只补主页没写的几条。要保留：两层结构（UsdGeomCamera 所有渲染器读 + Karma 专属镜头层，焦距光圈对焦快门永远来自第一层）和 /cam\_main 属性树，"相机是生成主光线的规则"，属性表和单位（焦距、aperture 是场景单位的 1/10，米制下 40mm 存 0.4），FOV 公式改纯文本 FOV\_h = 2·arctan(aperture\_h / (2·f))、FOV\_v = 2·arctan(tan(FOV\_h / 2)·res\_y / res\_x)，算例（36mm 传感器 + 40mm ≈ 48.5°，35mm ≈ 54.4°，多装约 14%，16:9 下 40mm 竖向半视角约 14.1°），景深 D = f / N、c = D·|s − s\_f| / s · f / (s\_f − f)，镜头材质绑定在视口关材质显示时会失效，CVEX 镜头着色器字符串格式和"自写要做成 HDA 并勾 Save cached code"，输入输出清单，Physical Lens 能做的效果；三条踩坑全文（Camera LOP 编辑模式即使全设不改也会写入 50mm / fStop 0 / 对焦 5m，v017 起改用创建模式新建相机；headless hython 里 Wrangle 写 lensshadervop 不会自动生成字符串，Camera LOP 创建模式的隐藏 lensshader 参数是 shaderString() 表达式、headless 下也生成完整字符串，镜头 VOP 可放 Material Library；漏掉 aramp\_*、toffset\_ramp\_*、shutter\_curve\_\* 三条 ramp 时 Karma XPU 直接崩溃 exit 139）；完整 LOP Attribute Wrangle VEX 一字不改；项目取值（五边形光圈、旋转 77.8°、curvature −0.01、色差 0.01、暗角 1、lens exposure 0.803，桶形畸变会轻微放大画面，想同样取景就把 curvature 归零）。从 Lens Model 补进来：OpenCV 畸变参数（径向 k1–k6、切向 p1、p2），焦点映射（贴图逐像素控制 F-stop 和焦距，near / far 映射），Lens Material 工作流"比 VOP 更高效、可动画化，VOP 保留做向后兼容"（文档转述，待核），Time Scale 不等同 shutterOpen / Close，Karma CPU 支持自定义镜头着色器而 XPU 不支持"自定义"的那条，并在旁边写明主页实测 Physical Lens 在 XPU 下可用、只要字符串写全。要改：Lens Model 的"对原笔记的更正"一节合并后不再需要；LaTeX 改纯文本；和化学仪器子弹时间工程档案互相链接（踩坑来自那个工程）。这组建议迁成 Markdown 工作流程页而不是 HTML，最多加一张两层结构图。
6. Volume 着色。主页 [Standard Volume](https://app.notion.com/p/22f3d28547268076b6ecc41f51907b42)，并入 [Whitewater Shader](https://app.notion.com/p/25a3d285472680a5873cce44c5302fd1)。建议标题"Volume 着色：Standard Volume 与 Whitewater"，前半讲参数，后半是白水做法，做法那节整段搬过去不拆。要保留：VDF 只改方向的概率不改能量，吸收和散射系数单位 m⁻¹，体积发光 EDF 的单位和面光源不同，MaterialX 类型表（VDF、EDF、volumeshader、BSDF 与 VDF 叠成"表面 + 内部介质"），absorption\_vdf 和 anisotropic\_vdf 的参数（anisotropy −1～1：后向 / 各向同性 / 前向），吸收、散射、自发光三过程表，"Volume 着色是沿光线路径积分"，相函数是球面上的函数、可用球谐展开；Whitewater 全文，尤其"不是粒子一套 shader、体积一套 shader"，同一采样点叠体积层和反射层，"体积里本没有表面法线，用 density（或 SDF）梯度当法线"，旧版 Basic Whitewater（volumeshadercore1 + pbrreflect1，法线接 gradient，XPU 不能用），新版 Karma Whitewater VOP 的输入（density 不再直接接入、要自己乘到 scattering / absorption 上，Anisotropy 超过 ±0.8 易出 fireflies，反射层没有 IOR / 界面反射比，Gradient 是世界空间法线只给反射层），新旧对比表，搭建要点（SOP 里准备标量 density VDB 和用 VDB Analysis 求的矢量 gradient VDB，材质里 density 乘到两个系数、gradient 接 Gradient）。要改：坏公式重写成纯文本 L = ∫₀ᴰ T(t)·σs(t)·∫ p(ω′, ω)·L\_in(ω′) dω′ dt + ∫₀ᴰ T(t)·σe(t) dt，T(t) = exp(−∫₀ᵗ σt(s) ds)，σt = σa + σs；"VDF 总是归一化"改成"相函数归一化，VDF 还带着吸收和散射系数"；Henyey-Greenstein → 单参数前后向相函数（Henyey-Greenstein）；"H21 起"和"±0.8"标出处或标经验值。Gas 迁来的两篇放这里："渲染器如何渲染烟雾体积"的核心句"渲染器把网格当成连续函数来采样，格子只是存储方式不是显示方式"放开头；"Karma Pyro Shader 的曲线映射"做成一节"Pyro 着色"，连同你的 Source Range 交互 HTML。和合并组 2 的 Standard Volume 对照表互相链接。合并后建议做成 HTML 讲解页：一条光线穿过 Volume的积分示意，一个 anisotropy 滑杆看相函数波瓣前后倾，一张白水两层叠加图。
7. 合成与色彩。主页 [nuke的原子操作](https://app.notion.com/p/2673d28547268061a4e0f95b941e6b7b)，并入 [ACES](https://app.notion.com/p/1e43d285472680bda30ad823c842d13e)。要保留：你的话"Nuke 节点数量很多，但大多数都是多个基础节点的变体或组合，比如 Keylight 就是抠像用的组合封装"放开头；七大类表（核对节点名后）；截图之间那句语音原文"难怪要单独渲染就是单独渲染的话他可以单独对每一个角色或者场景的物体呢做合成"，后面跟一句整理："分层、分对象渲染是为了合成时能单独处理每个角色或物体"；ACES 你的两句"本质上是如何正确映射 HDR 的问题，ACES 映射相对于光谱来说也是一种 trick 近似"，场景线性空间 gamma = 1.0、数值直接对应光能量，色彩映射默认只在视口或最终 LDR 输出时应用。要改：表里 FileOut、Render、WriteFFmpeg、Bezier 这几个节点名可疑，核对后删或改；4 张截图看不到，导出看有没有价值；分类从"灯光"改成合成。Computing Language 迁来的"贴图绘制与后期合成"放这里一节（预乘 / 直通 Alpha 要 Unpremult → 处理 → Premult，AOV 在场景线性空间重组），它的贴图绘制一半链接到合并组 2 的 Metallic-Roughness 贴图工作流。这组内容少，先留短笔记，不做 HTML。

## 单独做成 HTML 讲解页（1）

- [Task Graph 调度模型](https://app.notion.com/p/20d3d2854726806ea8c3f7c8218d3e6f)：和你一起在 Houdini 里实测的整理，已经是函数式伪代码管线的写法，还带 pdg\_scheduler.html 交互调度图（看不到，导出后直接嵌进去）。要保留：开头你的话"Schedule 和 Graph 解耦"和"换调度器或改 slot 数，图都不用变"；实测"只有开 All Frames in One Batch 或 Cook Frames as Single Work Item 时才是一个 work item 描述 240 帧"；MapReduce 类比和三点不同（任意 DAG、边运行边生长、结果保留可跳过）；generate / partition / ready / schedule / cook 骨架；2 wedge × 4 帧演示（slot 1 / 2 / 4 分别 32 / 17 / 10 步，页里说明是演示值）；Generate When 四种；"依赖只来自图结构，PDG 不解析 DOP，不根据读写路径推断依赖"；Partition 不计算只等待合并，"所以它表达不了模拟的帧间依赖"，8 item 按帧分成 4 区的实测；两层并行和 Slots Per Work Item；三种 Cook 方式；real\_start / real\_end 和 240 帧表（240 / 48 / 1 / 1）；逐帧模式 240 帧总共算 28920 帧的实测，所以模拟用 All Frames in One Batch、跨节点串行用 Feedback；恢复只看路径不校验内容，Resume Partially Cached Batches 伪代码和 6 帧实测表，"没有 sim cache 时只省写文件不省解算"；7 条使用原则原文。要改：分类从 Task 改成调度；加一段"实例：拍屏流程"，只放链接；Dynalink 的规格文档里链接这页（schedule 与 graph 解耦、子步调度）。留在本库还是迁去 Dynalink 见问题 1。

## 单独重写（0）

无。

## 原样保留（2）

- [拍屏流程](https://app.notion.com/p/4213d285472681cbbaf3d5529f900ba3)：你的标准拍屏设置，另一个会话每次拍屏都先读这页照搭。正文一个字不改、不合并、不拆：节点链（caches\_done → viz\_flipbook → viz\_expand → viz\_watermark → viz\_wait → viz\_mp4，加 makedir 和 localscheduler），ROP Flipbook 全部参数（loppath /stage/VIZ\_STAGE、相机 /rig/cam\_pivot/follow\_cam、singletask on、res 960 540、ocioview "sRGB - Display" / "Un-tone-mapped"、headlight 0.4、pointsize 3、AA 4x、fp16 等），oiiotool 两条参数原样（`--text:x=16:y=30:size=20:color=1,1,1 ...` 和 `--ch R,G,B`），ffmpeg 全部参数（libopenh264、yuv420p、-b:v 12M、bt709、iec61966\_2\_1、hffmpeg），调度和 headless 步骤，复用时要改的四项。迁成 Markdown 时逐字迁。页面以外只有两件可以做：分类从"灯光"改成"拍屏 / 流程"（只改属性），Task Graph 讲解页和 Gas 库的"FLIP 粒子预览着色"页链接过来。第 7 条里"（ 1920×1080）"意思含糊，见问题 4，我不建议替你改。
- [LOP 约束节点的实现：VEX 与 CHOP](https://app.notion.com/p/40d3d285472681dcbb3adb9f7dba106c)：Houdini 22.0.368 实测结论，完整。要保留：Parent、Look At、Align、Pin 在 LOP 层用 VEX，Blend、Follow Path、Points、Surface 内部仍是 CHOP；菜单 8 个约束只对应 6 个节点类型（Align 只留旋转、Pin 只留位置，都创建 parentconstraint）；usd\_worldtransform → 算新矩阵 → usd\_addtransform 这条链和 lookat()、maketransform()；内部 sopnet 只服务点实例目标，普通 prim 下不 cook；Blend 用 10 个 geometry CHOP；Follow Path 的 get\_pos wrangle 只把 position 夹到合法范围，真正沿曲线求位置的是 constraintpath CHOP；汇总表。页首加一句"这里的约束是变换约束，不是 Constraints Dynamics 的动力学约束"。可以当 Dynalink 节点实现的参考链接过去。

## 迁到库外（2）

- [CPU 渲染器为什么还活着：材质负载不均](https://app.notion.com/p/41b3d285472681d4b144ef22bf405043)：讲的是 GPU 的 warp 分歧、寄存器压力和 SER，渲染器只是语境，分类标 OpenUSD 也不对。放 Computing Language，和那边的"warp 负载不均 空转 lane""CPU编译优势"合成一篇"CPU 和 GPU 各自便宜在哪"（建议它当主页，那两篇由那边的分拣决定）。要保留：bounce 伪代码（intersect 有 RT core 相对规整，shade 才是真正耗时），GPU 两种代价（分歧串行、按最重材质分配寄存器拖低 occupancy），wavefront 先求交再按材质排序着色，"能做，但划不来，方向反了"那段 PCIe 来回传几百 MB 的论证和"排序本不是瓶颈，真正开销是光线状态写回显存再读出"，SER 和共享内存机器，"不是关键的"三条（乱序和分支预测、核心数、着色器编译），CPU 真正便宜的三点和现实原因，结论"材质杂、场景大、要求一致时 CPU 合适，趋势是混合"。要改：数字见"要核实的说法"。本库材质那一格留一个链接，因为它和 ocean材质编译里你的评论"复杂材质的编译和计算还得靠 CPU"是同一条线。合并后适合做成带 warp 分歧示意图的讲解页。
- [节点图设计](https://app.notion.com/p/d0d3d2854726835a9665013afe978546)：Dynalink UI 节点编辑器的设计稿，放 Dynalink UI 项目资料。唯一的文字原样带走："几何体到 SUBSTEP 的连线由灰白色渐变到紫色；SUBSTEP 到几何体数据导出的连线由紫色渐变到灰白色。"图片"几何与动力学UI2x.png"我们看不到，导出一起放过去。

## 丢掉（1）

- [render geometry setting](https://app.notion.com/p/2623d2854726800f94a6d2bd789f18e3)：内容和 Render Settings 和 ROP USD Rendering 页中间一段逐字重复，那段已在合并组 4 保留一份；它的"RenderSettings 影响所有 Geometry"已被 Solaris 渲染设置页更正。没有独有内容。

## 待你拍板（1）

- [人脸打光](https://app.notion.com/p/1eb3d2854726807195d0ec9f8e1abffc)：本库唯一真正讲灯光的页，但只是一张 AI 生成的 5 行表（三点光、蝴蝶光、伦勃朗光、环形光、分割光），没有你自己的话。两个选择：丢掉，或者做成一页带示意图的布光讲解。我的建议是后者但不急：每种光画一张主光位置图（俯视 + 正面阴影形状），伦勃朗光改叫"侧上方三角光（Rembrandt）"，"适合女性 / 适合男性"换成"柔和 / 硬朗"这种描述效果的词（这是我的判断）。如果你最近不做角色灯光，丢掉也不损失什么。

## 和已分拣三库重叠

Gas Dynamics：它要迁出的 4 篇渲染页我建议本库全部接收。"渲染器如何渲染烟雾体积"和"Karma Pyro Shader 的曲线映射"进合并组 6（Volume 着色），前者当开头、后者当"Pyro 着色"一节；"速度场缩放后如何匹配运动模糊"进合并组 4 的运动模糊一节；"ocean材质编译"讲的是 XPU 渲不了老 ocean 材质、要烘焙置换或换 Ocean Procedural，放材质那一格当一篇独立短页（建议标题"为什么复杂材质还得回 CPU"），挂在合并组 1"描述与计算"那段后面，旁边链接 Computing Language 里的 CPU 渲染器页。白水的来源（FLIP 白水粒子）留在 Gas，Whitewater 做法那节链接过去；Gas 保留的"FLIP 粒子预览着色"页链接本库的拍屏流程。

Geometry Context：Whitewater 用 VDB Analysis 求 density 或 SDF 的梯度当法线，"网格当连续函数采样"也是 Volume 插值的问题，这两处理论留在 Geometry Context（Memories 仓库里的 Volume 笔记），本库只链接。

Constraints Dynamics：只有名字重叠。LOP 约束节点讲的是变换约束（Parent、Look At），和 Bullet / Vellum 的动力学约束无关，不迁、不合并，页首注一句即可。

另外三处库外重叠：Computing Language 迁来"贴图绘制与后期合成"（进合并组 7），本库迁出 CPU 渲染器页，"异构运算"那句留在那边；Numerical Analysis 放随机抽样积分和概率密度的一般理论，本库只留渲染用法；Dynalink 接收节点图设计，Task Graph 和 LOP 约束节点被 Dynalink 规格文档链接。

## 只有图或附件看不到的页

HTML 附件三个：OpenPBR-DFG-节点参数解释图.html（DFG 锚点页）、OpenPBR-界面-介质-混合.html（界面/介质/混合页）、pdg\_scheduler.html（Task Graph 页）。这三个很可能就是你要的交互图，合并前先导出看。图片：DFG 锚点页末尾 2 张截图；OpenPBR 页 3 张知乎外链图（外链可能失效）；nuke的原子操作 4 张截图；节点图设计整页就是一张"几何与动力学UI2x.png"。其余页面没有截断，也没有读不出的块。

## 要核实的说法（合并时一起查）

1. 坏公式。Standard Volume：`$L(\mathbf x,\omega)=\underbrace{...}_{\text{散射贡献}}<br />+\underbrace{...}$` 和 `${\underbrace{\int_{S^2} ... d\omega'}<br />}_{\text{相函数，决定散射方向分布}}$`（插了 `<br />`，第二个花括号结构也不对），单位写成 `$W m⁻³ sr⁻¹（$`，`$T(t)=e^{-\int_0^t\sigma_t(s)ds}，\sigma_t=\sigma_a+\sigma_s$` 里混了全角逗号，纯文本写法见合并组 6。Metallic-Roughness：`\*\*“镜面反射（Specular Reflection）”\*\*` 转义坏了，`$\rightarrow$` 用 LaTeX 写箭头。标准曲面材质合并openpbr：`<b>$D$</b>` 拆在加粗标签里。OpenPBR 页 "F\_s(μ)=|(1−η)/(1+η)|²" 左边带 μ、右边与 μ 无关，记号不严谨。其余 LaTeX 完好但要改纯文本：OpenPBR、DFG 锚点、界面/介质/混合、法线分布函数、USD 相机。
2. 页面之间的矛盾。Metallic-Roughness"Metallic=1 时 Specular 完全失效"和 DFG 锚点页"金属分支 Specular Weight / Color 控制边缘色调"相反，以 OpenPBR 规范为准。旧 Render Settings 页"RenderSettings 影响所有 Geometry"和 Solaris 页"Default Geometry Settings 只是一个子用途"相反，以后者为准。Lens Model"XPU 不支持自定义镜头着色器"和 USD 相机"Physical Lens 在 XPU 下实测可用"不矛盾，但要写清"自定义"和"预制 Physical Lens"的区别，否则读起来像矛盾。
3. 对 OpenPBR 规范和 SideFX 文档的转述要对原文：F82-tint 的 μ̄ = 1/7 和 Δ82 的具体形式、specular\_weight 的 IOR 重标定 η′ = (1+ε)/(1−ε)、"九个 slab"、"transmission\_weight 自动联动 IOR"（OpenPBR 页，AI 写的精确公式）；"Houdini 22 中 Specular Weight 也会调整 specular\_ior""SideFX 建议用 Specular Color"（DFG 锚点页）；"镜面反射项合并同类项后只保留一份""Transmission Weight 中间值物理上含糊"（界面/介质/混合页）；"Lens Material 更高效、可动画化"（Lens Model）。
4. 无出处的数字。CPU 渲染器页："EPYC 最多 192 核""L3 几百 MB""GPU radix sort 每秒几十亿个 key""RTX 5070 支持 SER"，以及"Arnold GPU 让 CPU 兜底复杂着色"这种混合说法可能不准（Arnold GPU 不是 XPU 那种混合）；"5090 约 170 个 SM"大致对。Whitewater："H21 起"新增 Karma Whitewater VOP、"超过 ±0.8 容易出 fireflies"。Metallic-Roughness 的 2% / 4% / 8%、50%\~100% 是常见经验值。Standard Volume 的 EDF 单位要对 MaterialX 规范。
5. Nuke 节点名：FileOut、Render、WriteFFmpeg、Bezier 疑似编的或混进来的，核对 Nuke 当前节点列表。
6. 分类（Status）标错：CPU 渲染器、Metallic-Roughness 标 OpenUSD；nuke的原子操作、拍屏流程标"灯光"；Task Graph、节点图设计标 Task。合并迁移时一起改。

## 要你定的问题

1. Task Graph 调度模型留在本库当"调度"一层，还是迁去 Dynalink 设计资料？按你那句"归根到底还是在做场景的描述，不涉及到计算"，调度确实不是描述。但它是 Houdini 实测、拍屏流程就是它的实例，迁走会把配方和规则拆到两处。我建议留在本库，Dynalink 规格里链接它。
2. 材质这 7 篇合成两篇（积分与概率 / 参数结构）还是一篇？我建议两篇互相链接：一篇讲一个纯态在算什么（漏斗、D、PDF），一篇讲参数怎么组织（界面、介质、覆盖率），合成一篇会太长，你那几句原话会被参数表淹没。
3. Gas Dynamics 那 4 篇渲染页是否接收、按上面的位置放？我建议接收，ocean材质编译单独成一篇短页，其余三篇并进合并组 4 和 6。
4. 拍屏流程第 7 条"分辨率（ 1920×1080）"：是想把默认 res 从 960 540 改成 1920×1080，还是只提醒复用时可以改？这页是拍屏会话的固定依据，我不建议替你改，你说一句我只记下你的意思，正文由你自己改或明确让我改。顺带确认：页尾要不要加一行链接到 Task Graph 讲解页，还是正文和页尾都不动（我倾向都不动，只从别的页链接过来）。
