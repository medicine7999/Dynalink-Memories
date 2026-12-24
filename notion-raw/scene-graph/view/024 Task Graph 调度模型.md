<!-- notion-backup | exported 2026-12-23T01:38:33Z | id 20d3d2854726806ea8c3f7c8218d3e6f -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/20d3d2854726806ea8c3f7c8218d3e6f as of 2026-11-03T17:38:47.035Z:
<page url="https://app.notion.com/p/20d3d2854726806ea8c3f7c8218d3e6f" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/40d3d285-4726-815b-a9a3-007a282c5220">
<ancestor-path>
<parent-data-source url="collection://1dd3d285-4726-805b-977c-000b3a7c78e6" name="Scene Graph"/>
<ancestor-2-database url="https://app.notion.com/p/1dd3d285472680b0ae50caafd4a64215" title=""/>
</ancestor-path>
<properties>
{"Status":"Task","date:日期:is_datetime":0,"url":"https://app.notion.com/p/20d3d2854726806ea8c3f7c8218d3e6f","名称":"Task Graph 调度模型","网址":"","问题 2":["选项 1"]}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"40d3d285-4726-815b-a9a3-007a282c5220","name":"image","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/43ee5d9d-d5fc-4078-98e3-38be700ddfab/image.png"}}</iconMetadata>
<content>
Schedule 和 Graph 解耦。

任务图描述了任务的先后顺序，也就是dependency，调度器是接近资源管理层面的概念了，调度器决定在哪里运行、同时跑几个，所以换调度器或改 slot 数，图都不用变。

只有开 All Frames in One Batch 或 Cook Frames as Single Work Item 时，才是一个 work item 描述 240 帧。ROP Fetch 默认是 240 个独立的 item，而且 batch 下面还带 240 个子项。

Task Graph 把一件大工作拆成带依赖的小任务，能并行的就并行，并记住每个任务的结果。

它的骨架很像 MapReduce：Processor 扇出相当于 map，Partition 扇入相当于 reduce 前的分组。但有三点不同：图可以是任意 DAG，不限于一轮 map 加一轮 reduce；图可以边运行边生长；任务和结果会保留下来，所以能跳过已完成的部分。

```txt
generate(节点, 上游 items)   → 新 items + 依赖边
partition(一组 items)        → 一个分区 item，依赖全组
ready(item)                  = 所有依赖都已完成
schedule(ready items, slots) → 派给调度器
cook(item)                   → 输出文件 + 属性
```

## 总览：调度图

<embed source="../assets/20d3d2854726806ea8c3f7c8218d3e6f/pdg_scheduler.html" />

图的左边是 TOP 节点，也就是生成任务的规则；右边是展开后的 work item，才是真正被调度的东西。这个“2 个 wedge、4 帧”的结构，和 Houdini 里实测的扇出扇入形状一致。节点名取自官方的渲染拼图示例，每个任务的耗时是演示值。

运行时可以盯着三件事看。第一，圆点变成 ready 只取决于依赖，和节点顺序无关，所以 w0 和 w1 的同帧任务可以同时跑。第二，把 slot 数从 2 改成 4，图本身一条线都不变，只是完成得更快：这组演示耗时下，1、2、4 个 slot 分别用 32、17、10 步。这就是 schedule 和 graph 解耦。第三，方块是 Partition，它不占 slot，只负责等待和汇合，所以 f2 的分区不用等 f1 的分区。

## 1. 生成：规则展开成任务

PDG 分两层。TOP 节点是生成任务的规则，work item 和依赖边是规则展开出来的任务图。Work item 带属性、状态和输出文件；属性沿父子关系向下传，用 <code>@attr</code> 驱动参数。

Generate When 决定图何时展开：

- All Upstream Items are Generated：cook 前图就完整，能预估工作量。
- All Upstream Items are Cooked / Each Upstream Item is Cooked：要等上游结果才知道生成多少，图边跑边长。
- Automatic：由节点自动判断，一般用它。

## 2. 依赖：谁必须等谁

依赖只来自图的结构：子 item 依赖父 item，分区依赖成员，Feedback 的后一轮依赖前一轮。同一节点的 item 之间默认没有依赖，所以并行是默认行为。PDG 不解析 DOP，也不会根据读写路径推断依赖。

## 3. 汇聚：Partition

分区是一种特殊的 work item，自己不做计算，只做两件事：等组内全部完成，把组内结果合到一起交给下游。

实测：2 个 wedge × 4 帧 = 8 个 item，接 Partition by Frame 得到 4 个分区，每个分区依赖同一帧的两个 wedge。下游每个 item 只依赖一个分区，最后的 Wait for All 只有 1 个分区，依赖前面全部 4 个。

第 2 帧的分区不依赖第 1 帧的分区。分区只保证组内完成，不建立组与组之间的顺序，所以它表达不了模拟的帧间依赖。

- 按什么分组：Wait for All 把全部分进一组，其余按属性、帧、索引、范围、表达式、节点、空间等分组。
- 何时分组：Partition When 选 Input Items are Generated 时提前分好；分组依据要看 cook 结果时选 Input Items are Cooked。
- 防止混组：Split by Attribute 先按属性切开再分区，值不同的 item 绝不进同一组，比如用 <code>wedgeindex</code> 隔开多个 wedge。
- 属性合并：属性值默认取排序后第一个 item 的，要收集全部值用 Merge Operations，比如 Append to Array。输出文件默认全部并入。
- 展开：Work Item Expand 可以把分区展开回原来的 item。

