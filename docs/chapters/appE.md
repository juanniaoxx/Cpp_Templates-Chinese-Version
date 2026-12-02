# 附录 E　概念 {#附录-e-概念}

<div class="chap-en">Appendix E · Concepts</div>

<div class="chap-meta"><span>约 4325 字</span><span>阅读约 10 分钟</span><span>无图表</span></div>

> 原书章节：附录 E Concepts（原书第 2 版，2017）  
> 术语约定：专业术语首次出现时以「中文（English）」标注，其后按附录术语表统一；C++ 关键字、标识符、标准库组件名保留原文。

!!! abstract "本附录导读"
    本附录介绍 C++20 的概念（concepts）：

    1. **使用概念**：E.1 说明如何在模板声明中施加概念约束。
    2. **定义概念**：E.2 介绍 concept 定义的语法与要点。
    3. **基于约束的重载**：E.3 讨论按约束重载，以及约束包含（E.3.1）与约束和标签分派的配合（E.3.2）。
    4. **概念技巧**：E.4 给出测试概念、控制概念粒度与二进制兼容性方面的建议。

多年来，C++ 语言的设计者们一直在探索如何约束模板的形参。例如，对于我们那个原型式的 `max()` 模板，我们希望一开始就声明：凡是不能用小于运算符比较的类型，都不应调用它。另一些模板则可能要求：只能用合法的「迭代器」类型（这里的「合法」有某种形式化定义），或者合法的「算术」类型（它可能比内建算术类型的集合更宽泛）来实例化。

**概念**（concept）是对一个或多个模板形参的一组具名**约束**（constraint）。在 C++11 尚在制定之时，人们曾为它设计过一套非常丰富的概念体系，但把该特性整合进语言规范最终耗费了委员会过多的资源，那一版概念也就被从 C++11 中去掉了。其后一段时间，有人提出了该特性的另一种设计，看起来它最终会以某种形式进入语言。事实上，就在本书付印之前，标准化委员会投票决定把这一新设计并入 C++20 的草案。本附录介绍这套较新设计的主要组成要素。

在本书正文中，我们已经讨论过概念的动机并展示了它的一些应用：

- 第 6.5 节（原书第 103 页）说明了如何用要求与概念来限定一个构造函数：仅当模板形参可转换为字符串时才启用它（以免把一个构造函数误当作拷贝构造函数使用）。

- 第 18.4 节（原书第 377 页）展示了如何用概念来规定并要求「用于表示几何对象的类型」所应满足的约束。

## E.1 使用概念 {#e1-使用概念}

先来看如何在客户代码中使用概念（所谓客户代码，指定义模板的代码，它不一定定义那些施加于模板形参之上的概念）。

**处理要求**

下面是我们惯用的双形参 `max()` 模板，只不过给它加上了一个约束：

```cpp
template<typename T> requires LessThanComparable<T>
T max(T a, T b) {
  return b < a ? a : b;
}
```

唯一新增的东西就是 requires 子句

```cpp
requires LessThanComparable<T>
```

它假定我们此前已经声明过——多半是通过包含某个头文件——概念 `LessThanComparable`。

这样的概念是一个**布尔谓词**（Boolean predicate，即产生 `bool` 类型值的表达式），其求值结果是常量表达式。这一点很重要，因为约束是在编译期求值的，因而不会给生成的代码带来任何开销：这个受约束的模板所生成的代码，与我们别处讨论过的无约束版本一样快。

当我们试图使用这个模板时，只有在 requires 子句求值完毕并得出 `true` 之后，它才会被实例化。若求值为 `false`，就可能报出错误，说明是哪一部分要求没有满足（或者，也可能选中另一个不违反这些要求的匹配重载模板）。

requires 子句不必用概念来表达（尽管这样做是好习惯，而且往往能给出更好的诊断）：任何布尔常量表达式都可以用。例如，正如第 6.5 节（原书第 103 页）所讨论的，下面这段代码确保某个模板构造函数不会被当作拷贝构造函数使用：

