<!-- notion-backup | exported 2026-12-23T11:34:19Z | id 1e53d285472680a483e4f73f503ac34b -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472680a483e4f73f503ac34b as of 2026-10-31T09:57:16.373Z:
<page url="https://app.notion.com/p/1e53d285472680a483e4f73f503ac34b" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/2e63d285-4726-803e-8edc-007a82dc6995">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","date:开始日期:is_datetime":0,"date:开始日期:start":"2025-05-01","date:日期:is_datetime":0,"date:日期:start":"2025-05-01","url":"https://app.notion.com/p/1e53d285472680a483e4f73f503ac34b","主题":"求值与位移","分类":"ocean layer","名称":"Mask Amplitude","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"2e63d285-4726-803e-8edc-007a82dc6995","name":"guided_ocean_layer","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/fe179f60-47c5-496f-a66a-cee79204822e/guided_ocean_layer.svg"}}</iconMetadata>
<content>
### Mask

Mask 场是一个 \[0,1\] 之间的权重值，输入volume/vdb（density field）

- <b>Contribute：</b>

<image source="../assets/1e53d285472680a483e4f73f503ac34b/image.png" />

原始振幅 <code>A_orig</code> 会被乘以 <code>mask</code>

这样就只在 mask 值大的区域保留大振幅，mask 为 0 的区域振幅为 0。

- <b>Suppress：</b>

<image source="../assets/1e53d285472680a483e4f73f503ac34b/image.png" />

抑制操作相当于用 <code>(1 – mask)</code> 去缩放原振幅：

当 mask 为 1 时振幅被完全“抹掉”（乘以 0）；mask 为 0 时振幅不受影响（乘以 1）。

### Wave Instancing Points

<image source="../assets/1e53d285472680a483e4f73f503ac34b/image.png" />

输入point标记洋面频谱影响的范围，用此layer再叠加其他layer以达到随机的洋面效果

point在specturm内部输入pcfind函数，限制搜索范围，转化为volume格式

<p />

<image source="../assets/1e53d285472680a483e4f73f503ac34b/image.png" />

<b>两种方式都是对Amplitude的Mask,若同时输入会合并</b>

<p />

在 <b>Ocean Evaluate SOP</b> 内部，用 <b>Blast</b>把 <i>mask</i> 体素从其它 <b>spectrum（位移 / 速度 / 导数）体素</b> 中分离开来。

```txt
┌─────────────────────────────────────────────┐
│ ① blast → mask_volumes         (仅剩 MASK) │
│ ② blast → spectrum_volumes     (仅位移等) │
├──────────────────┬─────────────────────────┤
│ branch A: MASK   │ branch B: SPECTRUM      │
│  • blur/dilate   │  • downsample(if any)   │
│  • volume->point │  • oceanSampleLayers()  │
└──────────────────┴──────────┬──────────────┘
              merge           │
                      P += amp * displace
```

1. <b>Mask 分支</b>
   - 可能做 <i>Feather</i>，然后 <code>volumeindexv()</code> → 点属性 <code>amp</code>。
2. <b>Spectrum 分支</b>
   - 只保留真正的谱体积，必要时 Down-sample。
   - 在 VEX 中循环层数：<code>oceanSampleLayers()</code> / <code>velocityY()</code> … 得到 <b>displace、vel、J</b>。
3. <b>合并</b>
   - 对每个点：<code>P += amp * displace; v = amp * vel;</code>
   - 如果 <code>amp == 0</code>（被完全屏蔽）就保持静态 <b>Rest</b> 形态。
</content>
</page>
