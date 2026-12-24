<!-- notion-backup | exported 2026-12-22T21:47:41Z | id 4343d28547268033bdfff3c2edc150ff -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/4343d28547268033bdfff3c2edc150ff as of 2026-12-12T17:32:41.117Z:
<page url="https://app.notion.com/p/4343d28547268033bdfff3c2edc150ff">
<ancestor-path>
<parent-data-source url="collection://697b9f7e-c7ec-4357-a529-69053fad7863" name="Computing Language"/>
<ancestor-2-database url="https://app.notion.com/p/f1dc5b51d27f462586b3e26a3dcb4f32" title="底层与理论"/>
</ancestor-path>
<properties>
{"url":"https://app.notion.com/p/4343d28547268033bdfff3c2edc150ff","分类":"硬件","名称":"Bazel 构建 cmake"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
构建系统的核心任务，是根据代码和配置文件中的依赖关系与规则，把人类编写的源代码和相关资源，一步步转换成可执行程序、库文件、测试结果或安装包。

以 Bazel 为例，它的工作过程和对数据的操作可以拆解为以下几个部分：

### 1. 构建系统在做什么

- <b>解析依赖图</b>：读取 <code>MODULE.bazel</code> 和 <code>BUILD.bazel</code> 等文件，找出各个代码目标（如库、二进制程序、测试目标）之间的依赖关系，并确定执行顺序。
- <b>执行构建动作（Action）</b>：把编译、链接、代码生成、运行测试等任务拆分成一个个独立的“动作”。每个动作都会声明自己需要哪些输入文件、会生成哪些输出文件，以及运行什么命令。
- <b>管理缓存与增量执行</b>：记录每次动作的输入内容、命令行参数、环境变量和工具链版本。当再次执行构建时，如果某个动作的输入和环境没有变化，就直接复用之前的缓存结果，只重新运行受影响的动作。
- <b>沙盒隔离执行</b>：在受控的输入/输出目录环境中运行编译器或脚本，避免不同目标之间互相污染或隐式依赖未声明的文件。

### 2. 它在对什么数据进行操作

构建系统处理的数据主要分为四类：

1. <b>配置与规则数据</b>
   - <code>MODULE.bazel</code>：声明外部依赖模块和工具链版本。
   - <code>BUILD.bazel</code>：定义构建目标（如 <code>cc_library</code>、<code>cc_binary</code>、<code>cc_test</code>）、源文件列表、依赖项、编译选项和可见性规则。
   - <code>.bazelrc</code> 与命令行标志：控制编译模式、目标平台、缓存选项和构建参数。
2. <b>输入数据</b>
   - 源代码文件（如 <code>.cpp</code>、<code>.h</code>、<code>.cc</code>）、测试代码、配置文件或模板文件。
   - 外部依赖库和编译器/工具链文件（例如 C++ 编译器、标准库、构建工具）。
3. <b>中间产物与元数据</b>
   - 编译器生成的目标文件（如 <code>.o</code> / <code>.obj</code>）、预处理输出、依赖扫描信息、测试日志。
   - 构建系统维护的依赖图、动作哈希值、缓存索引和执行记录。
4. <b>最终输出产物</b>
   - 编译链接后的可执行文件、静态库或动态库、测试报告，以及打包后的分发产物。

### 3. 结合 C++ 与 clice 场景的理解

在 C++ 项目以及像 clice 这样的语言服务器/工具链项目中，构建系统操作的核心数据就是 <b>C++ 源文件、头文件、宏定义、编译参数（如 </b><b><code>-std=...</code></b><b>、</b><b><code>-I...</code></b><b>）以及编译器/工具链产物</b>：

- <b>编译阶段</b>：读取 <code>.cpp</code> 文件、对应的 <code>.h</code> 头文件和编译标志，输出目标文件（<code>.o</code>）和诊断信息。
- <b>链接阶段</b>：读取多个目标文件和依赖库，合并输出可执行文件或库文件。
- <b>代码分析/工具链阶段</b>：整理出每个源文件对应的头文件搜索路径、宏和编译参数，供编译、测试或静态分析/语言服务工具使用。

<p />

<b>clice 已经从 CMake 迁移到了 Bazel</b>（通过 <code>MODULE.bazel</code>、<code>BUILD.bazel</code> 和 <code>xclang</code> 工具链构建）。

如果讨论“换用 Bazel 是否对 AI 编程智能体更友好”，可以从以下实际维度来看：

### Bazel 对 AI 友好的地方

- <b>依赖与构建边界显式</b>：<code>MODULE.bazel</code> 和 <code>BUILD.bazel</code> 中的 <code>deps</code>、目标划分和可见性规则明确，AI 定位头文件、模块和依赖关系时不需要逆向推测隐式全局状态。
- <b>构建与测试指令统一</b>：<code>bazel build</code>、<code>bazel test</code> 等命令在不同平台和目录层级上的行为一致，AI 运行编译验证、单测或定向目标时更容易构造确定性命令。
- <b>增量编译与缓存机制</b>：Bazel 的动作缓存和远程/本地缓存能让 AI 在修改代码后快速重跑相关目标，缩短“改代码—编译—报错—修复”的循环周期。
- <b>仓库内的 Agent 规范配合</b>：clice 仓库本身已包含 <code>AGENTS.md</code> 和 <code>.agents/skills</code> 等说明与技能文件，配合 Bazel 的结构化目标，AI 更容易按约定修改代码和运行检查。

### Bazel 对 AI 不友好的地方

- <b>排错信息与配置语法成本</b>：Starlark 规则、工具链解析或外部仓库拉取失败时，Bazel 的报错日志有时较长，AI 需要多轮查看参数、<code>.bazelrc</code> 或模块配置才能定位根因。
- <b>跨构建系统与编译数据库衔接</b>：clice 自身虽然用 Bazel 构建，但作为 C++ 语言服务器和工具链生态，用户项目可能使用 CMake、Meson、Make 或 Bazel，AI 在处理 <code>compile_commands.json</code>、构建拦截或模块缓存路径时仍需区分构建系统上下文。
- <b>环境与网络依赖</b>：首次拉取 <code>xclang</code> 工具链或依赖时受网络和本地缓存状态影响较大，AI 在无网或受限环境中执行构建时容易卡在依赖下载阶段。

总体而言，对于像 clice 这样依赖 LLVM/Clang 和多平台工具链的 C++ 项目，切换到 Bazel 已经为 AI 提供了更清晰的依赖图和更统一的构建命令；后续对 AI 体验影响更大的通常是 <b>构建/测试报错的精简程度</b>、<b>单测粒度</b>以及 <b>文档与 </b><b><code>AGENTS.md</code></b><b> 的准确性</b>。
</content>
</page>
