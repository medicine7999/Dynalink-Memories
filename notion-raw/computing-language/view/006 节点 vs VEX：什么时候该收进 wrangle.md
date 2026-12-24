<!-- notion-backup | exported 2026-12-22T21:48:33Z | id 4293d285472681f6a72febe76853fc9e -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4293d285472681f6a72febe76853fc9e as of 2026-12-01T05:54:43.960Z:
<page url="https://app.notion.com/p/4293d285472681f6a72febe76853fc9e">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4293d285472681f6a72febe76853fc9e","分类":"HDK与VEX","名称":"节点 vs VEX：什么时候该收进 wrangle"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
可以落地的原则：理解一个意图，需要看几个地方。这个数越少越好。节点多少不是问题，问题是一件事被拆散在多处。

拿 attribute noise 来说。如果噪声本身就是这一步的全部目的，比如给地形加起伏，那 attribute noise 是好节点：它把噪声类型、分形层数、curl、remap ramp、mask 都做成了可以直接调的界面，看名字就知道它在干什么，调参也只用在这一个地方调。但如果噪声只是某个公式里的一项，比如 density = mask \* noise + falloff，用 attribute noise 先生成一个临时属性，再用别的节点去乘、去加、去 clamp，这个公式就被切成了七八块，读的人要在节点之间来回跳，才能把它拼回脑子里。这时候写成一个 wrangle，三四行就把整个公式摆在眼前，可维护性反而大大提高。

所以判断标准不是「这个节点能不能被几行 VEX 替代」，而是它输出的东西是不是一个独立的结果。是独立结果，你会单独看它、单独调它，就适合当节点。如果只是某个更大计算的中间零件，就把它收进那个计算所在的 wrangle 里。附加信号：节点之间传递的属性，如果只为了被下一个节点读一次，然后就删掉，那这条边界几乎肯定是多余的。

整理一百多个节点的乱工程时：沿着连线找那些「只为了喂给下一个节点」的临时属性，凡是出现这种连续链条的地方，都可以考虑合并成一个 wrangle。剩下来的节点，基本上就都是你确实会去看、会去调的那些。
</content>
</page>
