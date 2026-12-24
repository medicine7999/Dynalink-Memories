<!-- notion-backup | exported 2026-12-22T21:52:30Z | id 1ff3d285472680359615f7d11dab7755 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1ff3d285472680359615f7d11dab7755 as of 2026-11-10T04:21:26.388Z:
<page url="https://app.notion.com/p/1ff3d285472680359615f7d11dab7755">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1ff3d285472680359615f7d11dab7755","主题分组":"POP与粒子","分类":"粒子","名称":"POP Spin（角速度）","求解器":"POP","约束层级":"无约束"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
<image source="../assets/1ff3d285472680359615f7d11dab7755/image.png" />

1. 创建四元数并设置 orientation；
2. 计算当前方向与设定的 <code>localaxis</code> 之间的旋转方向；
3. 将角速度大小乘以旋转方向向量，生成角速度 <code>w</code>；
4. 输出 <code>w</code> 驱动几何体自转运动。

### <b>1.</b><code>input</code>

- <code>axis</code>：旋转轴向量（局部空间）
- <code>spinspeed</code>：自转速度（角速度标量）
- <code>localaxis</code>：局部坐标轴，用于判断当前旋转轴与局部方向之间的关系

### 2. <code>snippet1</code>

```c++
float spinspeed = chf("spinspeed");
vector axis = normalize(chv("axis"));
vector4 quat = quaternion(radians(spinspeed), axis);
@orient = qmultiply(quat, @orient);
```

创建一个围绕给定 axis 的角速度 quaternion，并与原 orientation 相乘，更新 @orient。

### 3. <code>snippet2</code>

```c++
export vector4 @orient = {0, 0, 0, 1};
```

确保 @orient 属性存在并初始化为单位四元数。

### <b>4. </b><b><code>qrotate1</code></b>

利用四元数 @orient 旋转一个方向向量（通常是局部 z 轴 \{0,0,1\}），得到当前方向。

### <b>5. </b><b><code>twoway1</code></b><b>、</b><b><code>normalize1</code></b>

比较旋转后的方向与用户输入的 localaxis 参数之间的夹角方向，用于产生一个归一化后的旋转方向。

### <b>6. </b><b><code>bind2</code></b>

从 geometry 中绑定当前的 w 值（角速度）。

### <b>7. </b><b><code>length1</code></b><b> + </b><b><code>radtodeg1</code></b>

计算角速度 w 的长度，并转换成角度单位。

### <b>8. </b><b><code>multiply1</code></b>

用旋转方向（向量）乘以角速度大小（标量），得到实际的角速度向量。

### <b>9. </b><b><code>bind1</code></b>

将最终结果写入 w，这个向量将作为输出。
</content>
</page>
