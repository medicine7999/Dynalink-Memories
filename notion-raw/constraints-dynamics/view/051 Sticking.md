<!-- notion-backup | exported 2026-12-22T21:58:00Z | id 1f03d285472680d29a44cc86e5a0e6ef -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f03d285472680d29a44cc86e5a0e6ef as of 2026-11-10T04:21:26.565Z:
<page url="https://app.notion.com/p/1f03d285472680d29a44cc86e5a0e6ef">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1f03d285472680d29a44cc86e5a0e6ef","主题分组":"POP与粒子","分类":"粒子","名称":"Sticking","求解器":"POP","约束层级":"速度"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
把粒子 重新吸附 到记录在 @pospath/@posprim/@posuv 的那块几何面上，并同步它的速度。

```c
string oppath = s@pospath;                    // ① 目标几何的路径

@P = primuv(oppath, "P", i@posprim, v@posuv); // ② 在几何本地空间取位置 P(u,v)
@P = ptransform(oppath, "space:current", @P); // ③ 把 P 转成当前（POP/World）空间

@v = primuv(oppath, "v", i@posprim, v@posuv); // ④ 在几何本地空间取插值后的速度 v
// ↓ 建议再加一步，把速度从几何空间转成当前空间
@v = vtransform(oppath, "space:current", @v); // ⑤ 纯向量需用 vtransform（不含平移）

```

### 关键点说明

1. <b>primuv()</b>
   - 参数顺序：<code>(geometry, attrib, primnum, uv)</code>
   - 对 polygon/tri-strip 面，会把 <code>(u,v)</code> 做三角重心插值；对 NURBS/sds 则按曲面公式。
   - 返回值在 <i>几何本地空间</i>。
2. <b>ptransform / vtransform</b>
   - <code>ptransform()</code> 处理 <b>点坐标</b>：包括旋转、缩放、平移、父级层级（<code>space:current</code> → 当前 DOP/OBJ 空间）。
   - <code>vtransform()</code> 处理 <b>向量</b>：只应用旋转/缩放（不加平移）。
   - 如果几何体有动画（位移旋转）、或者粒子所处 DOP/OBJ 有不同父子层级，<b>必须</b>做这一步，否则位置/速度会错位。
3. <b>漏掉 vtransform 的隐患</b>
   - 如果目标网格刚好和世界坐标系对齐，直接赋值看不出问题；
   - 一旦网格有缩放、旋转、层级嵌套，未转换的 <code>@v</code> 会在错误的空间里，导致下游求解（摩擦、阻尼、后续碰撞）出现“滑”或“穿”现象。
4. <b>防御式编程（可选）</b>
   <p>
   在正式使用时，最好先判断 <code>s@pospath != "" && i@posprim >= 0</code>，避免刚释放或数据无效时访问非法几何。
   </p>

```c
if (s@pospath != "" && i@posprim >= 0)
{
    // ...上述代码...
}

```

这样写既清晰又安全，也方便以后在同一 Wrangle 里扩展 “脱离曲面” 的逻辑。
</content>
</page>
