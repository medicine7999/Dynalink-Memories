# 实例与复制

变换单元是"引用 + 变换矩阵"：它说的是一份几何体放在哪里、放几份，本身不是第四种几何体。几何体还是 Point Cloud、mesh、曲线、Volume 那几类（见 [几何体的三类数据结构](structures.md)），instance 只是在它们外面加了一层"同一份数据，摆 N 次"。

几何体只存一份顶点/索引缓冲区，所有实例都引用这份数据，只在各自的变换矩阵、材质参数等小量属性上有所区别。渲染时的好处是减少 Draw Call：一次 instanced 绘制就能产生 N 个对象，避免对每个对象单独发起渲染调用。

在 Copy to Points 里，是否是 instance 取决于 Pack and Instance 选项。独立复制：几何数据全面复制到每个目标点，占用完整内存。instance：先封装为 Packed Geometry primitive，然后复制的是引用 + 变换矩阵，所有复制共享同一几何数据，节约内存。每个 packed prim 的位置就是它那个点的 P，旋转和缩放存在它的 intrinsic transform 里；Copy to Points 从目标点的 orient、N、up、pscale、scale 等属性组出这个矩阵。

换成线性代数的眼光看：独立复制是"显式表达"，数据冗余，秩（Rank）极高；Instance 是"隐式表达"，利用基（Reference）与系数矩阵（Transform List）的乘积来构造结果。

名字的来历：在面向对象编程中，"instance" 指的是某个类（class）的一个具体对象。例如 Car 是一个类，而 myCar = new Car() 就是它的一个 instance。

> 原笔记：Instance&Copy to Points
