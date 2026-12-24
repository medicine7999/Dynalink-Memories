<!-- notion-backup | exported 2026-12-22T21:48:10Z | id 42e3d2854726810e9111d26a1878e33c -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42e3d2854726810e9111d26a1878e33c as of 2026-12-06T05:28:21.486Z:
<page url="https://app.notion.com/p/42e3d2854726810e9111d26a1878e33c">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/42e3d2854726810e9111d26a1878e33c","分类":"硬件","名称":"SwapChainPanel"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
SwapChainPanel 是 WinUI（和 UWP）里的一个 XAML 控件，作用是把自己的 DirectX 渲染结果直接显示到界面里。

背景：DirectX 渲染时有一个交换链（swap chain），本质是几张轮流使用的画面缓冲，往后台缓冲里画，画完翻转到前台显示。正常情况下交换链绑在一个窗口上，但 WinUI 的界面是 XAML 合成出来的，没有传统的子窗口可以绑。SwapChainPanel 就是为此准备的，它像一块画布，把 D3D 创建的交换链挂到它上面，它就会把交换链里的画面当成界面的一部分，和按钮、面板等其他 XAML 元素一起合成显示，上面还可以叠别的控件。

用法：做 3D 视口、游戏画面、自定义渲染这类内容时，XAML 负责外围界面，视口那块用 SwapChainPanel 接上自己的 D3D 渲染。

Qt 里的对应物：QRhiWidget、QQuickRenderControl，或者直接嵌入原生窗口。

和 WinUI vs Qt 选型的关系：WinUI 3 并不缺底层权限（Win32、DirectX 都能直接调，视口可以靠 SwapChainPanel 嵌入），真正的短板是专业工具需要的控件生态，比如停靠布局、节点编辑器、复杂树表，这些要自己造或靠第三方，而 Qt 基本是现成的。
</content>
</page>
