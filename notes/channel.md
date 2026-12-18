# 时间曲线 channel

channel 就是把参数 u 当成时间的[曲线](curve.md)：一条通道是一串随时间采样的 float，CHOP 一次拿到整段时间的数据，所以能像处理曲线一样对时间做滤波、求导、积分、平移和重采样。CHOP 和 SOP VEX 的计算往往一模一样，真正的区别在数据模型；大部分 CHOP 节点都能在 SOP 层用 VEX 替代，只有音频、外部设备和通信基本无可替代。

## clip 是什么

clip 就是随时间采样的数据，xyz 向量随时间变化只是其中最常见的一种。一个 clip 可以有任意数量的通道，每条通道叫什么名字、代表什么都可以。

| clip 内容 | 通道 |
| --- | --- |
| 一个物体的变换 | tx ty tz rx ry rz sx sy sz，9 条 |
| 只有位移 | tx ty tz，3 条 |
| 立体声音频 | chan0 chan1（左右声道），2 条，采样率 44100 |
| 一组混合权重 | blend1 blend2 ... blend10，10 条 |
| Constant CHOP | 最多 40 条任意名字的通道 |
| 角色骨骼动画 | 每个关节 9 条，几十个关节就是几百条 |
| MIDI 输入 | 每个音符或控制器一条 |

之所以会觉得 CHOP 是"xyz 三个通道"，可能是因为平时接触 CHOP 大多是在做变换动画，看到的 clip 恰好都是 tx ty tz 这种；约束类节点和 Channel Wrangle 的"按 T/R/S 迭代"模式也会把这些通道按约定组合成向量，强化了这个印象。但 Math、Filter、Noise 这些节点完全不关心通道名的含义，它们只是逐条处理 float 序列。

Houdini 里 "clip" 这个词有好几种意思。CHOP clip 就是上面说的"多条命名通道 × 采样"的表格。KineFX MotionClip 是存储在几何体里的骨骼动画，每个关节是一个点。APEX 动画 clip 是角色文件夹结构里的 .clip，里面存 channel primitive。Agent clip 是群集代理的动画片段。后三种都是"动画片段"的意思，具体数据结构各不相同，和 CHOP clip 不是一回事。

## 例子：look at 用 CHOP 和用 VEX 有什么区别

核心数学是一样的，都是"用自己的位置、目标位置和 up 向量构建一个旋转矩阵"。区别在于数据怎么存、在哪算、结果写到哪。

CHOP 版本（Channel Wrangle，迭代模式设为 Over Samples and Every Translate/Rotate/Scale）：

```c
// 输入 0：自身的变换通道，输入 1：目标的变换通道
matrix src = c->fetchInputMatrix(0);
matrix tgt = c->fetchInputMatrix(1);

vector p  = cracktransform(0, 0, 0, {0,0,0}, src);
vector tp = cracktransform(0, 0, 0, {0,0,0}, tgt);
vector up = chv("up");

matrix3 r = maketransform(normalize(tp - p), up);
@t = p;
@r = cracktransform(0, 0, 1, {0,0,0}, matrix(r));   // 转回三轴旋转角（度）
```

SOP VEX 版本（Point Wrangle，每个点代表一个物体）：

```c
vector tp = point(1, "P", 0);       // 目标点
vector up = chv("up");
matrix3 r = maketransform(normalize(tp - @P), up);
p@orient = quaternion(r);
```

计算部分几乎相同，CHOP 版本里写的其实也是 VEX。文档里提到 CHOP 约束用到了 chop_constraints.h 里定义的 VEX 结构体，所以很多约束 CHOP 内部本身就是 VEX。真正的区别不在计算语言，而在数据模型。

|  | CHOP | SOP VEX |
| --- | --- | --- |
| 数据形式 | 9 条标量通道 tx…sz，旋转存成三轴旋转角 | 矩阵或四元数（@orient、4@transform），直接存储 |
| 旋转表示 | 每个样本都要在矩阵和三轴旋转角之间转换，可能出现 ±180° 跳变，常要接 Euler Rotation Filter | 四元数没有跳变问题 |
| 处理单位 | 一个物体一组通道，100 个物体就是 900 条通道 | 一个点一个物体，几万个实例也只是几万个点，自动并行 |
| 时间维度 | 一次算出整段时间的所有样本 | 每帧单独计算 |
| 后续时间处理 | 后面直接接 Lag、Spring、Filter，就能做"转头有惯性、有延迟"的效果 | 要做惯性必须用 Solver SOP |
| 目标来源 | 目标也必须先变成通道（Object CHOP、Constraint Get World Space 等） | 直接读几何点或 USD prim |
| 结果去向 | Export 到对象参数（/obj 层） | 写在几何属性或 USD 上，下游直接用 |
| 约束组合 | 可以用 Constraint Blend、Sequence 和其他约束混合，接入 /obj 的约束系统 | 自己写混合逻辑 |

