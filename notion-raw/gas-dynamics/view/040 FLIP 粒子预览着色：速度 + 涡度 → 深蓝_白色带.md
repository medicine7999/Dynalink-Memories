<!-- notion-backup | exported 2026-12-23T11:36:20Z | id 41b3d285472681c89bfde487e220af16 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/41b3d285472681c89bfde487e220af16 as of 2026-11-17T17:10:54.389Z:
<page url="https://app.notion.com/p/41b3d285472681c89bfde487e220af16" icon="🎨">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Flip Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"date:日期:start":"2026-11-18","url":"https://app.notion.com/p/41b3d285472681c89bfde487e220af16","主题":"泡沫与着色","分类":"渲染·Look·观察","名称":"FLIP 粒子预览着色：速度 + 涡度 → 深蓝/白色带","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"emoji","emoji":"🎨"}</iconMetadata>
<content>
## 用途

拍屏 / 视口预览 FLIP 粒子时，用一条色带把粒子按"有多激烈"着色：平静的水体是深蓝，激烈的地方（白水、翻滚、飞溅）渐变成白色。这样一眼就能把白水和水体分开，比默认的浅蓝单色好判断形态。

只是预览着色（写 Cd），不参与模拟，也不代替正式的 whitewater。

## 来源

参考工程 beachz：<code>beach__fx_v005_beach.hip</code> 里的 <code>/obj/flattank_fluid/fluid_prev</code>（Attribute VOP，输出 Cd）。<code>fluid_prev1</code> 是同一套设置，接在 object\_merge 后面。

## 做法

输入值 = 速度项 + 涡度项，相加后 clamp 到 0–1，再查一条颜色色带：

- 速度项：<code>fit(length(v), srcmin, srcmax, 0, 1)</code>，参考里 0.05 → 5 m/s
- 涡度项：<code>fit(vorticity, srcmin2, srcmax2, 0, 1)</code>，参考里 2 → 50
- 两项各有一个开关（Speed OFF-ON / Vorticity OFF-ON），关掉的那项用常数 0 代替
- 两项相加 → clamp(0, 1) → 色带 → Cd

## 色带数值（插值 Monotone Cubic）

| 位置 | R | G | B | 颜色 |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0.08 | 0.2 | 深蓝（平静水体） |
| 0.5 | 0.2 | 0.5 | 0.5 | 青灰（过渡） |
| 1 | 1 | 1 | 1 | 白（激烈 / 白水） |

Monotone Cubic 插值不会过冲，颜色不会超出端点，过渡也比 Linear 柔和。

## 等价 VEX（Point Wrangle）

```c
// 预览着色：速度 + 涡度 → 色带
float s = chi("use_speed") ? fit(length(v@v), chf("speed_min"), chf("speed_max"), 0, 1) : 0;
float w = chi("use_vort")  ? fit(f@vorticity, chf("vort_min"), chf("vort_max"), 0, 1) : 0;
@Cd = chramp("color", clamp(s + w, 0, 1));   // color 设成上表的三个点，Monotone Cubic
```

注意 vorticity 在参考里是标量（bind 的 float），如果缓存里是向量，要先取长度。

## 用到别的镜头时要改范围

参考是浅滩海浪，水速普遍很低，5 m/s 就已经映射到白。范围必须按自己镜头的速度分布重定，否则整片发白：

- 先统计缓存里速度和涡度的分位数（比如 50% / 95%），让"平静水体"落在 0 附近、"真正的白水"落在 1 附近。
- 瀑布（stone\_gate）：崖口出水就有约 5 m/s，下落到 15–20 m/s。速度项可以先试 8 → 25，涡度项按实测再定；只靠速度的话整条下落段都会偏白，涡度项才能把翻滚和光滑段分开。
- 缓存里没有 vorticity 属性时：在 SOP 里用 VDB from Particles 把 v 转成速度场 → VDB Analysis（Curl）→ 取长度 → Volume Sample 回到粒子。

## 小结

这一招的核心是"两项相加再 clamp"：速度快 或 旋转强，任意一项够大就变白；两项都弱才是深蓝。数值范围是跟镜头走的，色带三个点可以直接照抄。
</content>
</page>
