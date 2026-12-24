<!-- notion-backup | exported 2026-12-22T22:04:00Z | id 1df3d28547268087bddee41ca8af5cf3 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3 as of 2026-11-10T04:21:22.863Z:
<page url="https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3">
<page-discussions discussion-count="1" url="pageDiscussions://1df3d285-4726-8087-bdde-e41ca8af5cf3">
<example-discussions>
<discussion id="discussion://1df3d285-4726-8087-bdde-e41ca8af5cf3/1df3d285-4726-8087-bdde-e41ca8af5cf3/5163d285-4726-8234-aa67-83eee0823688" comment-count="1" resolved="false" type="comment" context="page">
<comment id="2083d285-4726-80b1-839b-001d830bdd2e" url="https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3?d=5163d28547268234aa6783eee0823688&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-04T01:38:01.259Z">在理清vellum的粒子属性和约束属性的时候，我想到无论sop如何设置属性，到dop都是由dop读取，那么我如何用dop的dataview去查看呢</comment>
</discussion>
</example-discussions>

</page-discussions>

<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3","主题分组":"Vellum约束","分类":"原理","名称":"Vellum属性","求解器":"Vellum"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### XPBD 概览

- 时间积分：一阶与二阶两类。第一阶实现简单稳定，第二阶精度更高、能量保持更好。
- 质点-弹簧系统的弹性势能：\$E = tfrac\{1\}\{2\}k,(ell-ell\_0)\^2\$。在 Vellum 中，各类约束以能量或几何误差的形式体现，解算时通过投影最小化误差。
- 图色（Graph Coloring）：将互不冲突的约束拆分为批次并行到 GPU，保证同一批次内的约束互不干扰。
- 碰撞约束：以点到面的法向距离构造约束，内部由碰撞检测模块生成接触法向与穿透深度。

---

## Particles 点属性（常见）

- <code>@P</code> 位置
- <code>@v</code> 速度
- <code>@pscale</code> 粒子半径
- <code>@mass</code> 质量
- <code>@active</code> 是否参与解算。与 <code>@stopped</code> 互为相反意义，满足 <code>@active = !@stopped</code>。
- <code>@isgrain</code> 是否为颗粒（Grain）
- <code>@attractionweight</code> 粒子吸引权重
- <code>@orient</code> 四元数朝向
- <code>@w</code> 角速度 \$boldsymbol\{omega\}\$，与 <code>@orient</code> 配合
- <code>@density</code> 密度（常与 <code>@pscale</code> 一起推导 <code>@mass</code>）
- <code>@friction</code> 摩擦系数
- <code>@restitution</code> 弹性恢复系数
- <code>@targetP</code> 目标位置（Pin 等约束使用）
- <code>@pintoanimation</code> 固定到动画的模式开关
- <code>@targetorient</code> 目标朝向（四元数）
- <code>@pintype</code> 固定类型（如 soft、hard）
- <code>@pinattrs</code> 固定哪些属性（如 P, orient）
- <code>@id</code> 点唯一标识
- <code>@age</code>、<code>@life</code> 粒子寿命
- <code>@collisionignore</code> 忽略碰撞的组
- <code>@animationpath</code>、<code>@animationprim</code>、<code>@animationuv</code> 固定到变形几何体时的定位信息

---

## Constraints 约束图元属性（常见）

- <code>@type</code> 约束类型，如 distance, bend, attach, stitch, weld, pressure, shapematch
- <code>@stiffness</code> 刚度
- <code>@compressionstiffness</code> 压缩刚度（Distance 特有）
- <code>@dampingratio</code> 阻尼比（常见更准确的名称，早期写作 <code>@damping</code>）
- <code>@restlength</code> 静止长度（目标长度），形变为 $\Delta L = \ell-\ell_0$
- <code>@restangle</code> 静止角度（Bend）
- <code>@restvector</code> 静止向量（Bend/Hair）
- <code>@bendstiffness</code>、<code>@stretchstiffness</code>、<code>@twiststiffness</code> 分别控制弯曲、拉伸、扭转刚度
- <code>@pressure</code> 压力（Pressure 约束强度，正膨胀、负收缩）
- <code>@restvolume</code> 静止体积（Pressure/Volume）
- <code>@breakthreshold</code> 断裂阈值
- <code>@breaktype</code> 断裂类型，如 "stress"、"distance"、"ratio"
- <code>@targetpath</code>、<code>@targetprim</code>、<code>@targetuv</code> Attach/Weld 的目标信息
- <code>@gluetoanimation</code> 是否跟随目标几何体动画
- <code>@constraint_tag</code> 约束标签，常用于 Property 节点筛选与批量编辑
- <code>@layer</code> 层，用于组织约束与控制解算顺序

---

## 碰撞约束的形式（示例）

点到面非穿透约束可写作

$$
C_{\text{col}}(\boldsymbol{x}_p,\boldsymbol{x}_t) = (\boldsymbol{x}_p-\boldsymbol{x}_t)\cdot \boldsymbol{n} - d \; \ge 0,
$$

其中 $\boldsymbol{n}$ 为接触法向，\$d\$ 为安全距离（常取 0）。

---

## DOP Data View 提示

SOP 设置的点/图元属性在 DOP 中由求解器读取。要在 DOP 中查看：

1. 在 DOP Network 中选中 Vellum 对象或相关 Data。
2. 打开 Details View，切换到 Geometry 或 Constraints 数据条目。
3. 在 Geometry Spreadsheet 中查看点（Particles）与图元（Constraints）的属性表。

备注：属性命名可能在 SOP 与 DOP 阶段有轻微差异，留意求解器内部命名规范。
</content>
</page>
<!-- notion-backup: comments -->
<discussions total-count="1" shown-count="1">
<discussion id="discussion://1df3d285-4726-8087-bdde-e41ca8af5cf3/1df3d285-4726-8087-bdde-e41ca8af5cf3/5163d285-4726-8234-aa67-83eee0823688" comment-count="1" total-comment-count="1" resolved="false" type="comment" context="page">
<comment id="2083d285-4726-80b1-839b-001d830bdd2e" url="https://app.notion.com/p/1df3d28547268087bddee41ca8af5cf3?d=5163d28547268234aa6783eee0823688&amp;pvs=42" user-url="user://1dbd872b-594c-8163-8b95-00020696e725" datetime="2025-06-04T01:38:01.259Z" by-you="true">在理清vellum的粒子属性和约束属性的时候，我想到无论sop如何设置属性，到dop都是由dop读取，那么我如何用dop的dataview去查看呢</comment>
</discussion>
</discussions>
