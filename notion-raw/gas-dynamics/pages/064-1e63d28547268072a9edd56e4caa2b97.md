<!-- notion-backup | exported 2026-12-23T11:36:03Z | id 1e63d28547268072a9edd56e4caa2b97 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e63d28547268072a9edd56e4caa2b97 as of 2026-10-22T14:33:11.649Z:
<page url="https://app.notion.com/p/1e63d28547268072a9edd56e4caa2b97" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e63d28547268072a9edd56e4caa2b97","分类":"解算框架与DOP结构","名称":"Static Object","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<ul>
<li>
Static Object 把一段 SOP 几何 + 变换 + 碰撞/物理参数 打包成 DOP 对象
</li>
<li>
它既可以输出 Volume SDF，也可以直接用多边形表面；更提供 Velocity、摩擦、Bullet Shape 等数据。
</li>
<li>
在 FLIP / Pyro 中，Static Object 是 Gas Build Collision Mask 的输入源；在 Bullet / Cloth / POP 中则直接参与各自的碰撞解算。
</li>
<li>
Static Object 可以带有任意 世界/对象级动画，甚至 逐帧形变；
</li>
<li>
它只是 不受 其他物体或力场回馈——即不被 RBD / Bullet 解算器更新 Position 数据。 
</li>
<li>
这意味着你可以把一段带关键帧或 BlendShape 的几何直接当成动碰撞体（moving collider）。
</li>
</ul>

---

### Volume SDF/Surface

<table>
<tr>
<td>
选项
</td>
<td>
用途
</td>
<td>
典型场景
</td>
</tr>
<tr>
<td>
<b>Use Volume Based Collision Detection</b>
</td>
<td>
先对几何栅格化 → <b>SDF</b> → 高速、鲁棒碰撞
</td>
<td>
FLIP、Pyro、RBD Volume、Cloth/Volume Collider
</td>
</tr>
<tr>
<td>
<b>关闭</b>
</td>
<td>
直接用三角面做连续碰撞检测
</td>
<td>
薄片、复杂开孔网格、Bullet Concave Mesh
</td>
</tr>
</table>

### 提供的不只是 Volume

Static Object 节点会同时附带：

<table>
<tr>
<td>
子数据 (Subdata)
</td>
<td>
说明
</td>
</tr>
<tr>
<td>
<b>Geometry</b>
</td>
<td>
原始或变形后的网格 / 体积
</td>
</tr>
<tr>
<td>
<b>Position / Velocity</b>
</td>
<td>
由 Object 变换或 SOP 形变推导的时变位移、速度
</td>
</tr>
<tr>
<td>
<b>Collision</b>
</td>
<td>
碰撞几何设置；对于 FLIP/Pyro 会被 Gas Build Collision Mask 采样成 <code>collision</code> SDF 与 <code>collisionvel</code>
</td>
</tr>
<tr>
<td>
<b>Physical</b>
</td>
<td>
Bounce、Friction、温度等标量，用于 RBD/Cloth/FEM 等
</td>
</tr>
<tr>
<td>
<b>Bullet Data</b>
</td>
<td>
若参与 Bullet Solver，可选择 Convex Hull、Compound、Concave 等 Shape 并设置 Collision Padding
</td>
</tr>
</table>