CHOP 更合适的情况：驱动 /obj 层的相机、灯光或对象；需要在 look at 之后加时间效果，比如"相机转向目标时有缓冲和过冲"，接一个 Lag CHOP 就行；需要和其他 /obj 约束混合切换。VEX 更合适的情况：大量实例都要朝向目标，比如一群鸟、一片向日葵、一堆碎块；数据本来就在 SOP 或 USD 里；不需要时间域后处理。所以 Look At LOP 选择用 VEX 是合理的：它作用在 USD prim 上，可能同时约束很多对象，也不需要时间域滤波。CHOP 版本的价值主要在 /obj 体系里，以及需要接时间运算的时候。

## 四种替代模式

下面的列表基于 H22 文档里的 CHOP 节点，"替代"指在 SOP 层用 VEX（必要时配合内置 SOP 节点）实现同样的效果。CHOP 和 SOP 最大的区别是：CHOP 一次拿到整段时间的数据，SOP 每帧独立 cook。所以替代方式分四种。

| 模式 | 做法 | 适用 |
| --- | --- | --- |
| A 时间函数 | 直接用 @Time/@Frame 算，每帧独立求值 | 无状态的生成和运算：噪波、波形、数学 |
| B Clip 几何化 | 把整段通道存成几何：每个采样一个点，f@t 存时间，f@v 存值，再用 point() 访问前后样本 | 需要前后帧的运算：滤波、导数、积分、重采样 |
| C Solver SOP | 在 Solver SOP 里逐帧积累状态 | 有状态的运算：滞后、弹簧、计数、保持 |
| D 无替代 | VEX 做不了，或者做了也不划算 | 音频、外部设备、通信 |

模式 B 正好说明"channel 就是曲线"：把 clip 几何化之后，它就是一串按时间排好的点，前后样本就是曲线上的前后邻居，滤波、求导都变成了沿 u 的邻居运算。示例是 Box 滤波，替代 Filter CHOP：

```c
// wrangle_build_clip（Detail Wrangle，从参数采样生成 clip）
int start = chi("start"), end = chi("end");
for (int f = start; f <= end; f++) {
    float t = (f - 1) * @TimeInc;          // 帧号换算成秒
    int pt = addpoint(0, {0,0,0});
    setpointattrib(0, "t", pt, t);
    setpointattrib(0, "v", pt, chf("value", t));
}
```

原文这里用的是 HScript 表达式里的 FPS 全局变量做除法，VEX 里没有这个变量，这里改用 @TimeInc（每帧的时间步长，即 1/FPS）。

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

模式 C 示例是弹簧，替代 Spring CHOP，放在 Solver SOP 内部：

```c
// wrangle_spring（Solver 内部的 Point Wrangle）
vector target = point(1, "P", @ptnum);   // 第二输入接驱动动画
float k = chf("stiffness"), d = chf("damping");
v@vel += ((target - @P) * k - v@vel * d) * @TimeInc;
@P += v@vel * @TimeInc;
```

## 完整节点列表

生成器：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Constant | 常量通道 | A | 参数 + chf() |
| Channel | 由参数生成通道 | A | 参数 + chf()，参数可以 K 帧 |
| Noise | 不重复的噪波 | A | noise(@Time * freq)，减 0.5 后居中 |
| Wave | 重复波形 | A | sin()、frac() 做锯齿、step() 做方波 |
| Pulse | 规律脉冲 | A | frac(@Time * rate) < width |
| VEX Waveform | VEX 波形 | A | 本身就是 VEX 函数，直接写 |
| Oscillator | 生成声音 | D | 波形部分可用 A，音频输出无替代 |
| Beat | 手动敲节拍 | D | 可把节拍时间存成数组，再用 A 生成脉冲 |
| Spline | 手动编辑曲线 | A | 动画编辑器 K 帧，或 ramp 参数 + chramp() |
| Fan | 一个通道拆成多个开关 | A | int(v) == i 生成 one-hot |

