<!-- notion-backup | exported 2026-12-23T06:43:52Z | id 1ee3d285472680628505f636ffa1a2de -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de as of 2026-09-02T03:08:25.280Z:
<page url="https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2243d285-4726-8082-93f4-007a10b9b989">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1ee3d285472680628505f636ffa1a2de","分类":"Solver Pipeline（主流程）","名称":"Mass/Density","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2243d285-4726-8082-93f4-007a10b9b989","name":"gas","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/69c9a75c-4f3b-4710-9011-ac8b2e718948/gas.svg"}}</iconMetadata>
<content>
遵守 $m = ρ V$

- mass：只要是“点／刚体／弹簧”的离散力学系统（RBD、POP、Vellum、FEM），最终都需要 <code>mass</code>。
- density：凡是“占体积或面积”的场（烟火体积、液体体素、材料属性）都以 <code>density</code> 存储，不过往往在进入求解器前就被乘以单元体积转成 mass。
- houdini的物体默认是density均匀的，这样根据density计算的质心默认就是重心
- rbd object默认density值为1000，这也是水的密度，flip object也是1000，水和刚体交互的情况下，rbd object的密度为500的时候,rbd物体会浮起。 刚体碰撞刚体的情况下，刚体的密度会乘以体积算出质量，再加上速度计算出力

<table>
<tr>
<td>
解算器
</td>
<td>
求解对象
</td>
<td>
<b>mass</b> 概念
</td>
<td>
<b>density</b> 概念
</td>
</tr>
<tr>
<td>
<b>刚体 & 粒子类</b>（RBD Bullet、POP、Vellum、Grain、FLIP ）
</td>
<td>
离散点或刚体
</td>
<td>
<b>必须</b>有 <code>mass</code> 点属性或参数；加速度=force / mass
</td>
<td>
<i>可选</i> <code>density</code>，多用来在前置节点里计算 mass
</td>
</tr>
<tr>
<td>
<b>体积/烟火类</b>（Pyro、Smoke、Gas 微解算器）
</td>
<td>
稠密或稀疏体素场
</td>
<td>
求解过程内部会把 ρ ΔV 当作小块质量，但<b>无显式 mass 属性</b>
</td>
<td>
<b>核心字段</b> <code>density</code>（可视烟量 & 质量密度）
</td>
</tr>
</table>

<p />
</content>
</page>
