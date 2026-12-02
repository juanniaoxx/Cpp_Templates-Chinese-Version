---
title: 术语表
hide:
  - toc
---

# 术语表

<p class="page-lead">全书术语按卷汇集，卷内按英文条目排序；「章」列为该词首次出现的章节，说明中的「—」表示暂无单独释义。</p>

<h2 id="g-vol-1">第1卷　基础</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| aggregate | 聚合体 | — | 2 |
| aggregate class | 聚合类 | — | 2 |
| alias declaration | 别名声明 | 用 using 为已有类型引入新名字，自 C++11 起 | 2 |
| alias template | 别名模板 | — | 2 |
| ambiguity error | 二义性错误 | 重载解析无唯一最佳匹配 | 1 |
| angle bracket hack | 尖括号 hack | C++11 取消 `>` 与 `>` 之间需加空格 | 2 |
| angle brackets | 尖括号 | `<` 与 `>` 记号 | 1 |
| assignment operator | 赋值运算符 | — | 2 |
| block scope | 块作用域 | 与 namespace scope 相对 | 8 |
| braced initializer | 花括号初始化器 | — | 5 |
| built-in type | 内建类型 | — | 5 |
| C string | C 字符串 | 以空字符结尾的字符数组/指针 | 2 |
| call parameter | 调用形参 | 与「模板形参」相对 | 1 |
| callable | 可调用对象 | — | 11 |
| callable entity | 可调用实体 | — | 11 |
| callable object | 可调用对象 | 总表 callable 亦译为“可调用对象” | 11 |
| callable type | 可调用类型 | 函数对象类型或指向成员的指针 | 11 |
| callback | 回调 | 以函数调用实参传入的实体，区别于模板实参 | 11 |
| class template | 类模板 | — | 2 |
| class template argument deduction | 类模板实参推导 | 缩写 CTAD | 2 |
| closure | 闭包 | lambda 表达式产生的仿函数 | 11 |
| common type | 公共类型 | std::common_type<> | 1 |
| complete type | 完整类型 | 与 incomplete type 相对 | 11 |
| concept | 概念 | C++20 语言特性 | E |
| constant expression | 常量表达式 | constexpr 的译法，关键字保留原文 | 8 |
| constexpr | 常量表达式 | 关键字保留原文 | 8 |
| constraint | 约束 | — | E |
| copy constructor | 拷贝构造函数 | — | 2 |
| copy initialize | 拷贝初始化 | 用 = 进行的初始化 | 2 |
| dangling reference | 悬空引用 | 所引用对象已失效 | 1 |
| decay | 退化 | 类型退化，指数组/函数转指针、去引用与 cv | 1 |
| decayed | 退化后的 | 按值传递后的类型 | 4 |
| declarator | 声明符 | — |  |
| deduction guide | 推导指引 | — | 2 |
| default argument | 默认实参 | — | 1 |
| default constructible | 可默认构造 | 概念示例 | 2 |
| default template argument | 默认模板实参 | 模板形参的默认值 | 1 |
| enumerator constant | 枚举常量 | C++11 之前代替 static data member 的写法 | 8 |
| exception safety | 异常安全 | — | 2 |
| execution path selection | 执行路径选择 | 8.3 节标题中的说法 | 8 |
| fold expression | 折叠表达式 | — | 4 |
| forwarding reference | 转发引用 | 旧称万能引用 | 6 |
| full specialization | 完全特化 | — | 2 |
| function object | 函数对象 | — | 11 |
| function object type | 函数对象类型 | — | 11 |
| function parameter pack | 函数参数包 | 与之对应的函数形参 | 4 |
| function template | 函数模板 | — | 1 |
| functor | 仿函数 | 即重载了 operator() 的类类型 | 11 |
| fundamental type | 基本类型 | 与内建类型（built-in type）同义，视上下文选用 | 5 |
| generic lambda | 泛型 lambda | C++14 起，形参用 auto 声明的 lambda | 5 |
| generic library | 泛型库 | 如 C++ 标准库 | 4 |
| guided type | 引导类型 | 推导指引中 -> 之后的类型 | 2 |
| heap allocation | 堆分配 | 编译期求值不允许的操作 | 8 |
| ill-formed | 非良构 | 不符合 C++ 语法或语义要求 | 4 |
| implicit instantiation | 隐式实例化 | — | 1 |
| incomplete type | 不完整类型 | — | 2 |
| init-declarator | 初始化声明符 | — |  |
| initializer-list constructor | 初始化列表构造函数 | 形参为 std::initializer_list<X> | 5 |
| inline expansion | 内联展开 | inline 关键字的优化提示含义 | 1 |
| inline function | 内联函数 | — | 2 |
| inout parameter | 输入输出形参 | — | 7 |
| instance | 实例 | 实例化得到的实体 | 1 |
| instantiation | 实例化 | — | 1 |
| integral type | 整数类型 | std::is_integral<> 所判定的类型 | 6 |
| linkage | 链接性 | — | A |
| lvalue | 左值 | — | 6 |
| mandatory copy elision | 强制复制省略 | C++17 起 | 5 |
| member function | 成员函数 | — | 2 |
| member function template | 成员函数模板 | — | 5 |
| member template | 成员模板 | 类成员本身是模板 | 5 |
| move semantics | 移动语义 | — | 6 |
| namespace scope | 命名空间作用域 | — | 8 |
| nested class | 嵌套类 | — | 5 |
| nondecayed | 未退化 | 按引用传递、不发生退化 | 4 |
| nontemplate overload | 非模板重载 | 用于终止递归的同名普通函数 | 4 |
| nontrivial conversion | 非平凡的转换 | 重载解析中排名较低的转换 | 1 |
| nontype template parameter | 非类型模板参数 | — | 3 |
| null-terminated string | 以空字符结尾的字符串 | — | 6 |
| observable behavior | 可观察行为 | 析构函数中执行的可见行为 | 11 |
| one-definition rule | 单一定义规则 | 缩写 ODR | A |
| out parameter | 输出形参 | — | 7 |
| out-of-class definition | 类外定义 | 静态数据成员在类外给出的定义 | 8 |
| overload resolution | 重载解析 | — | 1 |
| pack expansion | 包展开 | — | 4 |
| parameter pack | 参数包 | — | 4 |
| parser | 解析器 | — |  |
| partial specialization | 偏特化 | 又称部分特化 | 2 |
| perfect forwarding | 完美转发 | — | 6 |
| placeholder | 占位符 | std::declval 的用途描述 | 11 |
| primary template | 主模板 | — | 2 |
| primitive recursive | 原始递归 | 形容模板实例化构成的“函数式”计算 | 8 |
| prvalue | 纯右值 | 值类别之一 | 6 |
| random access iterator | 随机访问迭代器 | 概念（constraint 集合）示例 | 2 |
| raw array | 原始数组 | 区分于 std::array | 5 |
| reference collapsing | 引用折叠 | 11.2.1 | 11 |
| reference semantics | 引用语义 | 以引用（而非值拷贝）传递或返回对象 | 2 |
| reference wrapper | 引用包装器 | std::reference_wrapper<> | 7 |
| requirement | 要求 | 与 constraint（约束）并用时区分 | 6 |
| return type | 返回类型 | — | 1 |
| rvalue | 右值 | — | 6 |
| rvalue reference | 右值引用 | — | 6 |
| smart pointer | 智能指针 | 重载 operator& 的典型场合 | 11 |
| special member function | 特殊成员函数 | 默认/复制/移动构造函数、赋值运算符、析构函数 | 5 |
| specialization | 特化 | — | 2 |
| static assertion | 静态断言 | — | 8 |
| static data member | 静态数据成员 | — | 8 |
| string literal | 字符串字面量 | — | 2 |
| substitution | 替换 | — | 6 |
| substitution failure is not an error | 替换失败并非错误 | 缩写 SFINAE | 6 |
| surrogate call function | 代理调用函数 | 类类型经转换函数得到可调用的函数 | 11 |
| symbol table | 符号表 | — |  |
| template | 模板 | C++ 中的参数化实体 | 1 |
| template argument | 模板实参 | — | 1 |
| template argument deduction | 模板实参推导 | — | 1 |
| template argument list | 模板实参列表 | — | 5 |
| template parameter | 模板形参 | — | 1 |
| template parameter pack | 模板参数包 | `typename...` 形式的形参声明 | 4 |
| templated entity | 模板实体 | — | 2 |
| temporaries | 临时量 | 11.3 节标题中的完美转发对象 | 11 |
| tokenizer | 记号化器 | — |  |
| trailing return type | 尾置返回类型 | 写在 `->` 之后的返回类型 | 1 |
| translation unit | 翻译单元 | — | A |
| trivial conversion | 平凡转换 | 推导时按值形参只接受会退化的平凡转换 | 1 |
| two-phase lookup | 两阶段查找 | 名字被检查两次；区别于 two-phase translation（两阶段翻译） | 1 |
| two-phase translation | 两阶段翻译 | — | 1 |
| type alias | 类型别名 | — | 2 |
| type alias declaration | 类型别名声明 | typedef 与别名声明的统称 | 2 |
| type category | 类型类别 | — | D |
| type parameter | 类型形参 | — | 1 |
| typedef-name | typedef 名 | typedef 声明所引入的名字 | 2 |
| unevaluated operand | 未求值操作数 | decltype/sizeof 的操作数 | 11 |
| universal reference | 万能引用 | forwarding reference 的旧称（Scott Meyers 提出） | 6 |
| using declaration | using 声明 | — |  |
| value category | 值类别 | lvalue/prvalue/xvalue | 6 |
| value initialization | 值初始化 | 与零初始化（zero initialization）区分 | 5 |
| variable template | 变量模板 | C++14 起，变量本身是模板 | 5 |
| variadic base class | 可变参数基类 | 如 Overloader<Bases...> | 4 |
| variadic class template | 可变参数类模板 | 类模板接受参数包 | 4 |
| variadic deduction guide | 可变参数推导指引 | 推导指引带参数包，如 std::array 的指引 | 4 |
| variadic expression | 可变参数表达式 | 参数包出现在表达式中 | 4 |
| variadic index | 可变参数下标 | 用参数包表示下标列表 | 4 |
| variadic template | 可变参数模板 | — | 4 |
| virtual call | 虚调用 | — |  |
| xvalue | 将亡值 | 值类别之一 | 6 |
| zero initialization | 零初始化 | — | 5 |