数学与逻辑：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Math | 四则运算、组合 | A | 直接写 VEX |
| Function | 三角、对数、指数 | A | sin()、log()、exp() 等 |
| Vector | 向量运算 | A | dot()、cross()、normalize() |
| Logic | 二值逻辑 | A | &&、\|\|、比较运算 |
| Limit | 限幅、量化 | A | clamp()、rint(v / step) * step |
| Lookup | 用一个通道查表 | A/B | chramp()，或用数组索引 |
| Expression | 表达式改通道 | A | 直接写 VEX |
| Channel VOP | VOP 处理通道 | A/B | Attribute VOP |
| Channel Wrangle | VEX 处理通道 | — | 本身就是 VEX，可以直接迁移到 Attribute Wrangle |

时间运算：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Shift | 平移时间区间 | A/B | t - offset，或者索引偏移 |
| Delay | 延迟 | A/B | 同上；对已有几何动画用 Time Shift SOP |
| Time Shift | 在别的时间重新 cook | A | Time Shift SOP；参数用 chf("x", t) |
| Trim | 裁剪区间 | B | 删除区间外的点 |
| Extend | 区间外的取值方式 | A/B | 索引 clamp() 保持首尾，或 % 循环 |
| Cycle | 循环 | A/B | t % len；骨骼用 MotionClip Cycle SOP |
| Stretch | 拉伸区间 | A/B | t * scale，然后插值 |
| Resample | 重采样 | B | 按新时间做线性插值 |
| Warp | 用通道做时间变形 | B | 先算出 t' = warp(t)，再在 clip 里插值 |
| Dynamic Warp | 参照另一个 clip 对齐时间 | — | Dynamic Warp SOP（KineFX 已有） |
| Time Range | 多次 cook 转成区间 | B | 先缓存，再读成 clip |

滤波与分析：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Filter | 平滑或锐化 | B | 卷积窗口（见上例）；骨骼和点动画可用 Smooth Motion SOP |
| Slope | 导数 | B | (v[i+1] - v[i-1]) / (2 * dt) |
| Area | 积分 | B/C | 累加求和；或在 Solver 里逐帧累加 |
| Envelope | 邻域最大振幅 | B | 滑动窗口取 max(abs(v)) |
| Euler Rotation Filter | 修正三轴旋转角跳变 | B | 顺序扫描，相邻帧差超过 180° 时加减 360° |
| Count | 穿越阈值计数 | C | Solver 中检测上帧和本帧是否跨过阈值 |
| Hold | 采样并保持 | C | Solver 中按触发条件更新存储值 |
| Trigger | ADSR 包络 | A/B | 找出触发时间点，再用分段函数生成包络 |
| Spectrum | 频谱分析 | D | VEX 没有 FFT，手写可以但不划算 |

有状态与动力学：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Lag | 滞后和过冲 | C | Solver：lerp(@P, target, 1 - exp(-dt / tau)) |
| Spring | 弹簧振动 | C | 见上面的示例 |
| Jiggle | 抖动跟随 | C | 同 Spring，对平移通道 |
| Feedback | 读取上一帧状态 | C | Solver SOP 本身就是这个功能 |
| Dynamics | 读取 DOP 数据 | — | DOP Import SOP |

组合与混合：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Merge | 合并通道 | — | Merge SOP |
| Sequence | 首尾拼接 | B | 合并点序列，平移时间；骨骼用 MotionClip Sequence SOP |
| Copy | 沿时间复制 | B | 循环生成点 |
| Blend | 按权重混合多个输入 | A | lerp() 或加权求和 |
| Composite | 叠加 | A | 相加或 lerp() |
| Layer | 加权叠加多层动画 | A | 加权求和；APEX 有动画层 |
| Interpolate | 输入当作关键帧插值 | A | lerp()、smooth()，或 chramp() |
| BlendPose | 多维示例插值 | B | 手写径向基函数插值，比较复杂 |

通道管理：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Rename | 重命名 | — | Attribute Rename SOP |
| Reorder / Shuffle | 重排 | — | 属性操作或数组重排 |
| Delete | 删除通道 | — | Attribute Delete SOP |
| Attribute | 修改属性 | — | Attribute Wrangle |
| Null / Output / Subnetwork / Switch / Foreach | 网络结构 | — | 对应的 SOP 节点 |
| Stash | 缓存运动 | — | Stash SOP 或文件缓存 |
| Pose / Pose Difference | 存储姿势、求差 | B | 存成点或属性，invert(A) * B |