```cpp
class Person
{
  private:
    std::string name;
  public:
    template<typename STR>
    requires std::is_convertible_v<STR,std::string>
    explicit Person(STR&& n)
     : name(std::forward<STR>(n)) {
        std::cout << "TMPL-CONSTR for '" << name << "'\n";
    }
    ...
};
```

这里，不使用具名概念（见 E.2 节，原书第 742 页）可能是合适的，因为这个**特设**（ad hoc）布尔表达式（此处用的是类型萃取）

```cpp
std::is_convertible_v<STR,std::string>
```

被用来解决「模板构造函数可能取代拷贝构造函数被使用」这一问题。如何组织概念与约束，仍是 C++ 社区积极探索的领域，并且很可能随时间演进；但大家似乎普遍认同一点：概念应当反映代码的**含义**，而不是它**能否编译**。

**处理多个要求**

上面的例子只有一个要求，但要求不止一个的情形并不少见。例如，可以设想一个 `Sequence` 概念，用来描述由元素值构成的序列（与标准中的同名概念一致）；再设想一个模板 `find()`，给定一个序列和一个值，返回指向该值在该序列中首次出现处的迭代器（如果存在的话）。该模板可以定义如下：

```cpp
template<typename Seq>
  requires Sequence<Seq> &&
           EqualityComparable<typename Seq::value_type>
typename Seq::iterator find(Seq const& seq,
                            typename Seq::value_type const& val)
{
  return std::find(seq.begin(), seq.end(), val);
}
```

这里，任何对该模板的调用都会先逐一检查每个要求，只有所有要求都得出 `true` 时，该模板才可能被选中用于该调用并被实例化（当然，前提是重载解析没有因为其他原因丢弃它，比如另一个模板是更好的匹配）。

也可以用 `||` 表达「择一」的要求。这种写法很少需要，也不应随意使用，因为 requires 子句中过度使用 `||` 运算符可能拖累编译资源（也就是让编译明显变慢）。不过在某些场合它确实很方便。例如：

```cpp
template<typename T>
  requires Integral<T> ||
           FloatingPoint<T>
T power(T b, T p);
```

单个要求也可以涉及多个模板形参，而单个概念也可以表达作用于多个模板形参的谓词。例如：

```cpp
template<typename T, typename U>
  requires SomeConcept<T, U>
auto f(T x, U y) -> decltype(x+y)
```

由此可见，概念可以在各类型形参之间施加关系。

**单个要求的简写形式**

为减轻 requires 子句在记法上的负担，当约束每次只涉及一个形参时，可以使用一种语法上的捷径。用上面那个受约束的 `max()` 模板的声明来演示这种简写，也许最为直观：

```cpp
template<LessThanComparable T>
T max(T a, T b) {
  return b < a ? a : b;
}
```

这在功能上等价于前面 `max()` 的定义。不过，重新声明一个受约束的模板时，必须使用与原始声明相同的形式（在这个意义上，它是功能等价，而非等价）。

对 `find()` 模板中的两个要求之一，我们也可以使用同样的简写：

```cpp
template<Sequence Seq>
  requires EqualityComparable<typename Seq::value_type>
typename Seq::iterator find(Seq const& seq,
                            typename Seq::value_type const& val)
{
  return std::find(seq.begin(), seq.end(), val);
}
```

同样，对于序列类型而言，这与前面 `find()` 模板的定义等价。

## E.2 定义概念 {#e2-定义概念}

概念很像类型为 `bool` 的 `constexpr` 变量模板，只是其类型并不显式写出：

```cpp
template<typename T> concept LessThanComparable = ... ;
```

这里的「...」也许可以换成一个表达式，它使用各种萃取来判断类型 `T` 是否确实可用 `<` 运算符比较；但概念提案提供了一个简化此事的工具：**requires 表达式**（requires expression，它有别于上文所述的 requires 子句）。该概念的完整定义可能长这样：

```cpp
template<typename T>
concept LessThanComparable = requires(T x, T y) {
  { x < y } -> bool;
};
```

注意 requires 表达式可以带一个可选的形参列表：这些形参永远不会被实参替换，而应视为一组「哑变量」（dummy variables），可在 requires 表达式的主体中用来表达要求。此例中只有一个这样的要求，由下面的短语表达

