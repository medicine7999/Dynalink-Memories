<!-- notion-backup | exported 2026-12-23T06:40:47Z | id 1ff3d285472680fc9769ca9729322c4d -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1ff3d285472680fc9769ca9729322c4d as of 2026-10-23T09:44:57.381Z:
<page url="https://app.notion.com/p/1ff3d285472680fc9769ca9729322c4d">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1ff3d285472680fc9769ca9729322c4d","分类":"边界与碰撞约束","名称":"Gas Collision Detect","状态":"空间离散化与插值"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
### 输入数据

<ul>
<li>
粒子的当前位置<code>P</code> 
</li>
<li>
碰撞几何体 <code>collisionfield</code> （SDF场）  
</li>
<li>
可选 <code>v</code> 用于预测运动
</li>
</ul>

### 查询 SDF 值

对每个粒子，在 SDF 场中插值得到其当前位置的 有符号距离值 $d $。

- 若 $d < 0 $，表示该点已穿透几何体内部。
- 若 $d \geq 0 $，表示未发生碰撞。

### 法线计算

通过计算 SDF 场的梯度（Gradient） 获取碰撞法线方向，梯度方向指向几何体外侧，单位化后即为法线方向 <code>hitnml</code>

$$
  \mathbf{n} = \nabla \text{SDF} = \left( \frac{\partial d}{\partial x}, \frac{\partial d}{\partial y}, \frac{\partial d}{\partial z} \right)   
$$

### 碰撞点修正(这一步不在gas collision detect内完成)

若发生穿透 $d < 0$，将点沿法线方向推出至表面，修正后的位置即为碰撞点 <code>hitpos</code>

$$
\mathbf{P}_{\text{corrected}} = \mathbf{P} - d \cdot \mathbf{n}
$$

<p>
<b>       记录碰撞时的详细信息到粒子属性</b>

- <code>hitnum</code>：穿透发生的次数0或1
- <code>hitpos</code>：修正后的碰撞点位置
- <code>hitnml</code>：碰撞法线方向
- <code>hituv</code>：碰撞表面的 UV 坐标（可选）
- <b>位置（Pos）</b>、<b>法线（Normal）</b>、<b>速度（Velocity）</b>
- <b>时间（Time）</b>、<b>路径（Path）</b>、<b>图元ID（Prim）</b>、<b>UV坐标（UV）</b>

<b>速度处理</b>

若启用 <code>Velocity Based Collision</code>，节点会结合速度场预测下一时间步的位置，避免未来穿透。
</p>

<p />
</content>
</page>
