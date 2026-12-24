<!-- notion-backup | exported 2026-12-22T21:49:54Z | id 40c3d2854726804a8e10c5de2ea5ca35 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/40c3d2854726804a8e10c5de2ea5ca35 as of 2026-11-03T09:10:25.601Z:
<page url="https://app.notion.com/p/40c3d2854726804a8e10c5de2ea5ca35">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/40c3d2854726804a8e10c5de2ea5ca35","分类":"原理","名称":"channel的替代实现","来源":"","状态":"曲线"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
下面的列表基于 H22 文档里的 CHOP 节点。"替代"指的是在 SOP 层用 VEX（必要时配合内置 SOP 节点）实现同样的效果。

## 先说四种替代模式

CHOP 和 SOP 最大的区别是：<b>CHOP 一次拿到整段时间的数据，SOP 每帧独立 cook。</b> 所以替代方式分四种：

| 模式 | 做法 | 适用 |
| --- | --- | --- |
| <b>A 时间函数</b> | 直接用 <code>@Time</code>/<code>@Frame</code> 算，每帧独立求值 | 无状态的生成和运算：噪波、波形、数学 |
| <b>B Clip 几何化</b> | 把整段通道存成几何：每个采样一个点，<code>f@t</code> 存时间，<code>f@v</code> 存值。再用 <code>point()</code> 访问前后样本 | 需要前后帧的运算：滤波、导数、积分、重采样 |
| <b>C Solver SOP</b> | 在 Solver SOP 里逐帧积累状态 | 有状态的运算：滞后、弹簧、计数、保持 |
| <b>D 无替代</b> | VEX 做不了，或者做了也不划算 | 音频、外部设备、通信 |

<b>模式 B 示例</b>（Box 滤波，替代 Filter CHOP）：

```c
// wrangle_build_clip（Detail Wrangle，从参数采样生成 clip）
int start = chi("start"), end = chi("end");
for (int f = start; f <= end; f++) {
    int pt = addpoint(0, {0,0,0});
    setpointattrib(0, "t", pt, (f - 1) / $FPS);
    setpointattrib(0, "v", pt, chf("value", (f - 1) / $FPS));
}
```

```c
// wrangle_filter（Point Wrangle）
int r = chi("radius");
int n = npoints(0);
float s = 0;
for (int k = -r; k <= r; k++)
    s += point(0, "v", clamp(@ptnum + k, 0, n - 1));
f@v_f = s / (2 * r + 1);
```

```c
// wrangle_read_current（Detail Wrangle，取当前帧的值）
int idx = int(@Frame) - chi("start");
f@out = point(0, "v_f", clamp(idx, 0, npoints(0) - 1));
```

<b>模式 C 示例</b>（弹簧，替代 Spring CHOP），放在 Solver SOP 内部：

```c
// wrangle_spring（Solver 内部的 Point Wrangle）
vector target = point(1, "P", @ptnum);   // 第二输入接驱动动画
float k = chf("stiffness"), d = chf("damping");
v@vel += ((target - @P) * k - v@vel * d) * @TimeInc;
@P += v@vel * @TimeInc;
```

---

## 完整节点列表

### 生成器

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Constant | 常量通道 | A | 参数 + <code>chf()</code> |
| Channel | 由参数生成通道 | A | 参数 + <code>chf()</code>，参数可以 K 帧 |
| Noise | 不重复的噪波 | A | <code>noise(@Time * freq)</code>，减 0.5 后居中 |
| Wave | 重复波形 | A | <code>sin()</code>、<code>frac()</code> 做锯齿、<code>step()</code> 做方波 |
| Pulse | 规律脉冲 | A | <code>frac(@Time * rate) < width</code> |
| VEX Waveform | VEX 波形 | A | 本身就是 VEX 函数，直接写 |
| Oscillator | 生成声音 | D | 波形部分可用 A，音频输出无替代 |
| Beat | 手动敲节拍 | D | 可把节拍时间存成数组，再用 A 生成脉冲 |
| Spline | 手动编辑曲线 | A | 动画编辑器 K 帧，或 ramp 参数 + <code>chramp()</code> |
| Fan | 一个通道拆成多个开关 | A | <code>int(v) == i</code> 生成 one-hot |

### 数学与逻辑

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Math | 四则运算、组合 | A | 直接写 VEX |
| Function | 三角、对数、指数 | A | <code>sin()</code>、<code>log()</code>、<code>exp()</code> 等 |
| Vector | 向量运算 | A | <code>dot()</code>、<code>cross()</code>、<code>normalize()</code> |
| Logic | 二值逻辑 | A | <code>&&</code>、<code>\|\|</code>、比较运算 |
| Limit | 限幅、量化 | A | <code>clamp()</code>、<code>rint(v / step) * step</code> |
| Lookup | 用一个通道查表 | A/B | <code>chramp()</code>，或用数组索引 |
| Expression | 表达式改通道 | A | 直接写 VEX |
| Channel VOP | VOP 处理通道 | A/B | Attribute VOP |
| Channel Wrangle | VEX 处理通道 | — | 本身就是 VEX，可以直接迁移到 Attribute Wrangle |