```cpp
{ x < y } -> bool;
```

这种语法意味着：(a) 表达式 `x` `<` `y` 在 SFINAE 意义上必须合法；(b) 该表达式的结果必须可转换为 `bool`。在这种形式的短语中，可以在 `->` 记号之前插入关键字 `noexcept`，以表达「花括号中的表达式应当已知不抛异常」（即把 `noexcept(...)` 施加于该表达式，结果应为 `true`）。若不需要这一转换约束，短语中隐含转换的部分（即 `->` 类型）可以整个省略；若只须检查表达式是否合法，连花括号也可以去掉，于是短语就化简为一个表达式。例如，

```cpp
template<typename T>
concept Swappable = requires(T x, T y) {
  swap(x, y);
};
```

requires 表达式还可以表达对**关联类型**（associated type）的需求。考虑前面假设的 `Sequence` 概念：除了要求 `seq.begin()` 这类表达式合法之外，它还要求存在相应的序列迭代器类型。这可以表达如下：

```cpp
template<typename Seq>
concept Sequence = requires(Seq seq) {
  typename Seq::iterator;
  { seq.begin() } -> Seq::iterator;
  ...
};
```

于是，短语 `typename type;` 表达的是「该类型存在」这一要求（这称为**类型要求**（type requirement））。此例中必须存在的类型是概念模板形参的一个成员，但情况未必总是如此。例如，我们可以改为要求存在类型 `IteratorFor<Seq>`，用下面这条要求短语即可做到：

```cpp
typename IteratorFor<Seq>;
```

上面的 `Sequence` 概念定义说明：把这些短语一个接一个地列出来，就能把它们组合起来。还有第三类要求短语，即只是调用另一个概念。例如，假定我们已经有一个概念，它刻画的是「迭代器」这一观念。我们希望自己的 `Sequence` 概念不仅要求 `Seq::iterator` 是一个类型，还要求该类型满足 `Iterator` 概念的约束。这可以表达如下：

```cpp
template<typename Seq>
concept Sequence = requires(Seq seq) {
  typename Seq::iterator;
  requires Iterator<typename Seq::iterator>;
  { seq.begin() } -> Seq::iterator;
  ...
};
```

也就是说，我们可以直接在 requires 表达式中加入 requires 子句（这类短语称为**嵌套要求**（nested requirement））。

## E.3 基于约束的重载 {#e3-基于约束的重载}

暂时假定我们已经定义了概念 `IntegerLike<T>` 与 `StringLike<T>`，并决定编写模板来打印满足其中任一概念的类型的值。可以这样做：

```cpp
template<IntegerLike T> void print(T val);  // #1
template<StringLike T> void print(T val);   // #2
```

要不是约束不同，这两个声明所声明的是同一个模板。然而，约束是模板签名的一部分，因而使这两个模板能在重载解析中被区分开。具体说来，如果两个模板都被认定为可行候选，而只有模板 `#1` 的约束得到满足，那么重载就会选中约束得到满足的那个模板。例如，假定 `int` 满足 `IntegerLike`、`std::string` 满足 `StringLike`，反之不成立：

```cpp
int main()
{
  print(1);      // 选中模板 #1
  print("1"s);   // 选中模板 #2
}
```

可以设想一种既像字符串、又支持类整数计算的类型。例如，若 `"6"_NS` 与 `"7"_NS` 是该类型的两个字面量，则把这两个字面量相乘所得的值应与 `"42"_NS` 相同。这样的类型可能同时满足 `IntegerLike` 与 `StringLike`，因此像 `print("42"_NS)` 这样的调用将有二义性。

### E.3.1 约束包含 {#e31-约束包含}

我们最初讨论「以约束区分的函数模板重载」时，涉及的约束都预期大体上互斥。例如在 `IntegerLike` 与 `StringLike` 的例子中，我们可以设想出同时满足这两个概念的类型，但我们预期这种情形足够罕见，以至于重载的 `print` 模板仍然有用。

然而，也存在一些概念集合，它们从不互斥，但其中一个「包含」另一个。这方面的经典例子是标准库的迭代器类别：输入迭代器、前向迭代器、双向迭代器、随机访问迭代器，以及 C++17 中的**连续迭代器**（contiguous iterator）。[^1]

