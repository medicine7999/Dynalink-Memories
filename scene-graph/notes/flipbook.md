# 拍屏流程
<!-- refs: 1 -->

用途：Houdini 拍屏的固定做法，Claude 下次直接读这页照搭，不再重新推。来源：D:\Project\fish_school\Fish_school_48.hip 里 /tasks/fish_pipeline 的实际设置（2026-11-23 读出）。默认 headless hython 跑，hip 存版本号。

## 节点链

```txt
/tasks/<topnet>
  （上游：缓存都写完的 waitforall，例如 caches_done）
  → viz_flipbook   ropflipbook        一个任务拍完整段
  → viz_expand     workitemexpand     把这一个任务的输出图片展开成每帧一个 work item
  → viz_watermark  openimageio        逐帧烧水印
  → viz_wait       waitforall         把所有帧收回成一个
  → viz_mp4        ffmpegencodevideo  合成 mp4
  另有 makedir 节点提前建输出目录；调度 localscheduler
```

## 1. ROP Flipbook（viz_flipbook，类型 ropflipbook）

- 场景来源：LOP，`loppath = /stage/VIZ_STAGE`，相机 prim `/rig/cam_pivot/follow_cam`（SOP 来源时用 scenepath /obj + camera /obj/cam1）
- 帧范围：`$FSTART-$FEND`，`singletask = on`（整段一个任务拍完，不每帧重启）
- 分辨率覆盖：`tres = on`，`res = 960 540`
- 输出：`picture = $HIP/viz/$HIPNAME/capsules.$F4.png`，`mkpath = on`
- 颜色：`colorcorrect = ocioview`，display `sRGB - Display`，view `Un-tone-mapped`
- 显示：shading smooth，lighting headlight（强度 0.4），粒子 points，pointsize 3，`usegeocolor = on`，AA 4x，fp16
- `framesperbatch = 1`

## 2. 展开（viz_expand，workitemexpand）

singletask 拍屏只产出一个 work item 带一堆图，后面逐帧处理前要先展开；`setframe = on`，`framestart = 1`。

## 3. 水印（viz_watermark，openimageio）

- 输入：`@pdg_input`，tag `file/image`
- 输出：`$HIP/viz/$HIPNAME/labeled/capsules.`padzero(4, @pdg_index + 1)`.png`（原始帧不覆盖）
- 用 Extra Arguments 拼 oiiotool 参数，两条：

```txt
--text:x=16:y=30:size=20:color=1,1,1   "$HIPNAME  f`padzero(4, @pdg_index + 1)`  <图例说明>"
--ch   R,G,B      （去掉 alpha，ffmpeg 才不出问题）
```

- 文字内容：工程名 + 帧号 + 这一版的颜色图例（鱼群那版是 cyan=front  yellow=tail  white rings=contact），每个工程按需改图例

## 4. 收拢（viz_wait，waitforall）

默认设置，按帧排序（partition frame / sort 开）。

## 5. 合成（viz_mp4，ffmpegencodevideo）

- 输入：`@pdg_input`，framelist 文件 `$HIP/viz/$HIPNAME/capsules_framelist.txt`
- 输出：`$HIP/viz/$HIPNAME/fish_capsules.mp4`（tag `file/video`）
- fps 24；format `concat -safe 0`
- codec `libopenh264`，movflags `+faststart`，pixel format `yuv420p`，附加参数 `-b:v 12M`
- 颜色：range jpeg，colorspace / primaries bt709，trc iec61966_2_1
- ffmpeg 用 Houdini 自带的 hffmpeg（ffmpegbinary 菜单第 3 项）

## 6. 调度

- localscheduler：maxprocs 8，working dir `$HIP`，temp dir `$HOUDINI_TEMP_DIR/$HIPNAME/pdgtemp`
- headless：hython 打开 hip，对最后一个节点（viz_mp4）cook，block 等完成；跑完另存新版本号 hip，告诉用户 mp4 路径

## 7. 复用到新工程时要改的

- LOP stage 路径和相机 prim
- 输出文件名前缀（capsules / fish_capsules 换成新工程的名字）
- 水印里的图例文字
- 分辨率（ 1920×1080）

> 原笔记：拍屏流程
