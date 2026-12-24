<!-- notion-backup | exported 2026-12-23T06:40:28Z | id 21b3d285472680d2be73d75409fd35b6 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/21b3d285472680d2be73d75409fd35b6 as of 2026-01-12T18:49:01.411Z:
<page url="https://app.notion.com/p/21b3d285472680d2be73d75409fd35b6" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/21b3d285472680d2be73d75409fd35b6","分类":"ocean layer","名称":"Displacement&Velocity","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
位移场（Displacement）与速度场（Velocity）互为时间上的微分与积分，分别描述描述速度在时间上的累积效应，和位置变化的瞬时速率。

<h3>
1\. 微分：从位移到速度 
</h3>

速度被定义为位移对时间的变化率。它描述了物体位置变化的快慢和方向。

核心公式:

$\boxed{V(x,t) = \frac{\partial D(x,t)}{\partial t}}$

- <b>从公式看：</b>
  - 位移场 $D(x,t)$ 是由一系列正弦函数$\sin(k \cdot x - \omega_k t + \phi_k)$ 叠加而成。
  - 对其进行时间 $t$ 的偏导数，根据链式法则，sin 变为 cos，并且时间项的系数 $ωk $被提出，从而得到了速度场 $V(x,t)$ 的表达式。

<table>
<colgroup>
<col />
<col width="411" />
</colgroup>
<tr>
<td>
<b>位移场 (Displacement)</b>
</td>
<td>
$D(x,t) = \sum_k A_k \sin(k \cdot x - \omega_k t + \phi_k)$
</td>
</tr>
<tr>
<td>
<b>速度场 (Velocity)</b>
</td>
<td>
$V(x,t) = \frac{\partial D}{\partial t} = \sum_k A_k \omega_k \cos(k \cdot x - \omega_k t + \phi_k)$
</td>
</tr>
</table>

<h3>
2\. 积分：从速度到位移 
</h3>

反之，位移可以看作是速度在时间上的积分。如果你知道一个质点在一段时间内如何运动（速度），你就可以计算出它的位置变化（位移）。

核心公式:

$\boxed{D(x,t) = \int V(x,t)dt}$

- <b>从概念理解：</b>
  - 如果我们将速度场 $V(x,t) $中的 cos 函数对时间 t 进行积分，就会得到 sin 函数。
  - 这完美地将我们带回了位移场$ D(x,t) $的形式，验证了两者互为时间积分/微分的关系。

<p />
</content>
</page>