假设我们有 `ForwardIterator` 的定义：

```cpp
template<typename T>
  concept ForwardIterator = ...;
```

那么「更细化」的概念 `BidirectionalIterator` 可以定义如下：

```cpp
template<typename T>
  concept BidirectionIterator =
    ForwardIterator<T> &&
    requires (T it) {
      { --it } -> T&
    };
```

!!! note "注 E.1　原书的拼写"
    原书此处把这个概念名拼作 `BidirectionIterator`（比 `BidirectionalIterator` 少一个 `a`），而正文其他位置均作 `BidirectionalIterator`；代码按原书原样保留。

也就是说，我们在前向迭代器已提供的能力之上，再加上施用前缀 `operator--` 的能力。

现在考虑 `std::advance()` 算法（我们称之为 `advanceIter()`），用受约束的模板分别针对前向迭代器与双向迭代器进行重载：

```cpp
template<ForwardIterator T, typename D>
  void advanceIter(T& it, D n)
  {
    assert(n >= 0);
    for (; n != 0; --n) { ++it; }
  }

template<BidirectionalIterator T, typename D>
  void advanceIter(T& it, D n)
  {
    if (n > 0) {
      for (; n != 0; --n) { ++it; }
    } else if (n < 0) {
      for (; n != 0; ++n) { --it; }
    }
  }
```

用一个普通的前向迭代器（即不是双向迭代器）调用 `advanceIter()` 时，只有第一个模板的约束得到满足，重载解析是直截了当的：选中第一个模板。然而，双向迭代器会同时满足两个模板的约束。在这种情形下，若重载解析没有其他依据偏好某个候选，它就会偏好其约束包含了另一候选约束的那个候选，反之则不然。包含的精确定义略微超出了本入门附录的范围，但知道下面这点就够了：若约束 `C2<Ts...>` 的定义中要求约束 `C1<Ts...>` 以及额外的约束（即用 `&&` 连接），则前者包含后者。[^2] 显然，在我们的例子中 `BidirectionalIterator<T>` 包含 `ForwardIterator<T>`，因此用双向迭代器调用时会优先选中第二个 `advanceIter()` 模板。

### E.3.2 约束与标签分派 {#e32-约束与标签分派}

回想第 20.2 节（原书第 467 页），我们曾用标签分派来解决 `advanceIter()` 算法的重载问题。那种方法可以相当优雅地融入受约束的模板。例如，输入迭代器与前向迭代器无法通过其语法接口区分开。于是我们可以转而借助标签，用一个来定义另一个：

```cpp
template<typename T>
  concept ForwardIterator =
    InputIterator<T> &&
    requires {
      typename std::iterator_traits<T>::iterator_category;
      is_convertible_v<std::iterator_traits<T>::iterator_category,
                       std::forward_iterator_tag>;
    };
```

这样一来，`ForwardIterator<T>` 就包含了 `InputIterator<T>`，于是现在就可以为这两个迭代器类别分别提供受约束的重载模板了。

## E.4 概念使用建议 {#e4-概念使用建议}

尽管人们对 C++ 概念的钻研已有多年，实验性实现也以某种形式存在了十多年，但关于它们的广泛经验才刚刚开始积累。我们希望本书未来的版本能就「如何设计受约束的模板库」提供更多实用指导。不过在此之前，我们先给出三点观察。

### E.4.1 测试概念 {#e41-测试概念}

概念是合法的常量表达式形式的布尔谓词。因此，给定概念 `C` 以及一些以该概念为模型的类型 `T1`、`T2`……，我们可以用静态断言把这一观察写出来：

```cpp
static_assert(C<T1, T2, ...>, "Model failure");
```

因此，在设计概念时，建议同时设计一些以此方式测试它们的简单类型。这包括那些把概念所蕴含的要求推到边界的类型，用来回答如下问题：

- 接口和（或）算法是否需要拷贝和（或）移动被建模类型的对象？

- 哪些转换是可接受的？又需要哪些转换？

