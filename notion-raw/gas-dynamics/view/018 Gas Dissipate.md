<!-- notion-backup | exported 2026-12-23T11:35:09Z | id 3533d2854726809e9013d2228b9b9220 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/3533d2854726809e9013d2228b9b9220 as of 2026-10-22T14:33:09.434Z:
<page url="https://app.notion.com/p/3533d2854726809e9013d2228b9b9220" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/3533d2854726809e9013d2228b9b9220","分类":"燃烧与发射源","名称":"Gas Dissipate","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
<image source="../assets/3533d2854726809e9013d2228b9b9220/屏幕截图_2026-07-26_055736.png" />

<image source="../assets/3533d2854726809e9013d2228b9b9220/image.png" />

<b>Gas Dissipate 是数值衰减（Wrangle）与平滑（Gas Blur）组合。</b>

<b> </b><b><code>gasblur</code></b>： Gas Blur充当“低通滤波器”，在物质被强行削减时抹平边缘的锐利突变，让烟雾的消散边缘显得柔和自然。

<b> </b><b><code>gasfieldwrangle</code></b>：对体素进行纯粹的标量计算。

通过时间步长 <code>timestep = @TimeInc</code> 和消散率 <code>rate</code> 来强行修改体素的值（<code>f@vol</code>）。

<b>1. Mode 0: Evaporation Rate (蒸发率/指数衰减)</b>

- <b>代码</b>：<code>decay = pow(1-(rate * control), timestep); f@vol *= decay;</code>
- <b>解析</b>：这正是我们上一轮提到的标准“逐元素标量乘法衰减”。它计算的是一个与时间步长（\$\\Delta t\$）挂钩的指数。当前体素值直接乘以这个小于 1 的衰减系数，强行按百分比蒸发物质。

<b>2. Mode 1: Subtraction Rate (</b>线性衰减<b>)</b>

- <b>代码</b>：<code>decay = rate * control * timestep; f@vol -= decay;</code>
- <b>解析</b>：每秒强行扣除一个固定的绝对数值（线性衰减）。

<b>3. Mode 2: Lifespan (生命周期)</b>

- <b>代码</b>：<code>decay = min(f@vol, rate * control * timestep); f@vol -= decay;</code>
- <b>解析</b>：同样是线性减法，但它加入了一个 <code>min()</code> 限制，确保扣除的量不会超过当前体素拥有的量，防止数值变成负数引发严重的图形学 Bug（比如出现“负密度的黑洞”）。

<b>4. Mode 3: Half-Life (半衰期)</b>

- <b>代码</b>：<code>decay = pow(0.5, timestep / (rate * control)); f@vol *= decay;</code>
- <b>解析</b>：这是一种基于物理化学半衰期概念的指数衰减，底数为 0.5。时间每经过一个设定的半衰期周期，体素的总量就精准减半。

### 钳制

- <b>边界条件</b>：代码结尾处的 <code>#if ch('dominlimit')</code> 和 <code>#if ch('domaxlimit')</code> 逻辑，使用 <code>max()</code> 和 <code>min()</code> 函数对衰减后的数值进行了严格钳制（Clamp），确保消散运算不会突破设定的物理极值下限或上限。

<p />
</content>
</page>