## 4. 调度：ready 的 item 派给谁

```txt
while 还有未完成的 item:
    挑出依赖已满足的 item
    有空闲 slot 就派发
    item 完成后更新状态，下游变成 ready
```

调度器不关心 item 怎么生成。Local、HQueue、Deadline、Tractor 可以互换，任务图不用改，这就是 schedule 和 graph 解耦。

并行分两层：slots 决定同时跑几个 item，一个 item 内部还可以再用多线程。内部多线程的任务要加大 Slots Per Work Item，否则会超额占用 CPU。

## 5. Cook：item 在哪里运行

- In-Process：在当前 Houdini 会话里运行，能读会话数据，不能改场景。
- Out-of-Process：调度器起新进程，有启动开销，只拿到保存下来的属性数据。ROP Fetch 走这条路，用 <code>rop.py</code> 启动 hython 加载 hip 再运行。
- Service：复用常驻进程，省掉启动开销。

## 6. 帧：连续模拟怎么放进这个模型

Work item 不存帧列表，只存范围。Frame 只是一个属性，由节点生成 item 时写入，不是调度器赋值。真正决定 item 算哪一段的是 <code>real_start</code> 和 <code>real_end</code>。<code>range</code> 记的是节点的整段范围，分批后仍是 1, 240, 1，不能用它判断这一批算哪几帧。

以 1 到 240 帧为例：

| 设置 | work item 结构 | 作业数 | 适合 |
| --- | --- | --- | --- |
| 默认逐帧 | 240 个互不依赖的 item，每个 <code>real_start</code> = <code>real_end</code> = 本帧 | 240 | 渲染等帧间无关的任务 |
| Frames per Batch = 5 | 48 个 batch，各含 5 个子项，batch 之间无依赖 | 48 | 单帧很快的 ROP，省加载 hip 的开销 |
| All Frames in One Batch | 1 个 batch，含 240 个子项，范围 1 到 240 | 1 | 模拟 |
| Cook Frames as Single Work Item | 1 个普通 item，范围 1 到 240，挂 240 个期望文件 | 1 | Alembic、FBX、USD 这类单文件多帧输出 |

Batch 和 Single Work Item 都是一个进程跑完，区别在于 batch 保留了逐帧子项，是“一个进程运行，逐帧记账”，所以能部分恢复。

PDG 不知道第 2 帧依赖第 1 帧，逐帧模式下 item 的依赖是空的。结果不会错：实测每个新进程都从头解算，6 帧计数模拟在逐帧、2 帧一批、全部一批三种方式下数值都正确。代价是第 n 帧要把 1 到 n 全算一遍，240 帧总共要算 28920 帧。分批同理，第二批的新进程同样要从第 1 帧算起。所以模拟用 All Frames in One Batch。

Evaluate Using 选 Frame Range 时用 TOP 上的范围，选 ROP Node Configuration 时用 ROP 自己的范围。模拟要跨多个节点串行时用 Feedback 块。

## 7. 恢复：靠文件

```txt
cook 前: 检查 item 的期望输出文件
    存在 → 标记已完成，不调度
    缺失 → 调度运行
```

PDG 只看路径是否存在，不校验文件内容。路径要用 <code>@attribute</code> 这种引用，PDG 才能提前算出文件名，中断后才能恢复。

- Automatic：有文件就跳过，没有就 cook，上游写了新文件则缓存失效。
- Automatic (Ignore Upstream)：只看自己的文件。
- Read Files：有文件就跳过，缺失就算失败。
- Write Files：总是 cook。

Batch 还有 Resume Partially Cached Batches：

```txt
resume(batch):
    k = 第一个缺失文件的子项
    子项 0..k-1 直接报告为已缓存
    ROP 从第 k 项的帧开始运行到批尾
```

6 帧 batch 实测：

| Resume | 文件情况 | 结果 |
| --- | --- | --- |
| 关或开 | 全都存在 | 不调度，直接完成 |
| 关 | 丢 4–6 | 1–6 全部重写 |
| 开 | 丢 4–6 | 保留 1–3，重写 4–6 |
| 开 | 只丢 3 | 保留 1–2，重写 3–6 |
| 开 | 只丢 1 | 1–6 全部重写 |

Resume 找的是第一个缺口，缺口之后的帧即使存在也会重写。没有 sim cache 时，它只省写文件，不省解算：实测新进程从第 4 帧开始写，结果仍然正确，说明前 3 帧在内存里又算了一遍。所以文档要求只有 DOP 网络已写 sim cache 时才对模拟开启。

这个参数只对 batch 有意义。没开 All Frames in One Batch 且 Frames per Batch = 1 时它是灰的，开了 Single Work Item，或 Evaluate Using 选 ROP Node Configuration、Custom Range 时也是灰的。分布式解算时可用。

## 8. 使用原则

- 先定粒度：一个 work item 应该是一个能独立失败、独立重跑的单位。
- 无状态的工作展开成多个 item 并行，有连续状态的模拟放进一个 batch。
- 要汇总用 Partition，要跨节点串行用 Feedback。
- 输出路径用 <code>@attr</code> 表达，让 PDG 能预测文件。
- 能提前展开就提前展开，进度和工作量都看得见。
- 短任务不要每项都起新进程，用 batch 或 Service。
- 任务内部多线程时加大 Slots Per Work Item。
</content>
</page>