### 时间运算

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Shift | 平移时间区间 | A/B | <code>t - offset</code>，或者索引偏移 |
| Delay | 延迟 | A/B | 同上；对已有几何动画用 Time Shift SOP |
| Time Shift | 在别的时间重新 cook | A | Time Shift SOP；参数用 <code>chf("x", t)</code> |
| Trim | 裁剪区间 | B | 删除区间外的点 |
| Extend | 区间外的取值方式 | A/B | 索引 <code>clamp()</code> 保持首尾，或 <code>%</code> 循环 |
| Cycle | 循环 | A/B | <code>t % len</code>；骨骼用 MotionClip Cycle SOP |
| Stretch | 拉伸区间 | A/B | <code>t * scale</code>，然后插值 |
| Resample | 重采样 | B | 按新时间做线性插值 |
| Warp | 用通道做时间变形 | B | 先算出 <code>t' = warp(t)</code>，再在 clip 里插值 |
| Dynamic Warp | 参照另一个 clip 对齐时间 | — | <b>Dynamic Warp SOP</b>（KineFX 已有） |
| Time Range | 多次 cook 转成区间 | B | 先缓存，再读成 clip |

### 滤波与分析

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Filter | 平滑或锐化 | B | 卷积窗口（见上例）；骨骼和点动画可用 <b>Smooth Motion SOP</b> |
| Slope | 导数 | B | <code>(v[i+1] - v[i-1]) / (2 * dt)</code> |
| Area | 积分 | B/C | 累加求和；或在 Solver 里逐帧累加 |
| Envelope | 邻域最大振幅 | B | 滑动窗口取 <code>max(abs(v))</code> |
| Euler Rotation Filter | 修正欧拉角跳变 | B | 顺序扫描，相邻帧差超过 180° 时加减 360° |
| Count | 穿越阈值计数 | C | Solver 中检测上帧和本帧是否跨过阈值 |
| Hold | 采样并保持 | C | Solver 中按触发条件更新存储值 |
| Trigger | ADSR 包络 | A/B | 找出触发时间点，再用分段函数生成包络 |
| Spectrum | 频谱分析 | D | VEX 没有 FFT，手写可以但不划算 |

### 有状态与动力学

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Lag | 滞后和过冲 | C | Solver：<code>lerp(@P, target, 1 - exp(-dt / tau))</code> |
| Spring | 弹簧振动 | C | 见上面的示例 |
| Jiggle | 抖动跟随 | C | 同 Spring，对平移通道 |
| Feedback | 读取上一帧状态 | C | Solver SOP 本身就是这个功能 |
| Dynamics | 读取 DOP 数据 | — | DOP Import SOP |

### 组合与混合

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Merge | 合并通道 | — | Merge SOP |
| Sequence | 首尾拼接 | B | 合并点序列，平移时间；骨骼用 MotionClip Sequence SOP |
| Copy | 沿时间复制 | B | 循环生成点 |
| Blend | 按权重混合多个输入 | A | <code>lerp()</code> 或加权求和 |
| Composite | 叠加 | A | 相加或 <code>lerp()</code> |
| Layer | 加权叠加多层动画 | A | 加权求和；APEX 有动画层 |
| Interpolate | 输入当作关键帧插值 | A | <code>lerp()</code>、<code>smooth()</code>，或 <code>chramp()</code> |
| BlendPose | 多维示例插值 | B | 手写 RBF 插值，比较复杂 |

### 通道管理

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Rename | 重命名 | — | Attribute Rename SOP |
| Reorder / Shuffle | 重排 | — | 属性操作或数组重排 |
| Delete | 删除通道 | — | Attribute Delete SOP |
| Attribute | 修改属性 | — | Attribute Wrangle |
| Null / Output / Subnetwork / Switch / Foreach | 网络结构 | — | 对应的 SOP 节点 |
| Stash | 缓存运动 | — | Stash SOP 或文件缓存 |
| Pose / Pose Difference | 存储姿势、求差 | B | 存成点或属性，<code>invert(A) * B</code> |