- FLIP/Pyro：<code>collision</code> + <code>collisionvel</code> → Gas SDF to Fog → <code>collisionweight</code> → Enforce Boundary & Pressure Solve
- POP 粒子：Point Collider DOP 会对粒子做体积交叉检测或射线检测。 ([Point Collider dynamics node - SideFX](https://www.sidefx.com/docs/houdini/nodes/dop/pointcollider.html?utm_source=chatgpt.com))
- Bullet RBD：直接用 Bullet Shape 做刚体碰撞。 ([Static Object](https://www.sidefx.com/docs/houdini/nodes/dop/staticobject.html))

### 在 FLIP / Pyro 管线中的典型数据流

```txt
Static Object (SOP Geometry)
        │
        ▼
Gas Build Collision Mask
        │   生成 collision SDF + collisionvel
        ▼
Gas SDF to Fog
        │   生成 collisionweight
        ▼
Gas Enforce Boundary
        │   处理壁面速度条件
        ▼
Gas Project Non-Divergent / Pressure Solver

```

所以 Static Object 既负责把几何搬进 DOP，也提供初步碰撞参数；真正的 SDF 采样与权值计算由下游 Microsolver 完成。

<table>
<tr>
<td>
字段
</td>
<td>
作用机制
</td>
<td>
典型场景与注意事项
</td>
</tr>
<tr>
<td>
<b>Mode</b>
</td>
<td>
决定如何从几何体生成可供求交的“体积表示”（SDF 或 Fog）。• <b>Ray Intersect</b> 先把表面多边形转换为三角网格，再在 X/Y/Z 三个主方向上做体素化扫描线；速度快、适合大型静态几何。• <b>Meta Balls</b> 把每个点视为一个 metaball，将场值累加后重建 SDF；专门给旧版 metaball 资产用。• <b>Implicit Box / Sphere / Plane</b> 忽略源几何，直接用一个解析体（盒/球/平面）填充体素网格，几乎无开销；常用于地面、容器。• <b>Minimum</b> 允许你同时指定多种体素来源（上方 Ray、Implicit 等），最终取各体素值的最小值→得到“并集”体；可混合解析体与扫描体。• <b>Volume Sample</b> 直接读取 SOP 里的体积（VDB/Sparse 或密集卷）作为 SDF。最保真，避免二次体素化误差；普遍推荐。• <b>Heightfield</b> 专门针对 2.5D HeightField，沿 +Y 方向扩展成体积；地形/海面碰撞高效做法。
</td>
<td>
- 如果已有 VDB SDF，优先 <b>Volume Sample</b>；否则用 <b>Ray Intersect</b> 生成。- <b>Minimum</b> 可把建筑外壳（Ray）与无限地面（Plane）合并。
</td>
</tr>
<tr>
<td>
<b>Division Method</b>
</td>
<td>
体素分辨率的指定方式。• <b>Uniform Divisions</b> 由下一项数值直接给定 voxels 数量。• <b>Max Axis / etc.</b> 根据包围盒尺寸，保证最长轴有给定数量的体素，其余按比例缩放。
</td>
<td>
- 场景尺度差异大时，用 Max Axis 可避免分辨率爆炸。
</td>
</tr>
<tr>
<td>
<b>Uniform Divisions (或 Divisions)</b>
</td>
<td>
与上项配合：• Uniform 模式：三轴都用这里的整数。• Max Axis 模式：这是最长轴的体素数。
</td>
<td>
- 网格越细，SDF 精度越高但内存/碰撞开销线性增长。
</td>
</tr>
<tr>
<td>
<b>Sign Sweep Threshold</b>
</td>
<td>
“符号扫掠”算法里，若体素离已知符号边界距离低于此阈值，就提前终止 BFS；避免密集几何造成深度搜索。默认 3。
</td>
<td>
- 只在 <b>Ray Intersect</b> 自动建 SDF 时有效。调整它可以加速非常复杂模型的体素化。
</td>
</tr>
<tr>
<td>
<b>Max Sign Sweep Count</b>
</td>
<td>
控制符号扫掠最大 BFS 深度；到达此深度仍未知符号的体素会被标记为“未定义”，可能导致穿透。
</td>
<td>
- 发生“空壳”模型或破面时可适当增大。
</td>
</tr>
<tr>
<td>
<b>Offset Surface</b>
</td>
<td>
在生成 SDF 后整体加/减一个常量（单位=场景单位）。>0 让对象“膨胀”，\<0 让对象“收缩”。
</td>
<td>
- 用于给刚体留安全边界，或让布料比实际模型稍微贴身。
</td>
</tr>
<tr>
<td>
<b>Tolerance</b>
</td>
<td>
求交判定所用距离阈值，防止浮点误差导致的抖动/黏连；只在求最近点、推进步长时使用，通常保持默认 0.001。
</td>
<td>
- 碰撞穿透可尝试调大，吸附过强可调小。
</td>
</tr>
</table>
</content>
</page>
