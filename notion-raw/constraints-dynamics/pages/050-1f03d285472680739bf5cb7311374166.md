<!-- notion-backup | exported 2026-12-22T21:57:00Z | id 1f03d285472680739bf5cb7311374166 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1f03d285472680739bf5cb7311374166 as of 2026-11-10T04:21:26.569Z:
<page url="https://app.notion.com/p/1f03d285472680739bf5cb7311374166">
<ancestor-path>
<parent-data-source url="collection://1e53d285-4726-804f-8b72-000b28d55378" name="Constraints Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/1e53d2854726807a8931c92926ce8910" title=""/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/1f03d285472680739bf5cb7311374166","主题分组":"POP与粒子","分类":"粒子","名称":"Reap Particle","求解器":"POP"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
```c
if (@life.x > @life.y) i@dead = 1;
```

<table>
<tr>
<td>
行号
</td>
<td>
作用
</td>
<td>
细节
</td>
</tr>
<tr>
<td>
<code>int @dead = 0;</code>
</td>
<td>
给每个粒子新增整型属性 <b>dead</b>，默认 0=存活
</td>
<td>
POP Solver 在每个子步末尾会检查 <code>i@dead</code>，为 1 的粒子会被立即删除（等价于 Pop Kill）。
</td>
</tr>
<tr>
<td>
<code>@age += @Timeinc;</code>
</td>
<td>
手动累加年龄
</td>
<td>
<code>@age</code> 是 POP 自带的浮点属性；<code>@Timeinc</code> 是当前子步的真实时间步长（秒）。如果你已经让 POP Solver <b>自动更新 Age</b>（默认开启），这行会让 Age 递增两次；通常只在自建 Solver、或禁用了自动 Age 增长时才需要。
</td>
</tr>
<tr>
<td>
<code>if (@age > @life)</code>
</td>
<td>
检测是否超过寿命
</td>
<td>
<code>@life</code> 通常是粒子在出生时被设置的总寿命（秒）。
</td>
</tr>
<tr>
<td>
<code>{ @dead = 1; }</code>
</td>
<td>
标记为死亡
</td>
<td>
一旦设成 1，粒子会在本子步末尾被移除，不再参与后续求解。
</td>
</tr>
</table>
</content>
</page>