变换与约束：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Transform / TransformChain | 组合变换 | A | maketransform()、矩阵相乘 |
| Multiply / Invert / Identity | 矩阵运算 | A | *、invert()、ident() |
| Pretransform | 加入预变换 | A | oppretransform() |
| Constraint Get World Space | 取世界变换 | A | optransform()；LOP 用 usd_worldtransform() |
| Constraint Get Parent Space | 取父级变换 | A | opparenttransform() |
| Constraint Get Local Space | 取局部变换 | A | opparmtransform() |
| Constraint Object / Object Offset | 两物体相对关系 | A | B * invert(A) |
| Constraint Object Pretransform | 物体预变换 | A | oppretransform() |
| Constraint Lookat | 朝向目标 | A | lookat()，就是 Look At LOP 那段代码的做法 |
| Constraint Parent | 重新父子化 | A | 矩阵相乘 |
| Constraint Offset | 约束后加偏移 | A | 矩阵相乘 |
| Constraint Path | 沿路径 | A | primuv() 取位置，相邻 u 差分求切线 |
| Constraint Points | 绑到点上 | A | 加权平均点位置，用法线和 up 建坐标系 |
| Constraint Surface | 绑到曲面上 | A | primuv() 加 primduv() 建坐标系 |
| Constraint Blend / Simple Blend / Sequence | 混合多个约束 | A | 四元数 slerp() 加位置 lerp() |
| Constraint Transform | 变换约束结果 | A | 矩阵相乘 |
| Export Constraints / Export Transforms | 导出到对象约束网络 | — | SOP 层不需要，变换直接写在几何上 |

角色与骨骼：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| IKSolver / InverseKin / Handle | IK | — | KineFX 的 IK Chains SOP、Full Body IK，或 APEX 绑定 |
| ObjectChain | 对象链变换 | — | KineFX 骨骼本身就是点链 |
| Foot Plant | 检测脚步静止 | B | 速度长度低于阈值时标记 |
| Extract Locomotion | 提取根运动 | B | 从骨骼 clip 中分离根关节的平移 |
| Agent | 读取 agent clip | — | Agent 相关 SOP |
| FBX | 读取 FBX 动画 | — | FBX Animation Import SOP |
| Extract Bone Transforms / Extract Pose-Drivers / Stash Pose | 老式骨骼流程 | — | 已标记废弃，用 KineFX |

输入输出与导出：

| 节点 | 作用 | 替代 | 方法 |
| --- | --- | --- | --- |
| Fetch Parameters | 读参数 | A | chf() |
| Fetch Channels | 读别的 CHOP | — | 几何引用：point("op:...", ...) |
| Geometry | 从 SOP 读通道 | — | 本来就在 SOP 里，不需要 |
| Object | 物体相对关系 | A | optransform() 后矩阵运算 |
| Export | 导出到参数 | — | 参数里写 HScript point()/detail() 读回来，VEX 不能直接写参数 |
| File | 读通道或音频文件 | D | 音频无替代；通道数据可以转成几何文件 |
| ROP Channel Output | 输出通道文件 | — | ROP Geometry 输出几何 clip |
| Image | 图像像素转通道 | A | colormap() 采样，或 Copernicus 转几何 |
| Particle | 粒子驱动对象 | — | Copy to Points 或打包实例，不需要 CHOP |

音频、设备、通信（基本无替代）：

| 节点 | 作用 | 替代 |
| --- | --- | --- |
| Audio In / Band EQ / Parametric EQ / Pass Filter / Pitch | 音频输入和处理 | D |
| Acoustic / Spatial Audio | 空间音频 | D |
| Phoneme / Voice Split / Voice Sync | 语音和口型 | D |
| MIDI In / MIDI Out | MIDI | D |
| Gamepad / Keyboard / Mouse / Mouse 3D / Device Transform | 外部设备 | D |
| Pipe In / Pipe Out / Network | 进程间通信 | D（Python 可做） |
| Record / Gesture | 录制实时输入 | D |

## 总结

约 60% 的节点（生成、数学、变换、约束）可以用模式 A 直接替代，而且 VEX 写起来更直接。约 20%（滤波、导数、重采样、拼接）需要模式 B，先把通道几何化，比 CHOP 麻烦但可行；骨骼和点动画已经有 Smooth Motion、MotionClip 系列等现成 SOP。约 5%（滞后、弹簧、计数）需要模式 C 的 Solver SOP。剩下约 15%（音频、设备、通信）基本没有替代，这正是 CHOP 现在真正不可替代的领域。

另外，Export 到参数这件事 VEX 本身做不到，必须通过 HScript 表达式读几何。如果目标是驱动 /obj 层的相机或对象参数，CHOP 仍然最方便；在 SOP 和 LOP 流程里，变换直接写在几何或 USD 上，这个问题就不存在了。

> 原笔记：channel原理 时间信号/动画曲线的计算、channel的替代实现
