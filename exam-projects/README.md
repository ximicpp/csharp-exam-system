# Exam question projects

From the repository root, enter `exam-projects`. On Windows, run `./setup.cmd`, followed by `./.tools/dotnet11/dotnet.exe run --project Q04`. On Linux or macOS, run `bash setup.sh`, followed by `./.tools/dotnet11/dotnet run --project Q04`. Q04 should print `-2,-1` and exit with code 0. See the [repository guide](../README.md#one-c-project-per-question) for setup and VS Code debugging instructions.

Eleven questions retain intentional compilation errors, which will be reported when building the whole solution; the other projects can be built and run individually. Q117 requires `-c Release` as specified in its question.

The 120 foundation questions and 40 advanced questions total 160. Project directories and names Q01–Q160 match the exam's displayed numbering. Question titles and statements below are in Chinese.

| Exam number / project | Original question ID | Group | Question |
| --- | --- | --- | --- |
| [Q01](Q01/README.md) | Q121 | 基础/01 程序结构、类型与数值 | 文件应用与项目应用 |
| [Q02](Q02/README.md) | Q122 | 基础/01 程序结构、类型与数值 | 导入静态成员与引用程序集 |
| [Q03](Q03/README.md) | Q123 | 基础/01 程序结构、类型与数值 | var 的类型推断与后续赋值 |
| [Q04](Q04/README.md) | Q124 | 基础/01 程序结构、类型与数值 | 负数的商与余数 |
| [Q05](Q05/README.md) | Q125 | 基础/01 程序结构、类型与数值 | 缩窄转换是否检测溢出 |
| [Q06](Q06/README.md) | Q126 | 基础/01 程序结构、类型与数值 | 十进制字面量的计算 |
| [Q07](Q07/README.md) | Q127 | 基础/01 程序结构、类型与数值 | NaN 的两种相等检查 |
| [Q08](Q08/README.md) | Q128 | 基础/01 程序结构、类型与数值 | 可空整数的运算 |
| [Q09](Q09/README.md) | Q129 | 基础/01 程序结构、类型与数值 | 可空文本链上的空内容 |
| [Q10](Q10/README.md) | Q130 | 基础/01 程序结构、类型与数值 | 局部变量的赋值要求 |
| [Q11](Q11/README.md) | Q131 | 基础/02 文本、数组与集合 | 字符串 Replace 的结果 |
| [Q12](Q12/README.md) | Q132 | 基础/02 文本、数组与集合 | 插值中的宽度与数字格式 |
| [Q13](Q13/README.md) | Q133 | 基础/02 文本、数组与集合 | 字符单元与 Unicode 标量 |
| [Q14](Q14/README.md) | Q134 | 基础/02 文本、数组与集合 | 逐字字符串与转义 |
| [Q15](Q15/README.md) | Q135 | 基础/02 文本、数组与集合 | 新数组里的初始元素 |
| [Q16](Q16/README.md) | Q136 | 基础/02 文本、数组与集合 | 集合表达式的展开与后续修改 |
| [Q17](Q17/README.md) | Q137 | 基础/02 文本、数组与集合 | Remove 删除哪一个重复项 |
| [Q18](Q18/README.md) | Q138 | 基础/02 文本、数组与集合 | 字典中的零与缺失键 |
| [Q19](Q19/README.md) | Q139 | 基础/02 文本、数组与集合 | Stack 的 Peek 与 Pop |
| [Q20](Q20/README.md) | Q140 | 基础/02 文本、数组与集合 | 集合重复插入的返回值 |
| [Q21](Q21/README.md) | Q141 | 基础/03 表达式、模式与控制流 | ??= 何时计算后备值 |
| [Q22](Q22/README.md) | Q142 | 基础/03 表达式、模式与控制流 | 条件表达式的分支求值 |
| [Q23](Q23/README.md) | Q143 | 基础/03 表达式、模式与控制流 | null 条件索引会不会计算索引 |
| [Q24](Q24/README.md) | Q144 | 基础/03 表达式、模式与控制流 | 布尔异或的结果 |
| [Q25](Q25/README.md) | Q145 | 基础/03 表达式、模式与控制流 | when 条件与匹配顺序 |
| [Q26](Q26/README.md) | Q146 | 基础/03 表达式、模式与控制流 | 列表模式与元素数量 |
| [Q27](Q27/README.md) | Q147 | 基础/03 表达式、模式与控制流 | 属性模式能否接受 null |
| [Q28](Q28/README.md) | Q148 | 基础/03 表达式、模式与控制流 | 跳过一项与终止循环 |
| [Q29](Q29/README.md) | Q149 | 基础/03 表达式、模式与控制流 | do 与 while 的执行次数 |
| [Q30](Q30/README.md) | Q150 | 基础/03 表达式、模式与控制流 | switch 分支的结束方式 |
| [Q31](Q31/README.md) | Q151 | 基础/04 方法、参数与迭代器 | params 的空调用与数组调用 |
| [Q32](Q32/README.md) | Q152 | 基础/04 方法、参数与迭代器 | ref 参数与调用方变量 |
| [Q33](Q33/README.md) | Q153 | 基础/04 方法、参数与迭代器 | TryParse 失败时的输出 |
| [Q34](Q34/README.md) | Q154 | 基础/04 方法、参数与迭代器 | 局部函数的声明与调用 |
| [Q35](Q35/README.md) | Q155 | 基础/04 方法、参数与迭代器 | 解构赋值与弃元 |
| [Q36](Q36/README.md) | Q156 | 基础/04 方法、参数与迭代器 | 字面量选择哪一个重载 |
| [Q37](Q37/README.md) | Q157 | 基础/04 方法、参数与迭代器 | yield break 与枚举结束 |
| [Q38](Q38/README.md) | Q158 | 基础/04 方法、参数与迭代器 | 同一序列的两次枚举 |
| [Q39](Q39/README.md) | Q159 | 基础/04 方法、参数与迭代器 | foreach 退出与迭代器清理 |
| [Q40](Q40/README.md) | Q160 | 基础/04 方法、参数与迭代器 | yield 与异常处理块 |
| [Q41](Q41/README.md) | Q161 | 基础/05 对象模型与成员 | 把参数交给基类构造函数 |
| [Q42](Q42/README.md) | Q162 | 基础/05 对象模型与成员 | 私有 setter 与类内状态更新 |
| [Q43](Q43/README.md) | Q163 | 基础/05 对象模型与成员 | 对象初始化器与构造函数 |
| [Q44](Q44/README.md) | Q164 | 基础/05 对象模型与成员 | 静态字段与实例状态 |
| [Q45](Q45/README.md) | Q165 | 基础/05 对象模型与成员 | 记录相等与普通类相等 |
| [Q46](Q46/README.md) | Q166 | 基础/05 对象模型与成员 | record struct 的 with 更新 |
| [Q47](Q47/README.md) | Q167 | 基础/05 对象模型与成员 | sealed override 与继续重写 |
| [Q48](Q48/README.md) | Q168 | 基础/05 对象模型与成员 | override 内的 base 调用 |
| [Q49](Q49/README.md) | Q169 | 基础/05 对象模型与成员 | 扩展方法语法与静态调用 |
| [Q50](Q50/README.md) | Q170 | 基础/05 对象模型与成员 | 接口属性与实现类 |
| [Q51](Q51/README.md) | Q171 | 基础/06 泛型、委托与事件 | new() 约束与构造函数 |
| [Q52](Q52/README.md) | Q172 | 基础/06 泛型、委托与事件 | 泛型约束与比较操作 |
| [Q53](Q53/README.md) | Q173 | 基础/06 泛型、委托与事件 | 序列接口的协变 |
| [Q54](Q54/README.md) | Q174 | 基础/06 泛型、委托与事件 | 回调参数的逆变 |
| [Q55](Q55/README.md) | Q175 | 基础/06 泛型、委托与事件 | 排序比较器与顺序 |
| [Q56](Q56/README.md) | Q176 | 基础/06 泛型、委托与事件 | Func 的组合调用 |
| [Q57](Q57/README.md) | Q177 | 基础/06 泛型、委托与事件 | static lambda 的参数与使用 |
| [Q58](Q58/README.md) | Q178 | 基础/06 泛型、委托与事件 | 多播调用遇到异常 |
| [Q59](Q59/README.md) | Q179 | 基础/06 泛型、委托与事件 | 事件订阅与委托退订 |
| [Q60](Q60/README.md) | Q180 | 基础/06 泛型、委托与事件 | 泛型方法的类型推断 |
| [Q61](Q61/README.md) | Q181 | 基础/07 异常、资源与 I/O | catch 与 finally 的执行顺序 |
| [Q62](Q62/README.md) | Q182 | 基础/07 异常、资源与 I/O | catch 的顺序与可达性 |
| [Q63](Q63/README.md) | Q183 | 基础/07 异常、资源与 I/O | 异常包装与 InnerException |
| [Q64](Q64/README.md) | Q184 | 基础/07 异常、资源与 I/O | 参数异常的参数名 |
| [Q65](Q65/README.md) | Q185 | 基础/07 异常、资源与 I/O | 异常过滤器与后续 catch |
| [Q66](Q66/README.md) | Q186 | 基础/07 异常、资源与 I/O | using 声明的释放边界 |
| [Q67](Q67/README.md) | Q187 | 基础/07 异常、资源与 I/O | 包装读取器是否拥有底层流 |
| [Q68](Q68/README.md) | Q188 | 基础/07 异常、资源与 I/O | 异步释放的故障传播 |
| [Q69](Q69/README.md) | Q189 | 基础/07 异常、资源与 I/O | Stream.Read 的读取数量 |
| [Q70](Q70/README.md) | Q190 | 基础/07 异常、资源与 I/O | using 的空资源处理 |
| [Q71](Q71/README.md) | Q191 | 基础/08 LINQ 查询与数据关系 | 查询表达式中的排序与投影 |
| [Q72](Q72/README.md) | Q192 | 基础/08 LINQ 查询与数据关系 | 查询 let 与中间计算 |
| [Q73](Q73/README.md) | Q193 | 基础/08 LINQ 查询与数据关系 | 展平查询与外侧标签 |
| [Q74](Q74/README.md) | Q194 | 基础/08 LINQ 查询与数据关系 | 分组后的数量求和 |
| [Q75](Q75/README.md) | Q195 | 基础/08 LINQ 查询与数据关系 | 左外连接与未匹配项 |
| [Q76](Q76/README.md) | Q196 | 基础/08 LINQ 查询与数据关系 | 排序键相同时的元素顺序 |
| [Q77](Q77/README.md) | Q197 | 基础/08 LINQ 查询与数据关系 | 分页的跳过与取出数量 |
| [Q78](Q78/README.md) | Q198 | 基础/08 LINQ 查询与数据关系 | 空序列上的 All 与 Any |
| [Q79](Q79/README.md) | Q199 | 基础/08 LINQ 查询与数据关系 | ToLookup 与同键多项 |
| [Q80](Q80/README.md) | Q200 | 基础/08 LINQ 查询与数据关系 | 查询创建与源集合修改 |
| [Q81](Q81/README.md) | Q201 | 基础/09 异步、取消与同步 | await 已完成的 Task |
| [Q82](Q82/README.md) | Q202 | 基础/09 异步、取消与同步 | WhenAny 与获胜任务的异常 |
| [Q83](Q83/README.md) | Q203 | 基础/09 异步、取消与同步 | WhenAll 的结果顺序 |
| [Q84](Q84/README.md) | Q204 | 基础/09 异步、取消与同步 | async 方法的异常传播 |
| [Q85](Q85/README.md) | Q205 | 基础/09 异步、取消与同步 | 取消令牌与检查点 |
| [Q86](Q86/README.md) | Q206 | 基础/09 异步、取消与同步 | 异步序列的枚举 |
| [Q87](Q87/README.md) | Q207 | 基础/09 异步、取消与同步 | await foreach 提前退出的收尾 |
| [Q88](Q88/README.md) | Q208 | 基础/09 异步、取消与同步 | SemaphoreSlim 的许可与等待 |
| [Q89](Q89/README.md) | Q209 | 基础/09 异步、取消与同步 | CompareExchange 的返回值 |
| [Q90](Q90/README.md) | Q210 | 基础/09 异步、取消与同步 | WaitAsync 的取消边界 |
| [Q91](Q91/README.md) | Q211 | 基础/10 元数据、互操作与新语法 | 本机缓冲区的释放契约 |
| [Q92](Q92/README.md) | Q212 | 基础/10 元数据、互操作与新语法 | 封闭泛型类型与泛型定义 |
| [Q93](Q93/README.md) | Q213 | 基础/10 元数据、互操作与新语法 | 通过反射读取特性 |
| [Q94](Q94/README.md) | Q214 | 基础/10 元数据、互操作与新语法 | 表达式树与捕获变量 |
| [Q95](Q95/README.md) | Q215 | 基础/10 元数据、互操作与新语法 | dynamic 的成员绑定 |
| [Q96](Q96/README.md) | Q216 | 基础/10 元数据、互操作与新语法 | Span 切片与后备数组 |
| [Q97](Q97/README.md) | Q217 | 基础/10 元数据、互操作与新语法 | field 支持的属性规范化 |
| [Q98](Q98/README.md) | Q218 | 基础/10 元数据、互操作与新语法 | 扩展属性与对象成员 |
| [Q99](Q99/README.md) | Q219 | 基础/10 元数据、互操作与新语法 | 源生成器与分析器的分工 |
| [Q100](Q100/README.md) | Q220 | 基础/10 元数据、互操作与新语法 | unsafe、指针与 GC |
| [Q101](Q101/README.md) | Q221 | 基础/11 值语义与 API 边界 | 结构体复制与数值字段 |
| [Q102](Q102/README.md) | Q222 | 基础/11 值语义与 API 边界 | 类变量赋值与对象状态 |
| [Q103](Q103/README.md) | Q223 | 基础/11 值语义与 API 边界 | default 与显式结构构造器 |
| [Q104](Q104/README.md) | Q224 | 基础/11 值语义与 API 边界 | null-forgiving 与可空分析 |
| [Q105](Q105/README.md) | Q225 | 基础/11 值语义与 API 边界 | readonly 字段的初始化 |
| [Q106](Q106/README.md) | Q226 | 基础/11 值语义与 API 边界 | 标志枚举的位组合 |
| [Q107](Q107/README.md) | Q227 | 基础/11 值语义与 API 边界 | 从末尾索引与范围右端 |
| [Q108](Q108/README.md) | Q228 | 基础/11 值语义与 API 边界 | 自定义索引器的访问 |
| [Q109](Q109/README.md) | Q229 | 基础/11 值语义与 API 边界 | 自定义运算符的调用 |
| [Q110](Q110/README.md) | Q230 | 基础/11 值语义与 API 边界 | XML 文档注释与参数校验 |
| [Q111](Q111/README.md) | Q231 | 基础/12 初始化、工程与部署 | required 成员的初始化 |
| [Q112](Q112/README.md) | Q232 | 基础/12 初始化、工程与部署 | 普通类的主构造参数 |
| [Q113](Q113/README.md) | Q233 | 基础/12 初始化、工程与部署 | 抽象类的公共流程 |
| [Q114](Q114/README.md) | Q234 | 基础/12 初始化、工程与部署 | 泛型数学的运算约束 |
| [Q115](Q115/README.md) | Q235 | 基础/12 初始化、工程与部署 | 同一线程的嵌套 lock |
| [Q116](Q116/README.md) | Q236 | 基础/12 初始化、工程与部署 | CPU 工作与异步 I/O 的选择 |
| [Q117](Q117/README.md) | Q237 | 基础/12 初始化、工程与部署 | Release 下的条件编译 |
| [Q118](Q118/README.md) | Q238 | 基础/12 初始化、工程与部署 | SDK 与目标框架各自决定什么 |
| [Q119](Q119/README.md) | Q239 | 基础/12 初始化、工程与部署 | GC 与 IDisposable 的职责 |
| [Q120](Q120/README.md) | Q240 | 基础/12 初始化、工程与部署 | Native AOT 的动态能力边界 |
| [Q121](Q121/README.md) | Q01 | 扩展/01 类型与建模 | 修改对象和替换调用方变量 |
| [Q122](Q122/README.md) | Q02 | 扩展/01 类型与建模 | 值类型中的引用字段 |
| [Q123](Q123/README.md) | Q03 | 扩展/01 类型与建模 | List 中的 struct 如何写回 |
| [Q124](Q124/README.md) | Q06 | 扩展/01 类型与建模 | record 的相等性与复制深度 |
| [Q125](Q125/README.md) | Q08 | 扩展/01 类型与建模 | 可变哈希键会破坏什么 |
| [Q126](Q126/README.md) | Q09 | 扩展/01 类型与建模 | 泛型方法中的成员访问 |
| [Q127](Q127/README.md) | Q11 | 扩展/01 类型与建模 | 回调参数中变型的安全方向 |
| [Q128](Q128/README.md) | Q12 | 扩展/01 类型与建模 | var、object 与 dynamic 的绑定时机 |
| [Q129](Q129/README.md) | Q13 | 扩展/01 类型与建模 | override 与 new 的调用分派 |
| [Q130](Q130/README.md) | Q14 | 扩展/01 类型与建模 | 显式接口实现可以改变调用入口 |
| [Q131](Q131/README.md) | Q41 | 扩展/02 运行时与性能 | 把 class 改成 struct 就能摆脱 GC 吗 |
| [Q132](Q132/README.md) | Q42 | 扩展/02 运行时与性能 | object 中保存的是可变值的哪一份 |
| [Q133](Q133/README.md) | Q43 | 扩展/02 运行时与性能 | 接口参数与受约束的泛型调用 |
| [Q134](Q134/README.md) | Q44 | 扩展/02 运行时与性能 | Span 与 ReadOnlySpan 的数据关系 |
| [Q135](Q135/README.md) | Q45 | 扩展/02 运行时与性能 | Span 与异步挂起 |
| [Q136](Q136/README.md) | Q46 | 扩展/02 运行时与性能 | 池化缓冲区何时能归还 |
| [Q137](Q137/README.md) | Q47 | 扩展/02 运行时与性能 | GC 没有释放业务已结束的对象 |
| [Q138](Q138/README.md) | Q49 | 扩展/02 运行时与性能 | 对象存活与地址固定 |
| [Q139](Q139/README.md) | Q51 | 扩展/02 运行时与性能 | 累计分配计数不能回答什么 |
| [Q140](Q140/README.md) | Q52 | 扩展/02 运行时与性能 | 泛型代码共享会合并静态状态吗 |
| [Q141](Q141/README.md) | Q56 | 扩展/02 运行时与性能 | volatile 与并发递增 |
| [Q142](Q142/README.md) | Q57 | 扩展/02 运行时与性能 | 锁与多字段一致性 |
| [Q143](Q143/README.md) | Q58 | 扩展/02 运行时与性能 | 并发字典保证工厂只执行一次吗 |
| [Q144](Q144/README.md) | Q60 | 扩展/02 运行时与性能 | in 参数与结构体成员调用 |
| [Q145](Q145/README.md) | Q81 | 扩展/03 对象模型与 API | 构造函数体的先后 |
| [Q146](Q146/README.md) | Q84 | 扩展/03 对象模型与 API | 属性访问器的执行 |
| [Q147](Q147/README.md) | Q87 | 扩展/03 对象模型与 API | public const 的发布边界 |
| [Q148](Q148/README.md) | Q88 | 扩展/03 对象模型与 API | 可选参数与虚调用分两步 |
| [Q149](Q149/README.md) | Q89 | 扩展/03 对象模型与 API | 命名实参的求值顺序 |
| [Q150](Q150/README.md) | Q90 | 扩展/03 对象模型与 API | 默认接口实现的调用视图 |
| [Q151](Q151/README.md) | Q94 | 扩展/03 对象模型与 API | 实例方法与扩展方法的绑定 |
| [Q152](Q152/README.md) | Q98 | 扩展/03 对象模型与 API | 多播委托的返回值 |
| [Q153](Q153/README.md) | Q22 | 扩展/04 资源与执行 | await using 的完成边界与所有权 |
| [Q154](Q154/README.md) | Q27 | 扩展/04 资源与执行 | 事件重复订阅后的退订责任 |
| [Q155](Q155/README.md) | Q30 | 扩展/04 资源与执行 | IQueryable 的表达式在哪里执行 |
| [Q156](Q156/README.md) | Q34 | 扩展/04 资源与执行 | WhenAll 的故障完成与异常观察 |
| [Q157](Q157/README.md) | Q35 | 扩展/04 资源与执行 | 取消请求与清理完成 |
| [Q158](Q158/README.md) | Q36 | 扩展/04 资源与执行 | 任务查询的重复枚举 |
| [Q159](Q159/README.md) | Q37 | 扩展/04 资源与执行 | async void 应放在哪个边界 |
| [Q160](Q160/README.md) | Q38 | 扩展/04 资源与执行 | ConfigureAwait(false) 的精确边界 |