### 变换与约束

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Transform / TransformChain | 组合变换 | A | <code>maketransform()</code>、矩阵相乘 |
| Multiply / Invert / Identity | 矩阵运算 | A | <code>*</code>、<code>invert()</code>、<code>ident()</code> |
| Pretransform | 加入预变换 | A | <code>oppretransform()</code> |
| Constraint Get World Space | 取世界变换 | A | <code>optransform()</code>；LOP 用 <code>usd_worldtransform()</code> |
| Constraint Get Parent Space | 取父级变换 | A | <code>opparenttransform()</code> |
| Constraint Get Local Space | 取局部变换 | A | <code>opparmtransform()</code> |
| Constraint Object / Object Offset | 两物体相对关系 | A | <code>B * invert(A)</code> |
| Constraint Object Pretransform | 物体预变换 | A | <code>oppretransform()</code> |
| Constraint Lookat | 朝向目标 | A | <code>lookat()</code>，就是你贴的那段 LOP 代码的做法 |
| Constraint Parent | 重新父子化 | A | 矩阵相乘 |
| Constraint Offset | 约束后加偏移 | A | 矩阵相乘 |
| Constraint Path | 沿路径 | A | <code>primuv()</code> 取位置，相邻 u 差分求切线 |
| Constraint Points | 绑到点上 | A | 加权平均点位置，用法线和 up 建坐标系 |
| Constraint Surface | 绑到曲面上 | A | <code>primuv()</code> 加 <code>primduv()</code> 建坐标系 |
| Constraint Blend / Simple Blend / Sequence | 混合多个约束 | A | 四元数 <code>slerp()</code> 加位置 <code>lerp()</code> |
| Constraint Transform | 变换约束结果 | A | 矩阵相乘 |
| Export Constraints / Export Transforms | 导出到对象约束网络 | — | SOP 层不需要，变换直接写在几何上 |

### 角色与骨骼

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| IKSolver / InverseKin / Handle | IK | — | KineFX 的 IK Chains SOP、Full Body IK，或 APEX 绑定 |
| ObjectChain | 对象链变换 | — | KineFX 骨骼本身就是点链 |
| Foot Plant | 检测脚步静止 | B | 速度长度低于阈值时标记 |
| Extract Locomotion | 提取根运动 | B | 从骨骼 clip 中分离根关节的平移 |
| Agent | 读取 agent clip | — | Agent 相关 SOP |
| FBX | 读取 FBX 动画 | — | FBX Animation Import SOP |
| Extract Bone Transforms / Extract Pose-Drivers / Stash Pose | 老式骨骼流程 | — | 已标记废弃，用 KineFX |

### 输入输出与导出

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Fetch Parameters | 读参数 | A | <code>chf()</code> |
| Fetch Channels | 读别的 CHOP | — | 几何引用：<code>point("op:...", ...)</code> |
| Geometry | 从 SOP 读通道 | — | 本来就在 SOP 里，不需要 |
| Object | 物体相对关系 | A | <code>optransform()</code> 后矩阵运算 |
| Export | 导出到参数 | — | 参数里写 HScript <code>point()</code>/<code>detail()</code> 读回来，<b>VEX 不能直接写参数</b> |
| File | 读通道或音频文件 | D | 音频无替代；通道数据可以转成几何文件 |
| ROP Channel Output | 输出通道文件 | — | ROP Geometry 输出几何 clip |
| Image | 图像像素转通道 | A | <code>colormap()</code> 采样，或 Copernicus 转几何 |
| Particle | 粒子驱动对象 | — | Copy to Points 或打包实例，不需要 CHOP |

### 音频、设备、通信（基本无替代）

| 节点 | 作用 | 替代 |
| --- | --- | --- |
| Audio In / Band EQ / Parametric EQ / Pass Filter / Pitch | 音频输入和处理 | D |
| Acoustic / Spatial Audio | 空间音频 | D |
| Phoneme / Voice Split / Voice Sync | 语音和口型 | D |
| MIDI In / MIDI Out | MIDI | D |
| Gamepad / Keyboard / Mouse / Mouse 3D / Device Transform | 外部设备 | D |
| Pipe In / Pipe Out / Network | 进程间通信 | D（Python 可做） |
| Record / Gesture | 录制实时输入 | D |

---

## 总结

- <b>约 60% 的节点</b>（生成、数学、变换、约束）可以用模式 A 直接替代，而且 VEX 写起来更直接。
- <b>约 20%</b>（滤波、导数、重采样、拼接）需要模式 B，要先把通道几何化，比 CHOP 麻烦，但可行。骨骼和点动画的情况已经有 Smooth Motion、MotionClip 系列等现成 SOP。
- <b>约 5%</b>（滞后、弹簧、计数）需要模式 C 的 Solver SOP。
- <b>剩下约 15%</b>（音频、设备、通信）基本没有替代，这正是 CHOP 现在真正不可替代的领域。

另外，<b>Export 到参数</b>这件事 VEX 本身做不到，必须通过 HScript 表达式读几何。如果你的目标是驱动 <code>/obj</code> 层的相机或对象参数，CHOP 仍然最方便。在 SOP 和 LOP 流程里，变换直接写在几何或 USD 上，这个问题就不存在了。
</content>
</page>