- 模板所假定的基本操作集合是否唯一？例如，它能否用 `*=`，或者用 `*` 与 `=` 来运作？这里，**原型**（archetype）的概念（见第 28.3 节，原书第 655 页）同样有用。

### E.4.2 概念粒度 {#e42-概念粒度}

随着概念成为 C++ 语言的一部分，人们自然会想构建「概念的库」，正如当年类库与模板库一经可用，人们就着手构建它们一样。与其他库一样，人们也自然会想以各种方式对概念分层。我们简要讨论过迭代器类别的例子，而设想在它们旁边再建一套「范围类别」（range categories）、并在其上再建「序列概念」等等，也并非多大的跳跃。

另一方面，我们可能很想把上述所有概念都建在「基本语法」概念之上。例如，可以设想：

```cpp
template<typename T, typename U>
  concept Addable =
    requires (T x, U y) {
      x + y;
    }
```

然而并不推荐这样做，因为它是一个没有明确语义内涵的概念，形形色色的类型都会满足它。例如，当 `T` 与 `U` 都是 `std::string` 时它成立，当一个类型是指针、另一个是整数类型时它也成立，当然算术类型更是不在话下。然而在这三种情形中，`Addable` 的含义根本不同（分别是拼接、迭代器位移，以及各种算术加法）。因此，引入这样的概念，等于给自己的库配上模糊的接口，还很可能触发古怪的二义性。

相反，概念最好用来建模问题域中真实存在的语义概念。有纪律地这样做，必定会改善我们库的整体设计，因为它会为客户所见的接口带来一致性与清晰性。当年标准模板库（Standard Template Library，STL）被加入 C++ 标准库时，情形正是如此。尽管当时并没有语言层面的「概念」可用，它的设计却处处体现着概念的思路（如迭代器及迭代器层次），接下来的事就都成了历史。

### E.4.3 二进制兼容性 {#e43-二进制兼容性}

有经验的 C++ 程序员都知道：某些实体（尤其是函数与成员函数）被编译成低级机器码时，会关联一个名字，这个名字把实体的声明名与其类型和作用域组合起来。这个名字通常称为该实体的**改编后的名字**（mangled name），目标代码链接器正是用它来解析对该实体的引用（例如来自其他目标文件的引用）。例如，定义如下的函数

```cpp
namespace X {
  void f() {}
}
```

其改编后的名字在 Itanium C++ ABI [ItaniumABI] 中是 `_ZN1X1fEv`（该编码中的字母 `X` 与 `f` 分别来自命名空间名与函数名）。

改编后的名字在一个程序中不能「冲突」。因此，如果两个函数有可能共存于同一个程序中，它们改编后的名字就必须不同。这反过来意味着，约束必须编码进函数名（因为除了约束与函数体之外处处相同的模板特化，可能出现在不同的翻译单元中）。考虑下面两个翻译单元：

```cpp
#include <iostream>

template<typename T>
concept HasPlus = requires (T x, T y) {
  x+y;
};

template<typename T> int f(T p) requires HasPlus<T> {
  std::cout << "TU1\n";
}

void g();

int main() {
 f(1);
 g();
}
```

和

```cpp
#include <iostream>

template<typename T>
concept HasMult = requires (T x, T y) {
  x*y;
};

template<typename T> int f(T p) requires HasMult<T> {
  std::cout << "TU2\n";
}

template int f(int);

void g() {
 f(2);
}
```

这个程序必须输出

```text
TU1
TU2
```

这意味着 `f()` 的两个定义必须以不同方式改编。[^3]

[^1]: 连续迭代器是 C++17 引入的随机访问迭代器的一种细化。没有为它新增 `std::contiguous_iterator_tag`，因为若改换标签，那些依赖 `std::random_access_iterator_tag` 的既有算法就不再会被选中。

[^2]: 提交标准化审议的规范比这里所说的要稍强一些。它把约束分解为若干「原子成分」（其中包括 requires 表达式的各个部分）构成的集合，再分析这些集合，看其中一个是否明显是另一个的真子集。

[^3]: 众所周知，GCC 7.1 中概念的实验性实现在这方面是有缺陷的。
