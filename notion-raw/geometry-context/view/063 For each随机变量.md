<!-- notion-backup | exported 2026-12-23T06:40:16Z | id 1e43d285472680499bf8ef02635ec4a6 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e43d285472680499bf8ef02635ec4a6 as of 2025-08-06T06:33:11.163Z:
<page url="https://app.notion.com/p/1e43d285472680499bf8ef02635ec4a6">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-80a5-8740-000b0d79c9ad" name="Geometry Context"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680969a6ec816ec7c813d" title=""/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e43d285472680499bf8ef02635ec4a6","分类":"原理","名称":"For each随机变量","来源":"","状态":"Geometry"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Attribute Wrangle 时，循环迭代次数可以用

```c++
int iter = detail(1, "iteration");//获取循环次数（Iteration）
```

其中 Wrangle 的第二个输入接入的是“Metadata”节点，它会在 detail 上写入每次的 <code>iteration</code>。

循环次数 <code>iter</code> 和 <code>@ptnum</code> 相加作为 <code>rand()</code> 的种子，这样每次迭代对同一个点都会产生不同的随机值。

```c++
// 在 Attribute Wrangle (VEX) 里：

// 1. 读出循环次数
int iter = detail(1, "iteration");

// 2. 用 ptnum + iter 构造随机种子
float seed = float(@ptnum) * 123.456 + float(iter) * 789.0;

// 3. 生成随机值
float r = rand(seed);

// 4. 用随机值驱动你想要的属性
@pscale = fit(r, 0, 1, 0.1, 0.5);
@Cd    = {r, 1-r, sin(r*3.1415)};

```
</content>
</page>
