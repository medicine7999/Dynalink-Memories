<!-- notion-backup | exported 2026-12-23T06:43:34Z | id 1e53d285472681a8817ff7970f010c4b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472681a8817ff7970f010c4b as of 2026-10-28T05:57:02.844Z:
<page url="https://app.notion.com/p/1e53d285472681a8817ff7970f010c4b" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472681a8817ff7970f010c4b","分类":"速度与力场","名称":"Gas External Force","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
外力项 Force 对应的微解算器

Gas External Forces DOP 的核心作用是：将 DOP 网络中已存在的各种 Force 数据（如 Gravity）积分到 Velocity 字段或粒子速度上，从而把"外力"写入流体或粒子动力学方程。这一过程将现有 Force 数据转化为 Velocity/v 的增量。

在 Pyro、Smoke、FLIP 等 Solver 中，Gas External Forces 会插入 Pre-Solve 链。你只需将 Force DOP 连接进系统，或在 Pre-Solve 接口中编写 VEX 力场表达式即可。

## Forces 端口与散度

Forces 端口里的微解算器（Gravity、Buoyancy、Disturb、Shredding、Turbulence 等）做的事情都一样：把加速度乘上 $\Delta t$ 直接叠加到速度场上，$\mathbf{u} \leftarrow \mathbf{u} + \Delta t\,\mathbf{f}$。这一步不管散度，叠加后的速度场一般会局部膨胀或压缩。

所以 Forces 端口之后统一交给压力投影（<mention url="https://app.notion.com/p/1e53d285472681eda5e5e38380a56b4b">Gas Project Non Divergent</mention>）去散度。投影保证的是<b>不可压缩</b>（体积守恒），并不守恒能量：它把速度场里有散度的那部分去掉，动能只会减少。

### 哪些力会带来散度

| 力 | 散度 | 原因 |
| --- | --- | --- |
| Gravity（全局常量） | 0 | 常向量场的偏导数全为零：$\nabla\cdot\mathbf{g} = 0$。所有东西以同样的加速度下落，不挤压也不拉伸 |
| Gas Disturb | 一般不为 0 | 按 Block Size 分块生成随机方向的扰动，块与块之间速度不连续；再乘 mask / control 场还会多出 $\mathbf{v}\cdot\nabla W$ 项 |
| Gas Shredding | 不为 0 | 依据标量场梯度施加方向性的不对称力，本意就是在边缘制造差值 |
| density\_gravity（自定义 Gas Field Wrangle） | $\mathbf{g}\cdot\nabla\rho$ | 加速度乘了局部密度，密度梯度大的边缘（如浓烟底部）散度最大 |

### 遮罩为什么会弄出散度

标量场 $W$（mask、control field、density 阈值）乘一个向量场 $\mathbf{v}$：

$$
\nabla\cdot(W\mathbf{v}) = W\,\nabla\cdot\mathbf{v} + \mathbf{v}\cdot\nabla W
$$

即使 $\mathbf{v}$ 本身无散度，只要 $W$ 有梯度（比如烟雾边缘），就会多出 $\mathbf{v}\cdot\nabla W$ 这一项；在 $W$ 均匀的内部则没有。

### 总结

1. 全局常量力不产生散度。
2. 用了空间遮罩、基于梯度的力、或与密度耦合的力，就会在速度场里引入散度。
3. 实际制作中几乎一定会用遮罩和局部控制，所以接入 Forces 端口的东西最后都要经过压力投影。
</content>
</page>