<h2 id="g-vol-2">第2卷　深入模板</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| aggregate initialization | 聚合初始化 | 初始化器必须是花括号列表 | 15 |
| anonymous union | 匿名联合 | 其成员可视为外围类的成员 | 14 |
| argument pack | 实参包 | 替换模板参数包的一列模板实参 | 12 |
| argument-dependent lookup | 实参依赖查找 | 缩写 ADL | 13 |
| automatic instantiation | 自动实例化 | 即按需实例化 | 14 |
| base class initializer list | 基类初始化器列表 | 构造函数中 : 之后的部分 | 12 |
| binary left fold | 二元左折叠 | 形如 (value op ... op pack) | 12 |
| binary right fold | 二元右折叠 | 形如 (pack op ... op value) | 12 |
| bit field | 位域 | 其地址无法取得的成员 | 15 |
| bit-field | 位域 | 完美转发不区分位域左值 | 15 |
| braced list | 花括号列表 | 初始化列表实参，无独立类型 | 15 |
| C-style vararg function | C 风格可变参数函数 | 形参表以省略号结尾 | 15 |
| closure object | 闭包对象 | 闭包类型的一个对象，即 lambda 产生的仿函数 | 15 |
| closure type | 闭包类型 | lambda 表达式产生的唯一类类型 | 12 |
| code bloat | 代码膨胀 | 模板为大量类型实例化导致目标代码规模膨胀 | 16 |
| compilation model | 编译模型 | 确定模板在各翻译阶段含义的模型 | 14 |
| compile-time if | 编译期 if | C++17 的 if constexpr 语句 | 14 |
| concepts lite | concepts lite（精简概念） | C++11 之后新提案的早期名称 | 17 |
| Concepts TS | 概念 TS | Concepts Technical Specification | 17 |
| constexpr if | constexpr if 语句 | 关键字保留原文；代码形式为 if constexpr | 14 |
| context-free language | 上下文无关语言 | 与上下文相关语言相对 | 13 |
| conversion function template | 转换函数模板 | 如 `template<typename T> operator T&()` | 15 |
| copy-assignment operator | 拷贝赋值运算符 | — | 16 |
| copy-initialization | 拷贝初始化 | 用 `=` 进行的初始化，沿用 glossary 的 copy initialize 译法 | 15 |
| custom instantiation diagnostics | 自定义实例化诊断 | 即 static_assert 所实现的构想 | 17 |
| decomposition declaration | 分解声明 | 结构化绑定的规范用语 | 15 |
| deduced context | 推导语境 | P 中出现模板形参、因而可被推导的位置 | 15 |
| deduced nontype template argument | 推导的非类型模板实参 | C++17 | 12 |
| deduced return type | 推导返回类型 | auto 返回类型 | 12 |
| deducible context | 可推导语境 | 原文对 deduced context 的另一种表述 | 15 |
| deducible nontype parameter | 可推导的非类型形参 | 形如 `template<auto V>`，类型由实参推导 | 15 |
| deducible nontype template parameter | 可推导的非类型模板形参 | C++17 起可用于函数模板与类模板 | 15 |
| default call argument | 默认调用实参 | 函数调用实参的默认值，不参与模板实参推导 | 15 |
| default member initializer | 默认成员初始化器 | 类内成员声明处给出的初始值 | 14 |
| dependent base class | 依赖基类 | 基类由依赖名指代，非依赖名不在其中查找 | 13 |
| dependent expression | 依赖表达式 | — | 13 |
| dependent name | 依赖名 | — | 13 |
| design pattern | 设计模式 | — | 17 |
| designated initializer | 指定初始化器 | 1999 年 C 标准引入的 .field = value 初始化语法 | 17 |
| digraph | 双字符组 | 如 <: 等价于 [ | 13 |
| digraph hack | 双字符组 hack | 用 `<:` 等双字符组替代尖括号的规则 | 13 |
| direct-initialization | 直接初始化 | 考虑 explicit 构造函数与推导指引 | 15 |
| discarded branch | 被丢弃分支 | constexpr if 中未被选中的分支，不被实例化 | 14 |
| dynamic exception specification | 动态异常规范 | throw(...) 形式，C++11 弃用、C++17 移除 | 15 |
| elaborated name | 详述名 | 形如 class T 的写法 | 12 |
| elaborated-type-specifier | 详述类型说明符 | 以 class、struct、union、enum 开头的类型名 | 13 |
| ellipsis parameter | 省略号形参 | C 风格可变参数形参，重载解析中匹配最差 | 15 |
| error novel | “错误长篇小说” | 9.4 与 11.3 沿用 | 17 |
| exact match | 精确匹配 | 偏序中形参类型无需调整即可匹配 | 16 |
| exception specification | 异常规格 | 函数声明后 noexcept 之类的规格 | 14 |
| explicit function template argument | 显式函数模板实参 | 写在函数模板名之后的尖括号内 | 15 |
| explicit instantiation | 显式实例化 | — | 14 |
| explicit instantiation declaration | 显式实例化声明 | extern template 形式 | 14 |
| explicit instantiation definition | 显式实例化定义 | 不带 extern 的 template 形式 | 14 |
| explicit instantiation directive | 显式实例化指令 | template + 特化声明 | 14 |
| explicit specialization | 显式特化 | C++ 标准术语，与书中的完全特化同指 | 16 |
| exported template | 导出模板 | export template，仅 EDG 实现过 | 14 |
| first-class template | 一等模板 | 与「准模板」相对 | 12 |
| forward declaration | 前向声明 | 只有声明而无定义的声明 | 14 |
| friend declaration | 友元声明 | 授予特定函数模板或其实例特权 | 17 |
| friend function declaration | 友元函数声明 | — | 15 |
| friend name injection | 友元名字注入 | 友元声明把名字注入外围命名空间 | 13 |
| friend template | 友元模板 | 使模板的所有实例都成为某个类之友元的声明 | 12 |
| full instantiation | 完全实例化 | 不加限定时「实例化」默认指完全实例化 | 14 |
| function call operator | 函数调用运算符 | operator() | 15 |
| function-like parameter | 类函数形参 | 推导指引中形如 `(T b)` 的形参表 | 15 |
| functional-notation conversion | 函数记法转换 | 形如 `T(args)` 的类型转换 | 15 |
| generic algorithm | 泛型算法 | — | 16 |
| generic parsing | 泛型解析 | 不依赖具体实参、仅验证语法的解析 | 13 |
| greedy instantiation | 贪婪实例化 | 链接器负责剔除重复实例的方案，Borland 首创 | 14 |
| hard error | 硬错误 | 与可降级为警告的诊断相对 | 13 |
| header file | 头文件 | — | 17 |
| heterogeneous | 异构 | 异构结构与算法 | 17 |
| higher-order genericity | 高阶泛型性 | 指声明模板模板形参的能力 | 12 |
| immediate context | 立即上下文 | SFINAE 保护范围；类模板/函数模板本体、默认实参等的实例化不在其中 | 15 |
| implicit deduction guide | 隐式推导指引 | 由构造函数或构造函数模板自动生成 | 15 |
| inclusion model | 包含模型 | 模板定义放进头文件随 #include 一起进入翻译单元；当前 C++ 标准的唯一自动模型 | 14 |
| initializer list | 初始化列表 | 花括号初始化器构成的列表 | 15 |
| initializer list syntax | 初始化列表语法 | 以 {} 给出初始化，用于只能默认构造的类型 | 16 |
| injected class name | 注入类名 | 类模板内部指代当前特化的类名 | 15 |
| injection | 注入 | 向作用域注入语句或声明 | 17 |
| instantiation mechanism | 实例化机制 | 实现创建实例的外部机制，如贪婪/查询式/迭代式 | 14 |
| instantiation-dependent expression | 实例化依赖表达式 | — | 13 |
| invisible | 不可见 | 友元声明在本作用域内不参与常规查找 | 15 |
| iterated instantiation | 迭代式实例化 | Cfront 的预链接器反复补编译方案 | 14 |
| keyword arguments | 关键字实参 | Roland Hartinger 早先提出的同类扩展 | 17 |
| lazy instantiation | 惰性实例化 | 只替换真正需要的部分，参见 partial instantiation | 14 |
| linkable entity | 可链接实体 | 见第 10 章 | 14 |
| linked list | 链表 | 16.4 示例中 List 所实现的数据结构 | 16 |
| literal class type | 字面量类类型 | 可取编译期常量值的类类型（含 constexpr 计算） | 17 |
| literal operator template | 字面量运算符模板 | 形如 template<char...> int operator"" _B7() 的模板 | 15 |
| machine cycle | 机器周期 | — | 16 |
| mangled name | 改编后的名字 | 链接器据以比较模板实例等价性的符号名 | 17 |
| manual instantiation | 手动实例化 | 在单一位置显式实例化并抑制其他翻译单元 | 14 |
| maximum munch | 最长匹配 | 记号化原则：尽可能多地吃进字符 | 13 |
| member class template | 成员类模板 | 在类模板内部定义的类模板 | 12 |
| member enumeration type | 成员枚举类型 | 可在类定义体之外定义的成员之一 | 16 |
| metafunction | 元函数 | 标准元函数库 | 17 |
| module | 模块 | 17.11 节标题；ch09 已首现 | 17 |
| more specialized | 更特化 | 重载解析中偏序比较的结果 | 16 |
| name lookup | 名字查找 | — | 13 |
| nested type | 嵌套类型 | 如 Container::iterator | 15 |
| noexcept specification | noexcept 规范 | noexcept(expr) 形式的异常规范 | 15 |
| nondeduced context | 不可推导语境 | 出现于 `Q<T>::X`、`S<I+1>` 等位置的构造，不用于推导 | 15 |
| nondefining declaration | 非定义性声明 | 只声明类模板成员的特化而不给定义 | 16 |
| nondependent base class | 非依赖基类 | 基类类型不依赖模板形参，其名字为非依赖名 | 13 |
| nondependent name | 非依赖名 | — | 13 |
| nonfinal pack expansion | 非末尾包展开 | 包展开不在形参/实参列表末尾 | 17 |
| nonstatic data member | 非静态数据成员 | — | 17 |
| nontype template | 非类型模板 | 原文表述存疑，见回执 | 14 |
| null pointer constant | 空指针常量 | 整型中求值为常量零的值，如 0 | 15 |
| object code | 目标代码 | 编译器生成的目标文件中的代码 | 16 |
| object file | 目标文件 | 编译器输出、含符号标注的机器码文件 | 14 |
| on-demand instantiation | 按需实例化 | 使用模板特化时由编译器自动生成该特化，无需显式实例化指令；又称隐式实例化或自动实例化 | 14 |
| opaque type | 不透明类型 | std::meta::info 的类型 | 17 |
| overload set | 重载集合 | 参与重载解析的候选函数集合 | 16 |
| pack facilities | 包设施 | 17.10 节标题 | 17 |
| parameterization clause | 参数化子句 | 以 template<...> 引入模板声明的子句 | 12 |
| parameterized type | 参数化类型 | 函数模板声明中含模板形参的类型 P | 15 |
| parsing | 解析 | — | 13 |
| partial instantiation | 部分实例化 | 只替换声明，不替换定义 | 14 |
| partial ordering | 偏序 | — | 16 |
| partial variable template specialization | 变量模板偏特化 | 标准未正式描述其声明方式与语义，实践中可用 | 16 |
| pattern | 模式 | 包展开中被重复的类型或表达式 | 12 |
| placeholder class type | 占位符类类型 | 把类模板名用作类型占位符，只能确定为该模板的某个特化 | 15 |
| placeholder type | 占位符类型 | `auto`、`decltype(auto)` 这类由初始化器定类型的说明符 | 15 |
| placement operator new | 定位 operator new | 带额外实参的 operator new 重载 | 15 |
| point of instantiation | 实例化点 | — | 14 |
| pointer-to-member type | 成员指针类型 | 非类型模板形参允许的类型之一 | 12 |
| polymorphic dispatching | 多态分派 | — | 17 |
| prelinker | 预链接器 | 迭代式实例化中解析链接错误并触发补编译的工具 | 14 |
| preprocessing token | 预处理记号 | — | 13 |
| qualification adjustment | 限定符调整 | 调用时增删 const/volatile 等限定 | 16 |
| qualification conversion | 限定转换 | 添加 const/volatile 等限定符的转换 | 15 |
| queried instantiation | 查询式实例化 | 通过共享数据库记录已实例化特化的方案 | 14 |
| reflection | 反射 | — | 17 |
| reflective metaprogramming | 反射式元编程 | 17.9 节标题 | 17 |
| regularity | 规整性 | 单一构造涵盖所有情形的性质 | 17 |
| regularization | 规整化 | 17.7 节标题作“void 的规整化” | 17 |
| secondary point of instantiation | 次级实例化点 | 由实例化引发的额外 POI；类实体要求紧接在主 POI 之前 | 14 |
| semantic transparency | 语义透明性 | 定制实现的副作用可能与泛型版不同 | 16 |
| separation model | 分离模型 | C++98 曾提供、C++11 前被移除的另一种源码模型 | 14 |
| signature | 签名 | 决定两个函数能否共存的标识信息集合 | 16 |
| spilled inline function | 外溢的内联函数 | 未能全部内联、需在目标文件中生成副本的内联函数（存疑，见译注回执） | 14 |
| static property | 静态属性 | 第一版设想的由编译器直接支持的类型属性 | 17 |
| storage class specifier | 存储类说明符 | C++03 中 `auto` 的旧含义 | 15 |
| storage specifier | 存储说明符 | `auto` 在 C++03 中的旧义 | 15 |
| structured binding | 结构化绑定 | C++17，把对象分解为一组具名绑定 | 15 |
| study group | 研究组 | SG7 | 17 |
| synthesize | 合成 | 为偏序人为构造实参类型列表 | 16 |
| Technical Specification | 技术规范 | 缩写 TS | 17 |
| template declaration header | 模板声明头 | 以 template<...> 引入的声明头部，与 template<> 相对 | 16 |
| template specialization | 模板特化 | 第 16 章的显式特化机制 | 16 |
| template template parameter | 模板模板形参 | 12.2.3 节；C++17 前须用 class 声明 | 12 |
| template-id | 模板标识 | — | 13 |
| temploid | 准模板 | 参数化但不属于真正模板的实体（书中建议用语，尚未通行） | 12 |
| token | 记号 | 词法/语法分析的基本单位 | 13 |
| tokenization | 记号化 | 又称扫描（scanning）或词法分析（lexing） | 13 |
| transitive point of instantiation | 传递性实例化点 | 同次级实例化点 | 14 |
| transparent customization | 透明定制 | 用重载或特化替换泛型定义而不改动调用接口 | 16 |
| type-dependent expression | 类型依赖表达式 | — | 13 |
| typedef template | 「typedef 模板」 | 社区长期呼吁的特性，C++11 以别名模板实现 | 12 |
| unary left fold | 一元左折叠 | 形如 (... op pack) | 12 |
| unary right fold | 一元右折叠 | 形如 (pack op ...) | 12 |
| user-defined literal | 用户定义的字面量 | 带后缀的字面量，如 121_B7 | 15 |
| value-dependent expression | 值依赖表达式 | — | 13 |
| vararg parameter | vararg 形参 | C 风格省略号形参，与 C++11 的「可变参数」无关 | 12 |
| variable template specialization | 变量模板特化 | 可为变量模板提供替代初始化器 | 16 |
| variadic function template | 可变参数函数模板 | 对应 variadic template | 16 |
| viable candidate | 可行候选 | 重载解析中可通过转换序列匹配的候选函数 | 14 |
| viable function | 可行函数 | 经推导可匹配调用的候选 | 16 |
| working paper | 工作草案 | 标准化委员会的工作文档 | 15 |

<h2 id="g-vol-3">第3卷　模板与设计</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| abstract base class | 抽象基类 | FunctorBridge 的实现方式 | 22 |
| access control | 访问控制 | 成员可访问性是检测成员的前提 | 19 |
| accumulate | 累积 | 算法名；与标准库 std::accumulate 同名，代码中保留标识符 | 24 |
| accumulator | 累加器 | Accumulate 中兼作初始类型、保存当前结果的形参 I | 24 |
| ad hoc visitor | 特设访问者 | Alexandrescu 用 `dynamic_cast` 逐一比对派生类的访问者模式，26.7 | 26 |
| algorithm | 算法 | STL 语境：作用于容器的泛型操作 | 18 |
| algorithm specialization | 算法特化 | 为泛型算法引入更特化变体 | 20 |
| alias | 别名 | 27.3：x 与 y 是否指代同一存储 | 27 |
| aligned buffer | 对齐缓冲区 | 26.7 的 aligned buffers for in-place storage；partA 已分别使用「缓冲区」「对齐」 | 26 |
| alignment requirement | 对齐要求 | 决定 sizeof 空类的因素之一 | 21 |
| anchor | 锚点 | 为 EnableIf 预留的第三个模板形参 | 20 |
| archetype | 原型 | 28.3；概念编程文献亦译「原型类型」「范型样本」，见注 28.2 | 28 |
| array-to-pointer decay | 数组到指针的退化 | decay 的一种 | 19 |
| array-wise | 针对整个数组的 | 27.3 array-wise operations；未硬译作“逐数组” | 27 |
| associated class | 关联类 | ADL 的关联类；ch13 已用此译法 | 21 |
| baggage template | baggage 模板 | Nathan Myers 最初用语，后改称 traits | 19 |
| basis case | 基础情形 | 递归模板的终止情形；此处为 match(...) | 20 |
| bells and whistles | 花哨的附加特性 | 27.4 习语 | 27 |
| bidirectional iterator | 双向迭代器 | 介于输入迭代器与随机访问迭代器之间的迭代器类别 | 20 |
| boilerplate code | 样板代码 | 每定义一个萃取都要重复的框架代码 | 19 |
| bookkeeping data | 簿记数据 | 多态对象内用于虚函数分派、虚基类定位等的内部数据，26.4.3 | 26 |
| bounded | 有界 | 与 unbounded 相对；partA 已首现 | 18 |
| bridge | 桥接 | 本章标题用语，指在两种多态之间搭桥 | 22 |
| bridge interface | 桥接接口 | 22.3 节标题；FunctorBridge 对外提供的接口 | 22 |
| Bridge pattern | 桥接模式 | 设计模式示例，见 18.5 节 | 18 |
| call expression | 调用表达式 | decltype 的操作数形式之一 | 19 |
| catch-all case | 兜底情形 | 主模板对一般类型的匹配 | 19 |
| character traits | 字符萃取 | std::char_traits 一类 | 19 |
| class specialization | 类特化 | 20.4 节标题 | 20 |
| class template partial specialization | 类模板偏特化 | 总表见 partial specialization | 22 |
| client | 客户 | 28.4 首段：使用该模板的代码/类型 | 28 |
| code generation | 代码生成 | 23.2 节三维度之一 | 23 |
| column vector | 列向量 | 27.3 矩阵-向量乘法示例中的 x | 27 |
| common result type | 公共结果类型 | 26.5.2 节标题；与 glossary 的 common type（公共类型）相区分 | 26 |
| compile-time optimization | 编译期优化 | InsertSortedT 借 IdentityT 避免多余实例化，见 19.7.1 | 24 |
| compile-time reflection | 编译期反射 | 19.11 节，元编程的基础之一 | 19 |
| compile-time value | 编译期值 | CTValue 所表示的值，24.3 | 24 |
| complete object | 完整对象 | 非子对象的独立对象 | 21 |
| composite type category | 复合类型类别 | 由主类型类别取并集得到 | 19 |
| compound type | 复合类型 | 与 fundamental type 相对；勿与 composite type category 混淆 | 19 |
| computational completeness | 计算完备性 | 23.4 节标题；23.7 节复述 Unruh 的观察 | 23 |
| computed assignment | 计算赋值 | 指 +=、*= 等就地计算的赋值，27.1 | 27 |
| Concept Check Library | Concept Check Library（概念检查库） | Boost 组件，保留原名 | 28 |
| concept checking | 概念检查 | 28.1 小节标题 Concept Checking | 28 |
| cons cell | cons 单元 | LISP 的 cons 单元，含头部与尾部；24.5 | 24 |
| cons-style typelist | Cons 风格类型列表 | 用 Cons/Nil 递归嵌套表示的类型列表，24.5 节标题 | 24 |
| constraint subsumption | 约束包含 | 为仅 requires 子句不同的模板提供偏序 | 20 |
| container | 容器 | STL 语境：存放对象集合的线性数据结构 | 18 |
| contextual conversion | 语境转换 | 到 bool 的语境转换，C++11 随 explicit 转换运算符引入 | 20 |
| contextually converted to bool | 语境转换为 bool | 可用于 if/while/for/do、!、&&、||、?: 等语境 | 20 |
| curious mixin | 奇异混入 | 21.3.1 节标题（CRTP 化的混入） | 21 |
| curiously recurring template pattern | 奇异递归模板模式 | 缩写 CRTP | 21 |
| data member | 数据成员 | 与静态数据成员相对 | 21 |
| default initialization | 默认初始化 | 26.6 第一个 run-in 小节 | 26 |
| defaulted template argument | 带默认值的模板实参 | EnableIf 除返回类型之外的另一种安放位置 | 20 |
| delegated assignment operator | 委派的赋值运算符 | 27.4，转调 copy_to | 27 |
| deleted function | 被删除的函数 | C++11 的 = delete；照常参与重载解析 | 28 |
| dereferenceable | 可解引用 | 28.2 HasDereference 的判定目标 | 28 |
| detecting member types | 检测成员类型 | 19.6.1 节标题 | 19 |
| digital signal processor | 数字信号处理器 | 缩写 DSP | 19 |
| dimension | 维度 | 23.2 节标题的三个维度：计算、反射、生成 | 23 |
| discriminated union | 判别联合 | — | 26 |
| Discriminator | 区分器 | 保留标识符，正文只按模板名引用 | 21 |
| domination rule | 支配规则 | 虚基类名字隐藏规则，脚注 6 | 21 |
| drop-in replacement | 直接替代品（可直接替代） | 原文 drop-in replacement，22.5 首段 | 22 |
| dummy code | 哑代码 | 28.1「概念检查」小节；沿用 glossary 的 dummy → 哑 | 28 |
| dummy parameter | 哑形参 | 为使两个构造函数模板签名不同而多加的无语义形参 | 20 |
| dummy template argument | 哑模板实参 | 无名字、只用于承载替换失败的模板形参 | 19 |
| dynamic dispatch | 动态分派 | 通过虚函数进行，22.6 节 | 22 |
| dynamic polymorphism | 动态多态 | — | 22 |
| element type | 元素类型 | 容器或数组的元素类型 | 19 |
| element-wise | 逐元素 | 逐元素比较 | 25 |
| embedded domain-specific language | 嵌入式领域特定语言 | 27.4 Boost.Proto 的目标 | 27 |
| empty base class optimization | 空基类优化 | 缩写 EBCO，21.1 节 | 21 |
| empty variant | 不含值的变体 | 判别器为 0 的状态，26.4.3 | 26 |
| enabling/disabling function templates | 启用/禁用函数模板 | 20.3 节标题的说法 | 20 |
| enumeration type | 枚举类型 | 19.8.5 节 | 19 |
| executable program | 可执行程序 | 类型列表在运行期程序中的体现 | 25 |
| explicit conversion operator | 显式转换运算符 | C++11 起可用 explicit operator bool | 20 |
| expression | 表达式 | — | 27 |
| expression template | 表达式模板 | — | 27 |
| expression template node | 表达式模板节点 | A_Add/A_Mult/A_Scalar 的统称，27.2.1 | 27 |
| expression tree | 表达式树 | 27.3 运行期表示与类型中编码之别 | 27 |
| expression-testing trait | 表达式检测萃取 | 19.4.1 节所述写法，22.5 节 | 22 |
| facade | 门面 | CRTP 基类依据派生类的核心操作补全公开接口 | 21 |
| facade pattern | 门面模式 | 21.2.3 节标题；词表未收 | 21 |
| fallback | 兜底 | 重载中总能匹配的最终候选（原文 fallback） | 19 |
| feature macro | 特性宏 | 标准约定用来标明实现进度的宏，如 __cpp_lib_void_t | 19 |
| first-class support | 一等支持 | 23.7 节，委员会为元编程争取的语言级支持 | 23 |
| first/rest idiom | 首元素/其余元素惯用法 | 原文 first/rest idiom，24.2.2 | 24 |
| fixed traits | 固定萃取 | 以 traits 模板直接提供、算法内不可替换 | 19 |
| floating-point promotion | 浮点提升 | `float` 到 `double`，同上 | 26 |
| floating-point scalar type | 浮点标量类型 | — | 19 |
| forward iterator | 前向迭代器 | 迭代器类别之一 | 20 |
| full-featured typelist | 功能齐全的类型列表 | 25.3.1 节 | 25 |
| function overloading | 函数重载 | — | 20 |
| function pointer | 函数指针 | — | 22 |
| function-to-pointer decay | 函数到指针的退化 | decay 的一种 | 19 |
| generalized function pointer | 泛化函数指针 | 22.2 节标题；指 FunctionPtr 这类可存任意函数对象的类型 | 22 |
| generation | 代 | SortTracer 中记录对象经几次拷贝而与原始对象相隔 | 28 |
| generic programming | 泛型编程 | 18.6 节标题；词表未收 | 18 |
| glue | 粘合剂 | 指 STL 中连接容器与算法的迭代器 | 18 |
| guard | 守卫 | 用 EnableIf 防止模板被不满足要求的实参实例化 | 20 |
| hashing | 散列 | unordered_map 相关 | 20 |
| head | 头部 | 将类型列表拆分为头部与尾部，24.1 | 24 |
| header | 头部 | 列表的第一个元素；与「尾部」相对 | 25 |
| heterogeneous iteration | 异构迭代 | 需要动态多态的情形之一 | 18 |
| heterogeneous value list | 异构值列表 | template<auto... Values> 使各元素类型可不同，24.3.1 | 24 |
| homogeneous container | 同质容器 | 静态多态的典型适用场合 | 18 |
| homogeneous value list | 同质值列表 | CTTypelist 提供、所有元素同属一个类型的值列表，24.3 | 24 |
| hybrid effect | 混合效果 | 23.1.4 续接段（p572），指编译期定单位、运行期算值 | 23 |
| ideal loop | 理想循环 | 27.1，一个下标一次处理整个表达式 | 27 |
| identity function | 恒等函数 | Reverse 与 InsertSortedT 基础情形中“原样返回列表”的函数 | 24 |
| if-then-else | 若-则-否则 | 19.7.1 节标题；由此得名 IfThenElse 模板 | 19 |
| in-class static constant initializer | 类内静态常量初始化器 | 23.6 节，C++98 引入 | 23 |
| index | 索引 | 取第 N 个元素；24.2.1 节标题 Indexing | 24 |
| index list | 索引列表 | 装有指向另一列表下标的非类型类型列表，24.4 末（原书 25.3.4 详述） | 24 |
| index sequence | 索引序列 | index list 的另一种叫法，24.4 末 | 24 |
| inference engine | 推理引擎 | 记住断言并据以推理的程序 | 28 |
| inline wrapper function | 内联包装函数 | 包装模板以支持实参推导，如 rparam2.cpp 中的 foo() | 19 |
| input iterator | 输入迭代器 | 最弱的迭代器类别 | 20 |
| insert sorted | 有序插入 | InsertSortedT：把元素插入已有序列表的首个合适位置 | 24 |
| insertion sort | 插入排序 | 24.2.7 节 | 24 |
| instantiation-safe | 实例化安全 | 把模板所需的操作全部编码进 EnableIf 条件 | 20 |
| integral promotion | 整数提升 | `short` 到 `int`，26.6 的 variantpromote 示例 | 26 |
| integral scalar type | 整型标量类型 | — | 19 |
| interface class | 接口类 | 内嵌指针并委派调用的类 | 18 |
| intrinsic library component | 内建库组件 | 23.2 节，脚注 5 所指的 intrinsic 运算符 | 23 |
| intrinsic operator | 内建运算符 | 编译器内建，如 __is_union、__is_class | 19 |
| intrinsic support | 内建支持 | 编译器对某个萃取的直接实现 | 19 |
| iterator | 迭代器 | 容器提供、算法使用的通用粘合剂 | 18 |
| iterator adapter | 迭代器适配器 | 接受既有迭代器、暴露变换后的视图 | 21 |
| iterator category | 迭代器类别 | std::iterator_traits 的 iterator_category | 20 |
| iterator facade | 迭代器门面 | 以 IteratorFacade 为基类的门面 | 21 |
| iterator tag | 迭代器标签 | 用于标签分派；见 std::iterator_traits | 20 |
| iterator traits | 迭代器萃取 | std::iterator_traits | 19 |
| launder | 洗涤 | `std::launder()` 让编译器重新识别地址所指对象；代码中保留标识符 | 26 |
| layering | 分层 | 28.1，软件开发中层层依赖的结构 | 28 |
| literal operator | 字面量运算符 | 42_c 形式，24.3 | 24 |
| lvalue reference | 左值引用 | glossary 仅收 rvalue reference | 19 |
| machine word | 机器字 | 以 word 计的存储浪费 | 21 |
| main parameter | 主形参 | 萃取所描述的「主要」类型参数（书中用语） | 19 |
| matrix-vector multiplication | 矩阵-向量乘法 | 27.3 表达式模板不适用的一类运算 | 27 |
| member type name | 成员类型名 | 宏参数化所针对的“任意成员名” | 19 |
| memory bandwidth | 内存带宽 | 27.1 末段，限制数组运算速度的因素 | 27 |
| metafunction forwarding | 元函数转发 | 通过继承把被嵌套元函数的成员类型带出来 | 19 |
| metaprogram | 元程序 | 生成元组所存放类型的那段编译期程序 | 25 |
| metaprogramming | 元编程 | — | 23 |
| method of bisection | 二分法 | 23.3 节，即 binary search 在求根语境中的叫法 | 23 |
| mixin | 混入 | — | 21 |
| mutation | 修改 | 类型列表不允许修改（不提供可变操作），24.1 | 24 |
| mutually exclusive | 互斥 | 各变体的 EnableIf 条件须两两互斥 | 20 |
| named template argument | 具名模板实参 | 21.4 节标题 | 21 |
| never-empty guarantee | 永不空保证 | Boost.Variant 的设计目标：变体赋值后永不处于空状态；C++17 的 `std::variant` 放弃了该保证，26.7 | 26 |
| nondeleted | 未被删除的 | 指未被 = delete 的成员函数 | 19 |
| noninvasive | 非侵入式 | 19 章前已见于 18.3（partA）；此处沿用「非侵入式」 | 18 |
| nonsimple compound type | 非简单复合类型 | 类、函数、枚举类型 | 19 |
| nontemplate | 非模板 | 与模板相对的普通函数或类 | 20 |
| nonthrowing operation | 不抛出的操作 | 19.7.2 节标题 | 19 |
| nontype typelist | 非类型类型列表 | 元素为编译期值而非类型的类型列表，24.3 节标题（Nontype Typelists） | 24 |
| numeric array class | 数值数组类 | 27 章开篇 | 27 |
| offset | 偏移量 | 子对象在完整对象中的位置 | 21 |
| oracle | 神谕 | 28.5 节标题；软件测试文献亦译「测试预言」，见注 28.4 | 28 |
| orthogonal | 正交 | 策略与其他模板实参相互独立 | 19 |
| overconstrained | 过约束 | EnableIf 中规定的要求强于实际要求 | 20 |
| parameterized inheritance | 参数化继承 | 21.5 节；常被误当作 CRTP | 21 |
| parameterized traits | 参数化萃取 | 19.1.3 节标题 | 19 |
| placement new | 定位 new | 在已有存储区上构造对象的 new 形式，26.4.1 | 26 |
| plain old datatype | 普通老式数据类型 | 缩写 POD，原书给出英文全称 | 19 |
| pointer arithmetic | 指针算术 | 依赖类型大小非零 | 21 |
| pointer to member function | 成员函数指针 | 与成员指针类型（pointer-to-member type）配合使用 | 19 |
| pointer-to-data member | 指向数据成员的指针 | 安全 bool 惯用法所用 | 20 |
| poison | 毒化 | 把函数声明为 = delete，使某种用法无法通过重载解析，见注 28.3 | 28 |
| policy | 策略 | — | 18 |
| policy class | 策略类 | 通过约定接口为算法实现一条或多条策略的类 | 19 |
| policy parameter | 策略形参 | — | 19 |
| policy trait | 策略萃取 | 19.9 节标题 | 19 |
| positional interface | 位置接口 | 按 0、1、2 而非名字引用元素 | 25 |
| predicate trait | 谓词萃取 | 产生布尔值的类型萃取 | 19 |
| prefix representation | 前缀表示 | 27.2，语法树的前缀写法 | 27 |
| primary definition | 主定义 | 原文 primary definition of the template，24.2.1 | 24 |
| primary type category | 主类型类别 | 与 composite type category 相对 | 19 |
| prime number | 质数 | Primes 示例中的 2、3、5、7、11，24.3 | 24 |
| primitive operation | 基本操作 | 指 Front、PushFront、PopFront、IsEmpty，24.2.3 | 24 |
| projection iterator | 投影迭代器 | ProjectionIterator 的通用称谓 | 21 |
| property trait | 属性萃取 | 与策略萃取（policy trait）相对；19.9 节 | 19 |
| proposal | 提案 | 27.4 提交 C++ 委员会的 valarray 提案 | 27 |
| proxy iterator | 代理迭代器 | 解引用返回代理而非真正的引用 | 21 |
| pseudo-array | 伪数组 | 27.4 表达式模板所产生的“数组” | 27 |
| read-only parameter | 只读形参 | 19.9.1 节标题；指按值传入但不被修改的实参 | 19 |
| recursive case | 递归情形 | 与「基础情形」相对，24.2.1 | 24 |
| recursive inheritance | 递归继承 | MatchOverloads 借基类链条积累重载 | 20 |
| redeclaration | 重复声明 | 两个构造函数模板仅默认模板实参不同时构成重复声明 | 20 |
| reference qualifier | 引用限定符 | 函数类型上的 & 与 && | 19 |
| reference-to-const | 对 const 的引用 | 即 T const&，区别于转发引用 | 19 |
| referenceable type | 可引用类型 | 可用于 declval 返回引用的类型 | 19 |
| refinement | 细化 | 概念的继承，见附录 E | 20 |
| requires clause | requires 子句 | 概念 TS 中约束模板形参的写法；关键字保留原文 | 18 |
| restricted template expansion | 受限模板展开 | 21.2.1 节 Barton-Nackman 技巧的原名 | 21 |
| result type trait | 结果类型萃取 | 确定某个运算的结果类型 | 19 |
| rewritten candidate | 重写的候选 | C++20 由 operator<=> 生成的关系运算符候选 | 21 |
| run-time analysis oracle | 运行期分析神谕 | oracles 的全称 | 28 |
| safe bool idiom | “安全 bool”惯用法 | 以到指向数据成员指针的隐式转换模拟 bool | 20 |
| scalar | 标量 | 27.1 起；与「数组操作数」相对 | 27 |
| scientific computation | 科学计算 | 27.4 编译器厂商瞄准的市场 | 27 |
| scoped allocator | 作用域分配器 | C++11 的 std::allocator_traits 支持 | 19 |
| scoped enumeration type | 作用域枚举类型 | C++11 引入，无到整数类型的隐式转换 | 19 |
| self-assignment | 自赋值 | `v = v.get<T>()` 这类源值与目标同为一个变体的情形，26.4.3 | 26 |
| semantic constraint | 语义约束 | 与语法约束相对，难以机械验证 | 28 |
| sentinel type | 哨兵类型 | 以 char 作哨兵初始化 LargestType，24.2.2 | 24 |
| SFINAE out | 用 SFINAE 剔除 | 指通过替换失败把候选或特化排除掉 | 19 |
| SFINAE-based trait | 基于 SFINAE 的萃取 | 借助替换失败达成判定的萃取 | 19 |
| SFINAE-friendly | 对 SFINAE 友好 | 萃取在实参不满足时仍给出合法定义，使失败落入 SFINAE | 19 |
| SFINAE-friendly trait | SFINAE 友好萃取 | 萃取本身在替换失败时也不产生硬错误；见 19.4.4 节 | 19 |
| shallow instantiation | 浅层实例化 | 28.1 节标题 | 28 |
| signed integral type | 有符号整数类型 | SignedIntegralTypes 所含类型，24.1 | 24 |
| simple compound type | 简单复合类型 | 指针、引用、成员指针、数组 | 19 |
| software device | 软件装置 | 28.4 首段对 tracer 的定性 | 28 |
| split loop | 拆分循环 | 27.1 节标题；指表达式被拆到多个操作、每个操作各跑一遍循环 | 27 |
| Standard Template Library | 标准模板库 | 缩写 STL | 18 |
| state information | 状态信息 | 策略类以静态数据成员携带的状态 | 19 |
| static polymorphism | 静态多态 | 22 章开篇对照 dynamic polymorphism | 22 |
| static vtable | 静态虚表 | 以函数指针表完成构造、拷贝、查询、析构的做法，Alexandrescu 的判别联合方案，26.7 | 26 |
| structural type | 结构类型 | tuples are structural types that contain other values | 25 |
| subobject | 子对象 | 基类子对象、成员子对象 | 21 |
| subset selection | 子集选择 | 27.2.5 以整数数组作下标 | 27 |
| syntactic constraint | 语法约束 | 28.1 首段；违犯即导致编译错误 | 28 |
| tag dispatching | 标签分派 | 借重载按 TrueType/FalseType 分派实现 | 19 |
| tail | 尾部 | 与 head 相对，24.1 | 24 |
| template metaprogramming | 模板元编程 | — | 23 |
| temporary | 临时对象 | 27.1 节标题与全节；总表 ch11 作「临时量」，本章按语义用「临时对象」，见回执 | 27 |
| temporary copy elimination | 临时对象拷贝消除 | 27.1 第 1 条低效原因 | 27 |
| top-level qualifier | 顶层限定符 | 对象本身而非其指向类型的 cv 限定符 | 19 |
| trace | 追踪记录 | 追踪器对施加于其上的操作所生成的记录 | 28 |
| tracer | 追踪器 | 28.4 节标题；常兼作原型（archetype） | 28 |
| trait | 萃取 | 本章正文中的 traits 泛指萃取技术及其类，区别于词表中的 type trait（类型萃取）；首现于 19.1.2 末段 | 19 |
| trait class | 萃取类 | traits class | 20 |
| traits class | 类型萃取类 | 沿用 glossary 的 type trait → 类型萃取 | 19 |
| traits convenience | 萃取便利化 | 19.7.3 节标题 | 19 |
| traits factory | 萃取工厂 | 由实参生成检查用萃取对象的组件 | 19 |
| traits parameter | 萃取形参 | — | 19 |
| traits template | 萃取模板 | 汇集萃取的特化模板 | 19 |
| transformation trait | 变换萃取 | 对类型本身作变换（增删引用/限定符）的萃取 | 19 |
| trivial copy assignment operator | 平凡的拷贝赋值运算符 | ad hoc 类型属性的例子 | 20 |
| trivial copy constructor | 平凡的拷贝构造函数 | 其调用可替换为底层字节的简单复制；见脚注 31 | 19 |
| trivial destructor | 平凡析构函数 | 算法可据此省去析构调用 | 20 |
| trivial move constructor | 平凡的移动构造函数 | 同上 | 19 |
| tuple | 元组 | — | 25 |
| tuple algorithm | 元组算法 | 25.3 节标题中的说法 | 25 |
| tuple conversion | 元组转换 | 25.1.2 节中 Tuple 之间的转换 | 25 |
| tuple storage | 元组存储 | 25.1.1 节 | 25 |
| type classification template | 类型分类模板 | 如 SGI 的 __type_traits、Boost 的同类设施 | 19 |
| type erasure | 类型擦除 | 22.4 节标题，本章核心概念 | 22 |
| type function | 类型函数 | 以类型为实参，返回类型或常量 | 19 |
| type metaprogramming | 类型元编程 | 23.2 首段；同上 | 23 |
| type pattern | 类型模式 | 如 pointer-to-T、Array<T> | 20 |
| type predicate | 类型谓词 | 产生布尔值的类型函数 | 19 |
| type property | 类型属性 | — | 20 |
| type trait | 类型萃取 | — | 19 |
| type-constraint | type-constraint（类型约束） | C++20 中 `->` 之后须给出的概念名 | 18 |
| typelist | 类型列表 | — | 24 |
| unbound array | 未知边界数组 | 形如 T[] 的数组 | 19 |
| unbounded | 无界 | 与总表 bounded（有界）相对 | 22 |
| underconstrained | 约束不足 | EnableIf 中规定的要求弱于实际要求 | 20 |
| union type | 联合类型 | class 的对应物，不能作基类 | 21 |
| unqualified name | 非限定名 | 第 13 章已出现 | 21 |
| unwrap the recursion | 展开递归 | 把递归一层层铺开以观察各步结果（24.2.3 末尾） | 24 |
| user-defined conversion | 用户定义转换 | 构造函数与转换运算符 | 20 |
| value function | 值函数 | 与「类型函数」相对，以值为实参、返回一个值 | 19 |
| value list | 值列表 | 类名 Valuelist；代码中保留标识符，正文按语境称「值列表」 | 24 |
| value metaprogramming | 值元编程 | 23.2 首段；23.1 分片应已首现 | 23 |
| valueless_by_exception | （保留原文） | `std::variant` 因赋值抛异常而无值的状态，与本书的空变体对应，26.7 | 26 |
| variant | 变体 | 本书 `Variant` 类模板所实现的判别联合的实例；partA 正文沿用英文 variant，统稿时需统一 | 26 |
| virtual base class | 虚基类 | 21.4 节 | 21 |
| virtual inheritance | 虚继承 | 21.4 节 PolicySelector 层次 | 21 |
| virtuality | 虚函数性 | 21.3.2 节；成员函数是否为虚函数的属性 | 21 |
| visit result type | 访问结果类型 | 26.5.1 节标题 | 26 |
| visitor | 访问者 | `visit()` 接受、以活动值调用其 `operator()` 的函数对象，26.5 | 26 |
| well-formed | 良构 | 与 glossary 的 ill-formed（非良构）相对 | 19 |
| write operation | 写操作 | 27.2.5 对表达式模板结果赋值 | 27 |
| zero-size class | 零尺寸类 | 指大小为零的类，C++ 中并不存在 | 21 |

