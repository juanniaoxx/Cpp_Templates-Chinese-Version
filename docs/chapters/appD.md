# 附录 D　标准类型工具 {#附录-d-标准类型工具}

<div class="chap-en">Appendix D · Standard Type Utilities</div>

<div class="chap-meta"><span>约 7956 字</span><span>阅读约 19 分钟</span><span>图 1 · 表 4</span></div>

> 原书章节：附录 D Standard Type Utilities（原书第 2 版，2017）  
> 术语约定：专业术语首次出现时以「中文（English）」标注，其后按附录术语表统一；C++ 关键字、标识符、标准库组件名保留原文。

!!! abstract "本附录导读"
    本附录是标准库类型工具的参考手册：

    1. **使用类型萃取**：D.1 介绍 std::integral_constant/std::bool_constant（D.1.1）与使用 traits 时的注意事项（D.1.2）。
    2. **类型类别**：D.2 分别讨论主类型类别与复合类型类别的测试。
    3. **类型属性与运算**：D.3 汇总其他类型属性、对特定操作的测试以及类型之间的关系。
    4. **类型构造**：D.4 说明如何构造新类型（移除/添加引用与限定符等）。
    5. **其他工具**：D.5–D.7 讨论其余 traits、traits 的组合以及其他标准工具。

C++ 标准库在很大程度上由模板构成，其中许多模板依赖本书所介绍并讨论的各种技术。正因如此，有若干技术被「标准化」了，其含义是：标准库定义了若干模板，用来以泛型代码实现库设施。这些**类型工具**（type utilities）——即**类型萃取**（type trait）及其他辅助设施——将在本章列出并加以讲解。

注意，有些类型萃取需要编译器支持，另一些则只用语言中已有的特性就能在库里实现（其中一部分我们在第 19 章讨论）。

## D.1 使用类型萃取 {#d1-使用类型萃取}

使用类型萃取时，一般需要包含头文件 `<type_traits>`：

```cpp
#include <type_traits>
```

接下来的用法取决于该萃取产出的是一个类型还是一个值：

- 对产出类型的萃取，可以这样访问该类型：

```cpp
typename std::trait<...>::type
std::trait_t<...>                     // 自 C++14 起
```

- 对产出值的萃取，可以这样访问该值：

```cpp
std::trait<...>::value
std::trait<...>()                     // 隐式转换到其类型
std::trait_v<...>                     // 自 C++17 起
```

例如：

*utils/traits1.cpp*

```cpp
#include <type_traits>
#include <iostream>

int main()
{
   int i = 42;
   std::add_const<int>::type c = i;      // c 的类型是 int const
   std::add_const_t<int> c14 = i;        // 自 C++14 起
   static_assert(std::is_const<decltype(c)>::value, "c should be const");

   std::cout << std::boolalpha;
   std::cout << std::is_same<decltype(c), int const>::value  // true
             << '\n';
   std::cout << std::is_same_v<decltype(c), int const>       // 自 C++17 起
             << '\n';
   if (std::is_same<decltype(c), int const>{}) {  // 隐式转换到 bool
     std::cout << "same \n";
   }
}
```

关于萃取的 `_t` 版本是如何定义的，见原书第 40 页第 2.8 节；关于萃取的 `_v` 版本是如何定义的，见原书第 83 页第 5.6 节。

!!! note "注 D.1　`_t` 与 `_v` 后缀的含义"
    `std::trait_t<...>` 是 C++14 起的别名模板，等价于 `typename std::trait<...>::type`；`std::trait_v<...>` 是 C++17 起的变量模板，等价于 `std::trait<...>::value`。二者都只是写法上的便利：`_t` 产出类型，`_v` 产出值，不能互换使用；如 D.1.2 末条所述，它们在某些元编程语境中还会带来麻烦。

### D.1.1 std::integral_constant 与 std::bool_constant {#d11-stdintegral_constant-与-stdbool_constant}

所有产出值的标准类型萃取都派生自辅助类模板 `std::integral_constant` 的某个实例：

```cpp
namespace std {
   template<typename T, T val>
   struct integral_constant {
      static constexpr T value = val;   // 该萃取的值
      using value_type = T;             // 值的类型
      using type       = integral_constant<T,val>;
      constexpr operator value_type() const noexcept {
         return value;
      }
      constexpr value_type operator() () const noexcept {  // 自 C++14 起
         return value;
      }
   };
}
```

也就是说：

- 我们可以用 `value_type` 成员查询结果值的类型。由于许多产出值的萃取都是谓词，`value_type` 往往就是 `bool`。

- 萃取类型的对象可以隐式转换到该类型萃取所产出的值的类型。

- 在 C++14（及之后），类型萃取的对象同时也是函数对象（functor，即仿函数），对它做一次「函数调用」就会得到其值。

- `type` 成员只是给出其底层的 `integral_constant` 实例。

若萃取产出布尔值，它们还可以使用[^1]

```cpp
namespace std {
    template<bool B>
    using bool_constant = integral_constant<bool, B>;  // 自 C++17 起
    using true_type  = bool_constant<true>;
    using false_type = bool_constant<false>;
}
```

这样，若某个特定性质成立，这些布尔萃取就派生自 `std::true_type`，否则派生自 `std::false_type`。这同时意味着它们相应的 `value` 成员等于 `true` 或 `false`。为结果值 `true` 与 `false` 提供彼此不同的类型，使我们能够依据类型萃取的结果进行**标签分派**（tag dispatch，见原书第 411 页第 19.3.3 节与第 467 页第 20.2 节）。

例如：

*utils/traits2.cpp*

```cpp
#include <type_traits>
#include <iostream>

int main()
{
   using namespace std;
   cout << boolalpha;

   using MyType = int;
   cout << is_const<MyType>::value << '\n';  // 打印 false

   using VT = is_const<MyType>::value_type;  // bool
   using T = is_const<MyType>::type;         // integral_constant<bool, false>
   cout << is_same<VT,bool>::value << '\n';  // 打印 true
   cout << is_same<T, integral_constant<bool, false>>::value
        << '\n';                             // 打印 true
   cout << is_same<T, bool_constant<false>>::value
        << '\n';                             // 打印 true（C++17 之前
                                             // 不合法）

   auto ic = is_const<MyType>();             // 萃取类型的对象
   cout << is_same<decltype(ic), is_const<int>>::value << '\n';  // true
   cout << ic() << '\n';                    // 函数调用（打印 false）

   static constexpr auto mytypeIsConst = is_const<MyType>{};
   if constexpr(mytypeIsConst) {    // 自 C++17 起的编译期检查 => false
      ...                           // 被丢弃的语句
   }
   static_assert(!std::is_const<MyType>{}, "MyType should not be const");
}
```

为非布尔的 `integral_constant` 特化提供彼此不同的类型，在各种元编程语境中也同样有用。参见原书第 566 页第 24.3 节对类似类型 `CTValue` 的讨论，以及第 599 页第 25.6 节中它在元组（tuple）元素访问上的用法。

### D.1.2 使用萃取时的注意事项 {#d12-使用萃取时的注意事项}

使用萃取时有几点需要注意：

- 类型萃取直接作用于类型，但 `decltype` 让我们也能测试表达式、变量与函数的性质。不过要回想一下，只有实体被不加多余括号地命名时，`decltype` 才产出该变量或函数的类型；对任何其他表达式，它产出的类型还会反映该表达式的值类别。例如：

```cpp
void foo (std::string&& s)
{
   // 检查 s 的类型：
   std::is_lvalue_reference<decltype(s)>::value     // false
   std::is_rvalue_reference<decltype(s)>::value     // true，与声明一致

   // 检查 s 作为表达式使用时的值类别：
   std::is_lvalue_reference<decltype((s))>::value   // true，s 作左值使用
   std::is_rvalue_reference<decltype((s))>::value   // false
}
```

细节见原书第 298 页第 15.10.2 节。

- 有些萃取对新手程序员而言行为可能并不直观。例子见原书第 164 页第 11.2.1 节。

- 有些萃取带有要求或**前置条件**（precondition）。违反这些前置条件会导致**未定义行为**（undefined behavior）。[^2] 例子见原书第 164 页第 11.2.1 节。

- 许多萃取要求**完整类型**（complete type，见原书第 154 页第 10.3.1 节）。为了能把它们用于**不完整类型**（incomplete type），我们有时可以引入模板来推迟其求值（细节见原书第 171 页第 11.5 节）。

- 有时逻辑运算符 `&&`、`||` 和 `!` 无法用来基于其他类型萃取定义新的类型萃取。此外，处理可能失败的萃取会成为问题，或者至少带来一些缺点。为此，标准提供了专门的萃取，让我们能从逻辑上组合布尔萃取。细节见原书第 734 页第 D.6 节。

- 标准别名模板（以 `_t` 或 `_v` 结尾）虽然常常很方便，但也有缺点，使它们在某些元编程语境中无法使用。细节见原书第 446 页第 19.7.3 节。

## D.2 主类型类别与复合类型类别 {#d2-主类型类别与复合类型类别}

我们先从测试**主类型类别**（primary type category）与**复合类型类别**（composite type category）的标准萃取讲起（见图 D.1）。[^3] 一般而言，每个类型恰好属于一个主类型类别（即图 D.1 中的白色元素）。复合类型类别则把若干主类型类别合并为更高层的概念。

<figure class="book-figure">
  <img class="zoomable" src="../../images/appD/fig-D-1.png" alt="图 D.1 主类型类别与复合类型类别。" loading="lazy" decoding="async">
  <figcaption>图 D.1　主类型类别与复合类型类别。</figcaption>
</figure>

### D.2.1 测试主类型类别 {#d21-测试主类型类别}

本节介绍用于测试给定类型之主类型类别的类型工具。对任何给定类型，这些主类型类别中恰好有一个的静态 `value` 成员求值为 `true`。[^4]

结果与该类型是否带 `const` 和/或 `volatile` 限定（即是否 cv 限定）无关。

注意，对类型 `std::size_t` 与 `std::ptrdiff_t`，`is_integral<>` 得到 `true`。对类型 `std::max_align_t`，这些主类型类别中究竟哪一个得到 `true` 属于实现细节（因此它可能是整数类型、浮点类型，也可能是类类型）。语言规定，lambda 表达式的类型是类类型（见原书第 310 页第 15.10.6 节）。因此对该类型应用 `is_class` 会得到 `true`。

| 萃取 | 效果 |
| --- | --- |
| `is_void<T>` | 类型 `void` |
| `is_integral<T>` | 整数类型（包括 `bool`、`char`、`char16_t`、`char32_t`、`wchar_t`） |
| `is_floating_point<T>` | 浮点类型（`float`、`double`、`long double`） |
| `is_array<T>` | 普通数组类型（不是类型 `std::array`） |
| `is_pointer<T>` | 指针类型（包括函数指针，但不包括指向非静态成员的指针） |
| `is_null_pointer<T>` | `nullptr` 的类型（自 C++14 起） |
| `is_member_object_pointer<T>` | 指向非静态数据成员的指针 |
| `is_member_function_pointer<T>` | 指向非静态成员函数的指针 |
| `is_lvalue_reference<T>` | 左值引用 |
| `is_rvalue_reference<T>` | 右值引用 |
| `is_enum<T>` | 枚举类型 |
| `is_class<T>` | `class`/`struct` 类型或 lambda 类型，但不是联合类型 |
| `is_union<T>` | 联合类型 |
| `is_function<T>` | 函数类型 |

*表 D.1　检查主类型类别的萃取。*

**`std::is_void<T>::value`**

- 若类型 `T` 是（cv 限定的）`void`，则得到 `true`。

- 例如：

```cpp
is_void_v<void>                 // 得到 true
is_void_v<void const>           // 得到 true
is_void_v<int>                  // 得到 false

void f();
is_void_v<decltype(f)>          // 得到 false（f 的类型是函数类型）
is_void_v<decltype(f())>        // 得到 true（f() 的返回类型是 void）
```

**`std::is_integral<T>::value`**

- 若类型 `T` 是下列（cv 限定的）类型之一，则得到 `true`：

  - `bool`

  - 字符类型（`char`、`signed char`、`unsigned char`、`char16_t`、`char32_t` 或 `wchar_t`）

  - 整数类型（`short`、`int`、`long` 或 `long long` 的有符号变体与无符号变体；其中包括 `std::size_t` 与 `std::ptrdiff_t`）

**`std::is_floating_point<T>::value`**

- 若类型 `T` 是（cv 限定的）`float`、`double` 或 `long double`，则得到 `true`。

**`std::is_array<T>::value`**

- 若类型 `T` 是（cv 限定的）数组类型，则得到 `true`。

- 回想一下，按语言规则，声明为数组的形参（无论是否带长度）实际上具有指针类型。

- 注意，类 `std::array<>` 不是数组类型，而是类类型。

- 例如：

```cpp
is_array_v<int[]>               // 得到 true
is_array_v<int[5]>              // 得到 true
is_array_v<int*>                // 得到 false

void foo(int a[], int b[5], int* c)
{
   is_array_v<decltype(a)>      // 得到 false（a 的类型是 int*）
   is_array_v<decltype(b)>      // 得到 false（b 的类型是 int*）
   is_array_v<decltype(c)>      // 得到 false（c 的类型是 int*）
}
```

- 实现细节见原书第 453 页第 19.8.2 节。

**`std::is_pointer<T>::value`**

- 若类型 `T` 是（cv 限定的）指针，则得到 `true`。

- 这包括：

  - 指向静态/全局（成员）函数的指针

  - 声明为数组（无论是否带长度）或函数类型的形参

- 这不包括：

  - 成员指针类型（例如 `&X::m` 的类型，其中 `X` 是类类型，`m` 是非静态成员函数或非静态数据成员）

  - `nullptr` 的类型 `std::nullptr_t`

- 例如：

```cpp
is_pointer_v<int>               // 得到 false
is_pointer_v<int*>              // 得到 true
is_pointer_v<int* const>        // 得到 true
is_pointer_v<int*&>             // 得到 false

is_pointer_v<decltype(nullptr)> // 得到 false

int* foo(int a[5], void(f)())
{
   is_pointer_v<decltype(a)>        // 得到 true（a 的类型是 int*）
   is_pointer_v<decltype(f)>        // 得到 true（f 的类型是 void(*)()）
   is_pointer_v<decltype(foo)>      // 得到 false
   is_pointer_v<decltype(&foo)>     // 得到 true
   is_pointer_v<decltype(foo(a,f))> // 得到 true（返回类型为 int*）
}
```

- 实现细节见原书第 451 页第 19.8.2 节。

**`std::is_null_pointer<T>::value`**

- 若类型 `T` 是（cv 限定的）`std::nullptr_t`，则得到 `true`；`std::nullptr_t` 就是 `nullptr` 的类型。

- 例如：

```cpp
is_null_pointer_v<decltype(nullptr)>   // 得到 true
void* p = nullptr;
is_null_pointer_v<decltype(p)>         // 得到 false（p 的类型不是 std::nullptr_t）
```

- 自 C++14 起提供。

**`std::is_member_object_pointer<T>::value`**

**`std::is_member_function_pointer<T>::value`**

- 若类型 `T` 是（cv 限定的）成员指针类型（例如 `int X::*`，或 `int (X::*)()`，其中 `X` 为某个类类型），则得到 `true`。

**`std::is_lvalue_reference<T>::value`**

**`std::is_rvalue_reference<T>::value`**

- 若类型 `T` 分别是（cv 限定的）左值引用类型或右值引用类型，则得到 `true`。

- 例如：

```cpp
is_lvalue_reference_v<int>       // 得到 false
is_lvalue_reference_v<int&>      // 得到 true
is_lvalue_reference_v<int&&>     // 得到 false
is_lvalue_reference_v<void>      // 得到 false
is_rvalue_reference_v<int>       // 得到 false
is_rvalue_reference_v<int&>      // 得到 false
is_rvalue_reference_v<int&&>     // 得到 true
is_rvalue_reference_v<void>      // 得到 false
```

- 实现细节见原书第 452 页第 19.8.2 节。

**`std::is_enum<T>::value`**

- 若类型 `T` 是（cv 限定的）枚举类型，则得到 `true`。作用域枚举类型与非作用域枚举类型都适用。

- 实现细节见原书第 457 页第 19.8.5 节。

**`std::is_class<T>::value`**

- 若类型 `T` 是用 `class` 或 `struct` 声明的（cv 限定的）类类型，则得到 `true`；由类模板实例化生成的这类类型同样包括在内。注意，语言保证 lambda 表达式的类型是类类型（见原书第 310 页第 15.10.6 节）。

- 对联合类型、作用域枚举类型（尽管它是以 `enum class` 声明的）、`std::nullptr_t` 以及任何其他类型，得到 `false`。

- 例如：

```cpp
is_class_v<int>                 // 得到 false
is_class_v<std::string>         // 得到 true
is_class_v<std::string const>   // 得到 true
is_class_v<std::string&>        // 得到 false

auto l1 = []{};
is_class_v<decltype(l1)>        // 得到 true（lambda 是类对象）
```

- 实现细节见原书第 456 页第 19.8.4 节。

**`std::is_union<T>::value`**

- 若类型 `T` 是（cv 限定的）`union`，则得到 `true`；由本身是联合模板的类模板实例化而生成的联合也包括在内。

**`std::is_function<T>::value`**

- 若类型 `T` 是（cv 限定的）函数类型，则得到 `true`。对函数指针类型、lambda 表达式的类型以及任何其他类型，得到 `false`。

- 回想一下，按语言规则，声明为函数类型的形参实际上具有指针类型。

- 例如：

```cpp
void foo(void(f)())
{
   is_function_v<decltype(f)>       // 得到 false（f 的类型是 void(*)()）
   is_function_v<decltype(foo)>     // 得到 true
   is_function_v<decltype(&foo)>    // 得到 false
   is_function_v<decltype(foo(f))>  // 得到 false（这里是针对返回类型）
}
```

- 实现细节见原书第 454 页第 19.8.3 节。

### D.2.2 测试复合类型类别 {#d22-测试复合类型类别}

下列类型工具判断一个类型是否归属于某个更一般的类型类别，该类别由若干主类型类别取并集而成。复合类型类别并不构成严格划分：一个类型可以同时属于多个复合类型类别（例如指针类型既是标量类型，又是复合类型）。同样，cv 限定符（`const` 与 `volatile`）在给类型归类时也不起作用。

**`std::is_reference<T>::value`**

- 若类型 `T` 是引用类型，则得到 `true`。

- 等价于：`is_lvalue_reference_v<T> || is_rvalue_reference_v<T>`

- 实现细节见原书第 452 页第 19.8.2 节。

| 萃取 | 效果 |
| --- | --- |
| `is_reference<T>` | 左值引用或右值引用 |
| `is_member_pointer<T>` | 指向非静态成员的指针 |
| `is_arithmetic<T>` | 整数类型（包括 `bool` 与字符类型）或浮点类型 |
| `is_fundamental<T>` | `void`、整数类型（包括 `bool` 与字符类型）、浮点类型，或 `std::nullptr_t` |
| `is_scalar<T>` | **标量类型**（scalar type）：整数类型（包括 `bool` 与字符类型）、浮点类型、枚举类型、指针、成员指针，以及 `std::nullptr_t` |
| `is_object<T>` | 除 `void`、函数、引用之外的任何类型 |
| `is_compound<T>` | `is_fundamental<T>` 的反面：数组、枚举、联合、类、函数、引用、指针或成员指针 |

*表 D.2　检查复合类型类别的萃取。*

**`std::is_member_pointer<T>::value`**

- 若类型 `T` 是任何成员指针类型，则得到 `true`。

- 等价于：`! (is_member_object_pointer_v<T> || is_member_function_pointer_v<T>)`

!!! note "关于 `is_member_pointer<>` 的等价式"
    原书此处印作 `! (is_member_object_pointer_v<T> || is_member_function_pointer_v<T>)`，即带否定的形式。照字面理解，它与 `is_member_pointer` 的定义恰好相反：成员指针要么指向数据成员、要么指向成员函数，二者必居其一，因此按定义应是不带否定的「或」。此处保留原文，读者按定义理解即可。

**`std::is_arithmetic<T>::value`**

- 若类型 `T` 是算术类型（`bool`、字符类型、整数类型或浮点类型），则得到 `true`。

- 等价于：`is_integral_v<T> || is_floating_point_v<T>`

**`std::is_fundamental<T>::value`**

- 若类型 `T` 是基本类型（算术类型，或 `void`，或 `std::nullptr_t`），则得到 `true`。

- 等价于：`is_arithmetic_v<T> || is_void_v<T> || is_null_pointer_v<T>`

- 等价于：`!is_compound_v<T>`

- 实现细节见原书第 448 页第 19.8.1 节中的 `IsFundaT`。

**`std::is_scalar<T>::value`**

- 若类型 `T` 是「标量」类型，则得到 `true`。

- 等价于：

```cpp
is_arithmetic_v<T> || is_enum_v<T> || is_pointer_v<T>
   || is_member_pointer_v<T> || is_null_pointer_v<T>
```

**`std::is_object<T>::value`**

- 若类型 `T` 描述的是某个对象的类型，则得到 `true`。

- 等价于：`is_scalar_v<T> || is_array_v<T> || is_class_v<T> || is_union_v<T>`

- 等价于：`! (is_function_v<T> || is_reference_v<T> || is_void_v<T>)`

**`std::is_compound<T>::value`**

- 若类型 `T` 是由其他类型复合而成的类型，则得到 `true`。

- 等价于：`!is_fundamental_v<T>`

- 等价于：

```cpp
is_enum_v<T> || is_array_v<T> || is_class_v<T> || is_union_v<T>
   || is_reference_v<T> || is_pointer_v<T> || is_member_pointer_v<T>
   || is_function_v<T>
```

## D.3 类型属性与运算 {#d3-类型属性与运算}

下一组萃取检验单个类型的其他属性，以及可能适用于它们的某些运算（例如值的交换）。

### D.3.1 其他类型属性 {#d31-其他类型属性}

**`std::is_signed<T>::value`**

- 若 `T` 是有符号算术类型（即包含负值表示的算术类型；这包括（`signed`）`int`、`float` 之类的类型），则得到 `true`。

- 对类型 `bool`，得到 `false`。

- 对类型 `char`，究竟得到 `true` 还是 `false` 由实现定义。

- 对所有非算术类型（包括枚举类型），`is_signed` 都得到 `false`。

**`std::is_unsigned<T>::value`**

- 若 `T` 是无符号算术类型（即不包含负值表示的算术类型；这包括 `unsigned int`、`bool` 之类的类型），则得到 `true`。

- 对类型 `char`，究竟得到 `true` 还是 `false` 由实现定义。

- 对所有非算术类型（包括枚举类型），`is_unsigned` 都得到 `false`。

**`std::is_const<T>::value`**

- 若该类型带 `const` 限定，则得到 `true`。

- 注意，`const` 指针的类型带 `const` 限定，而非 `const` 指针，以及对 `const` 类型的引用，都不带 `const` 限定。例如：

```cpp
is_const<int* const>::value          // 得到 true
is_const<int const*>::value          // 得到 false
is_const<int const&>::value          // 得到 false
```

- 语言规定：若元素类型带 `const` 限定，则数组本身带 `const` 限定。[^5] 例如：

```cpp
is_const<int[3]>::value              // 得到 false
is_const<int const[3]>::value        // 得到 true
is_const<int[]>::value               // 得到 false
is_const<int const[]>::value         // 得到 true
```

| 萃取 | 效果 |
| --- | --- |
| `is_signed<T>` | 有符号算术类型 |
| `is_unsigned<T>` | 无符号算术类型 |
| `is_const<T>` | 带 `const` 限定 |
| `is_volatile<T>` | 带 `volatile` 限定 |
| `is_aggregate<T>` | **聚合体类型**（aggregate type，自 C++17 起） |
| `is_trivial<T>` | 标量、**平凡**（trivial）类，或由这些类型构成的数组 |
| `is_trivially_copyable<T>` | 标量、**可平凡复制**（trivially copyable）的类，或由这些类型构成的数组 |
| `is_standard_layout<T>` | 标量、**标准布局**（standard layout）类，或由这些类型构成的数组 |
| `is_pod<T>` | 普通老式数据类型（plain old datatype，POD；即用 `memcpy()` 即可复制对象的类型） |
| `is_literal_type<T>` | 标量、引用、类，或由这些类型构成的数组（自 C++17 起弃用） |
| `is_empty<T>` | 不含数据成员、虚成员函数或虚基类的类 |
| `is_polymorphic<T>` | 含有（派生而来的）虚成员函数的类 |
| `is_abstract<T>` | 抽象类（至少含一个纯虚函数） |
| `is_final<T>` | 最终类（不允许被继承的类，自 C++14 起） |
| `has_virtual_destructor<T>` | 含虚析构函数的类 |
| `has_unique_object_representations<T>` | 值相同的任意两个对象在内存中的表示也相同（自 C++17 起） |
| `alignment_of<T>` | 等价于 `alignof(T)` |
| `rank<T>` | 数组类型的维数（或 `0`） |
| `extent<T,I=0>` | 第 `I` 维的范围（或 `0`） |
| `underlying_type<T>` | 枚举类型的底层类型 |
| `is_invocable<T,Args...>` | 可作为 `Args...` 的可调用对象使用（自 C++17 起） |
| `is_nothrow_invocable<T,Args...>` | 可作为 `Args...` 的可调用对象使用且不抛出异常（自 C++17 起） |
| `is_invocable_r<RT,T,Args...>` | 可作为 `Args...` 的可调用对象使用，并返回 `RT`（自 C++17 起） |

*表 D.3　检查类型属性的萃取。*

**`std::is_volatile<T>::value`**

- 若该类型带 `volatile` 限定，则得到 `true`。

- 注意，`volatile` 指针的类型带 `volatile` 限定，而非 `volatile` 指针，以及对 `volatile` 类型的引用，都不带 `volatile` 限定。例如：

```cpp
is_volatile<int* volatile>::value    // 得到 true
is_volatile<int volatile*>::value    // 得到 false
is_volatile<int volatile&>::value    // 得到 false
```

- 语言规定：若元素类型带 `volatile` 限定，则数组本身带 `volatile` 限定。[^6] 例如：

```cpp
is_volatile<int[3]>::value           // 得到 false
is_volatile<int volatile[3]>::value  // 得到 true
is_volatile<int[]>::value            // 得到 false
is_volatile<int volatile[]>::value   // 得到 true
```

**`std::is_aggregate<T>::value`**

- 若 `T` 是聚合体类型，则得到 `true`（聚合体要么是数组，要么是不含用户定义的、`explicit` 的或继承来的构造函数，不含私有或受保护的非静态数据成员，不含虚函数，且不含虚的、私有的或受保护的基类的类/结构体/联合）。[^7]

- 有助于判断是否需要用列表初始化。例如：

```cpp
template<typename Coll, typename... T>
void insert(Coll& coll, T&&... val)
{
   if constexpr(!std::is_aggregate_v<typename Coll::value_type>) {
      coll.emplace_back(std::forward<T>(val)...);   // 对聚合体不合法
   }
   else {
      coll.emplace_back(typename Coll::value_type{std::forward<T>(val)...});
   }
}
```

- 要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

- 自 C++17 起可用。

**`std::is_trivial<T>::value`**

- 若该类型是「平凡」类型，则得到 `true`：

  - 标量类型（整数、浮点、枚举、指针；见原书第 707 页的 `is_scalar()`）

  - 平凡类类型（不含虚函数、不含虚基类，不含（间接）用户定义的默认构造函数、拷贝/移动构造函数、拷贝/移动赋值运算符或析构函数，非静态数据成员没有初始化器，不含 `volatile` 成员，且不含非平凡成员）

  - 由这些类型构成的数组

  - 以及这些类型的 cv 限定版本

- 若 `is_trivially_copyable_v<T>` 得到 `true`，且存在平凡的默认构造函数，则得到 `true`。

- 要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

**`std::is_trivially_copyable<T>::value`**

- 若该类型是「可平凡复制」类型，则得到 `true`：

  - 标量类型（整数、浮点、枚举、指针；见原书第 707 页的 `is_scalar<>`）

  - 平凡类类型（不含虚函数、不含虚基类，不含（间接）用户定义的默认构造函数、拷贝/移动构造函数、拷贝/移动赋值运算符或析构函数，非静态数据成员没有初始化器，不含 `volatile` 成员，且不含非平凡成员）

  - 由这些类型构成的数组

  - 以及这些类型的 cv 限定版本

- 除对没有平凡默认构造函数的类类型也可能得到 `true` 之外，结果与 `is_trivial_v<T>` 相同。

- 与 `is_standard_layout<>` 不同，这里不允许 `volatile` 成员，但允许引用，各成员可以具有不同的访问权限，也可以分布在不同的（基）类中。

- 要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

**`std::is_standard_layout<T>::value`**

- 若该类型具有标准布局，则得到 `true`；标准布局例如使这种类型的值更容易与其他语言交换。

  - 标量类型（整数、浮点、枚举、指针；见原书第 707 页的 `is_scalar<>`）

  - 标准布局类类型（不含虚函数、不含虚基类、不含非静态引用成员，所有非静态成员都位于以相同访问权限定义的同一（基）类中，且所有成员本身也都是标准布局类型）

  - 由这些类型构成的数组

  - 以及这些类型的 cv 限定版本

- 与 `is_trivial<>` 相反，`volatile` 成员是允许的，引用则不被允许，成员不能具有不同的访问权限，成员也不能分布在不同的（基）类之中。

- 要求给定类型（对数组而言是基本类型）要么是完整类型（complete type，见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

**`std::is_pod<T>::value`**

- 若 `T` 是**普通老式数据类型**（plain old datatype，POD），则该萃取得到 `true`。

- 这类类型的对象，可以通过复制其底层存储来完成复制（例如使用 `memcpy()`）。

- 等同于：`is_trivial_t<T> && is_standard_layout_v<T>`

- 对下列各种情形，该萃取得到 `false`：

  - 不具备平凡的默认构造函数、拷贝/移动构造函数、拷贝/移动赋值运算符或析构函数的类
  - 具有虚成员或虚基类的类
  - 具有 `volatile` 成员或引用成员的类
  - 成员分布在不同的（基）类之中、或成员具有不同访问权限的类
  - lambda 表达式的类型（称为**闭包类型**（closure type））
  - 函数
  - `void`
  - 由上述这些类型组合而成的类型

- 该萃取要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

!!! note "译者注　`is_trivial_t` 与 `is_trivial_v`"
    原书此处写作 `is_trivial_t<T> && is_standard_layout_v<T>`。按上下文与标准库中的实际定义，POD 的条件应为 `is_trivial_v<T> && is_standard_layout_v<T>`：`_t` 后缀产出类型，`_v` 后缀产出值（见 D.1 节），而这里需要的是值。译文照原样保留原文写法。

**`std::is_literal_type<T>::value`**

- 若给定类型可作为 `constexpr` 函数的合法返回类型，则该萃取得到 `true`（这尤其排除了任何需要非平凡析构的类型）。

- 若 `T` 是**字面量类型**（literal type），则该萃取得到 `true`：

  - 标量类型（整数、浮点、枚举、指针；见原书第 707 页的 `is_scalar()`）
  - 引用
  - 这样的类类型：在每个（基）类中都至少有一个不是拷贝/移动构造函数的 `constexpr` 构造函数，在任何（基）类或成员中都没有用户定义的析构函数或虚析构函数，并且对非静态数据成员的每次初始化都是常量表达式
  - 由这类类型构成的数组

- 该萃取要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`。

- 注意，该萃取自 C++17 起被弃用，理由是「它太弱，无法在泛型代码中有意义地使用。真正需要的是能够知道某个特定的构造会产生常量初始化。」

**`std::is_empty<T>::value`**

- 若 `T` 是类类型而非联合类型，且其对象不持有任何数据，则该萃取得到 `true`。

- 若 `T` 定义为 `class` 或 `struct`，且满足下列全部条件，则该萃取得到 `true`：

  - 除了长度为 0 的位域之外，不含任何非静态数据成员
  - 不含虚成员函数
  - 不含虚基类
  - 不含非空基类

- 若给定类型是 `class`/`struct`，则该萃取要求它是完整类型（见原书第 154 页第 10.3.1 节；不完整的 `union` 也可以）。

**`std::is_polymorphic<T>::value`**

- 若 `T` 是**多态类类型**（polymorphic class type，即声明或继承了虚函数的类），则该萃取得到 `true`。

- 该萃取要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节），要么既不是 `class` 也不是 `struct`。

**`std::is_abstract<T>::value`**

- 若 `T` 是**抽象类类型**（abstract class type，即由于至少有一个纯虚成员函数而无法创建对象的类），则该萃取得到 `true`。

- 若给定类型是 `class`/`struct`，则该萃取要求它是完整类型（见原书第 154 页第 10.3.1 节；不完整的 `union` 也可以）。

**`std::is_final<T>::value`**

- 若 `T` 是 final 类类型（因声明为 `final` 而不能充当基类的类或联合），则该萃取得到 `true`。

- 对所有非类/联合类型（例如 `int`），它返回 `false`（因此，这与「可派生」之类的判断并不相同）。

- 该萃取要求给定类型 `T` 要么是完整类型（见原书第 154 页第 10.3.1 节），要么既不是 `class`/`struct` 也不是 `union`。

- 该萃取自 C++14 起可用。

**`std::has_virtual_destructor<T>::value`**

- 若类型 `T` 具有虚析构函数，则该萃取得到 `true`。

- 若给定类型是 `class`/`struct`，则该萃取要求它是完整类型（见原书第 154 页第 10.3.1 节；不完整的 `union` 也可以）。

**`std::has_unique_object_representations<T>::value`**

- 若类型 `T` 的任意两个对象在内存中都具有相同的**对象表示**（object representation），则该萃取得到 `true`。也就是说，两个相同的值总是用相同的字节值序列来表示。

- 具有该性质的对象，可以通过对其关联的字节序列做散列来得到可靠的散列值（不存在这样的风险：某些不参与对象值的位在不同场合下可能各不相同）。

- 该萃取要求给定类型是可平凡复制的（trivially copyable，见原书第 712 页第 D.3.1 节），并且要么是完整类型（见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`，要么是边界未知的数组（array of unknown bound）。

- 该萃取自 C++17 起可用。

**`std::alignment_of<T>::value`**

- 以 `std::size_t` 给出类型 `T` 的对象的**对齐值**（alignment value）（对数组而言是元素类型；对引用而言是被引用的类型）。

- 等同于：`alignof(T)`

- 该萃取在 C++11 中先于 `alignof(...)` 构造引入。不过它仍然有用，因为该萃取可以作为一个类类型被传递，而这对某些元程序来说很有用。

- 该萃取要求 `alignof(T)` 是合法表达式。

- 要得到多个类型的公共对齐，请使用 `aligned_union<>`（见原书第 733 页第 D.5 节）。

**`std::rank<T>::value`**

- 以 `std::size_t` 给出类型 `T` 的数组的**维数**（dimension）。

- 对所有其他类型，该萃取得到 `0`。

- 指针没有任何关联的维度。数组类型中未指定的边界仍然指定了一个维度。（照例，声明为数组类型的函数形参并不具有真正的数组类型，`std::array` 也不是数组类型。见原书第 704 页第 D.2.1 节。）例如：

```cpp
int a2[5][7];
rank_v<decltype(a2)>;          // 得到 2
rank_v<int*>;                  // 得到 0（不是数组）

extern int p1[];
rank_v<decltype(p1)>;          // 得到 1
```

**`std::extent<T>::value`**

**`std::extent<T, IDX>::value`**

- 以 `std::size_t` 给出类型 `T` 的数组的第一维或第 `IDX` 维的大小。

- 若 `T` 不是数组、该维度不存在，或该维度的大小未知，则该萃取得到 `0`。

- 实现细节见原书第 453 页第 19.8.2 节。

```cpp
int a2[5][7];
extent_v<decltype(a2)>;        // 得到 5
extent_v<decltype(a2),0>;      // 得到 5
extent_v<decltype(a2),1>;      // 得到 7
extent_v<decltype(a2),2>;      // 得到 0
extent_v<int*>;                // 得到 0

extern int p1[];
extent_v<decltype(p1)>;        // 得到 0
```

**`std::underlying_type<T>::type`**

- 给出枚举类型 `T` 的**底层类型**（underlying type）。

- 该萃取要求给定类型是完整类型（见原书第 154 页第 10.3.1 节）的枚举类型。对除此之外的所有其他类型，其行为未定义。

**`std::is_invocable<T, Args...>::value`**

**`std::is_nothrow_invocable<T, Args...>::value`**

- 若 `T` 可作为 `Args...` 的**可调用对象**（callable）使用，则该萃取得到 `true`（后者还保证不抛出异常）。

- 也就是说，我们可以用这些萃取来检验：能否针对 `Args...` 调用（或用 `std::invoke()` 调用）给定的可调用对象 `T`。（关于可调用对象与 `std::invoke()` 的细节，见原书第 157 页第 11.1 节。）

- 这些萃取要求所有给定类型都是完整类型（见原书第 154 页第 10.3.1 节），或（cv 限定的）`void`，或边界未知的数组。

- 例如：

```cpp
struct C {
  bool operator() (int) const {
    return true;
  }
};

std::is_invocable<C>::value          // false
std::is_invocable<C,int>::value      // true
std::is_invocable<int*>::value       // false
std::is_invocable<int(*)()>::value   // true
```

- 该萃取自 C++17 起可用。[^8]

**`std::is_invocable_r<RET_T, T, Args...>::value`**

**`std::is_nothrow_invocable_r<RET_T, T, Args...>::value`**

- 若我们可以把 `T` 作为 `Args...` 的可调用对象使用（后者还保证不抛出异常），并返回一个可转换为类型 `RET_T` 的值，则该萃取得到 `true`。

- 也就是说，我们可以用这些萃取来检验：能否针对 `Args...` 调用（或用 `std::invoke()` 调用）传入的可调用对象 `T`，并把返回值用作 `RET_T`。（关于可调用对象与 `std::invoke()` 的细节，见原书第 157 页第 11.1 节。）

- 这些萃取要求所有传入的类型都是完整类型（见原书第 154 页第 10.3.1 节），或（cv 限定的）`void`，或边界未知的数组。

- 例如：

```cpp
struct C {
  bool operator() (int) const {
    return true;
  }
};

std::is_invocable_r<bool,C,int>::value               // true
std::is_invocable_r<int,C,long>::value               // true
std::is_invocable_r<void,C,int>::value               // true
std::is_invocable_r<char*,C,int>::value              // false
std::is_invocable_r<long,int(*)(int)>::value         // false
std::is_invocable_r<long,int(*)(int),int>::value     // true
std::is_invocable_r<long,int(*)(int),double>::value  // true
```

- 该萃取自 C++17 起可用。

**`std::invoke_result<T, Args...>::value`**

**`std::result_of<T, Args...>::value`**

- 给出针对 `Args...` 调用可调用对象 `T` 时的返回类型。

- 注意二者的语法略有不同：

  - 对 `invoke_result<>`，必须把可调用对象的类型和实参的类型都作为形参传入。
  - 对 `result_of<>`，必须传入一个用相应类型写成的「函数声明」。

- 若调用不可能，则不会定义 `type` 成员，因此使用它就会出错（这可能会通过 SFINAE 把在声明中使用它的函数模板剔除掉；见原书第 131 页第 8.4 节）。

- 也就是说，我们可以用这些萃取得到：针对 `Args...` 调用（或用 `std::invoke()` 调用）给定可调用对象 `T` 时所得的返回类型。（关于可调用对象与 `std::invoke()` 的细节，见原书第 157 页第 11.1 节。）

- 这些萃取要求所有给定类型要么是完整类型（见原书第 154 页第 10.3.1 节）、要么是（cv 限定的）`void`，要么是边界未知的数组类型。

- `invoke_result<>` 自 C++17 起可用，并取代 `result_of<>`；后者自 C++17 起被弃用，因为 `invoke_result<>` 提供了一些改进，例如更简单的语法，以及允许 `T` 为抽象类型。

- 例如：

```cpp
std::string foo(int);
using R0 = typename std::result_of<decltype(&foo)(int)>::type;  // C++11
using R1 = std::result_of_t<decltype(&foo)(int)>;                // C++14
using R2 = std::invoke_result_t<decltype(foo), int>;             // C++17

struct ABC {
   virtual ~ABC() = 0;
   void operator() (int) const {
   }
};

using T1 = typename std::result_of<ABC(int)>::type;        // 错误：ABC 是抽象类型
using T2 = typename std::invoke_result<ABC, int>::type;    // 自 C++17 起可以
```

完整示例见原书第 163 页第 11.1.3 节。

### D.3.2 检验特定操作 {#d32-检验特定操作}

| 萃取 | 效果 |
| --- | --- |
| `is_constructible<T,Args...>` | 能用类型为 `Args` 的实参初始化类型 `T` |
| `is_trivially_constructible<T,Args...>` | 能用类型为 `Args` 的实参平凡地初始化类型 `T` |
| `is_nothrow_constructible<T,Args...>` | 能用类型为 `Args` 的实参初始化类型 `T`，且该操作不会抛出异常 |
| `is_default_constructible<T>` | 能在没有实参的情况下初始化 `T` |
| `is_trivially_default_constructible<T>` | 能在没有实参的情况下平凡地初始化 `T` |
| `is_nothrow_default_constructible<T>` | 能在没有实参的情况下初始化 `T`，且该操作不会抛出异常 |
| `is_copy_constructible<T>` | 能拷贝一个 `T` |
| `is_trivially_copy_constructible<T>` | 能平凡地拷贝一个 `T` |
| `is_nothrow_copy_constructible<T>` | 能拷贝一个 `T`，且该操作不会抛出异常 |
| `is_move_constructible<T>` | 能移动一个 `T` |
| `is_trivially_move_constructible<T>` | 能平凡地移动一个 `T` |
| `is_nothrow_move_constructible<T>` | 能移动一个 `T`，且该操作不会抛出异常 |
| `is_assignable<T,T2>` | 能把类型 `T2` 赋给类型 `T` |
| `is_trivially_assignable<T,T2>` | 能把类型 `T2` 平凡地赋给类型 `T` |
| `is_nothrow_assignable<T,T2>` | 能把类型 `T2` 赋给类型 `T`，且该操作不会抛出异常 |
| `is_copy_assignable<T>` | 能对 `T` 做拷贝赋值 |
| `is_trivially_copy_assignable<T>` | 能对 `T` 做平凡的拷贝赋值 |
| `is_nothrow_copy_assignable<T>` | 能对 `T` 做拷贝赋值，且该操作不会抛出异常 |
| `is_move_assignable<T>` | 能对 `T` 做移动赋值 |
| `is_trivially_move_assignable<T>` | 能对 `T` 做平凡的移动赋值 |
| `is_nothrow_move_assignable<T>` | 能对 `T` 做移动赋值，且该操作不会抛出异常 |
| `is_destructible<T>` | 能销毁一个 `T` |
| `is_trivially_destructible<T>` | 能平凡地销毁一个 `T` |
| `is_nothrow_destructible<T>` | 能平凡地销毁一个 `T`，且该操作不会抛出异常 |
| `is_swappable<T>` | 能对该类型调用 `swap()`（自 C++17 起） |
| `is_nothrow_swappable<T>` | 能对该类型调用 `swap()`，且该操作不会抛出异常（自 C++17 起） |
| `is_swappable_with<T,T2>` | 能对这两个类型调用 `swap()`，且按特定的值类别进行（自 C++17 起） |
| `is_nothrow_swappable_with<T,T2>` | 能对这两个类型调用 `swap()`，且按特定的值类别进行、该操作不会抛出异常（自 C++17 起） |

*表 D.4　检验特定操作的萃取。*

表 D.4 列出了让我们能够检验某些特定操作的类型萃取。带 `is_trivially_`... 的形式还会额外检查为该对象、成员或基类所调用的所有（子）操作是否都是平凡的（既不是用户定义的，也不是虚的）。带 `is_nothrow_`... 的形式还会额外检查被调用的操作是否保证不抛出异常。注意，所有 `is_..._constructible` 检验都意味着相应的 `is_..._destructible` 检验。例如：

*utils/isconstructible.cpp*

```cpp
#include <iostream>

class C {
  public:
    C() {  // 默认构造函数没有 noexcept
    }
    virtual ~C() = default; // 使 C 成为非平凡类型
};

int main()
{
  using namespace std;
  cout << is_default_constructible_v<C> << '\n';            // true
  cout << is_trivially_default_constructible_v<C> << '\n';  // false
  cout << is_nothrow_default_constructible_v<C> << '\n';    // false
  cout << is_copy_constructible_v<C> << '\n';               // true
  cout << is_trivially_copy_constructible_v<C> << '\n';     // true
  cout << is_nothrow_copy_constructible_v<C> << '\n';       // true
  cout << is_destructible_v<C> << '\n';                     // true
  cout << is_trivially_destructible_v<C> << '\n';           // false
  cout << is_nothrow_destructible_v<C> << '\n';             // true
}
```

由于定义了虚构造函数，所有操作都不再是平凡的。而且因为我们定义了一个没有 `noexcept` 的默认构造函数，它可能抛出异常。其余所有操作默认都保证不抛出异常。

!!! note "译者注　虚构造函数？"
    原文此处说「定义了虚构造函数」（virtual constructor），但紧邻其上的代码定义的是虚析构函数 `virtual ~C() = default;`。C++ 中并不存在虚构造函数，把 `C` 变成非平凡类型的正是这个虚析构函数。译文照原文保留了这一说法。

**`std::is_constructible<T, Args...>::value`**

**`std::is_trivially_constructible<T, Args...>::value`**

**`std::is_nothrow_constructible<T, Args...>::value`**

- 若类型 `T` 的对象可以用类型由 `Args...` 给出的实参初始化（不使用非平凡操作，或保证不抛出异常），则该萃取得到 `true`。也就是说，下列写法必须合法：[^9]

```cpp
T t(std::declval<Args>()...);
```

- 值为 `true` 意味着该对象可以相应地销毁（即 `is_destructible_v<T>`、`is_trivially_destructible_v<T>` 或 `is_nothrow_destructible_v<T>` 得到 `true`）。

- 这些萃取要求所有给定类型要么是完整类型（见原书第 154 页第 10.3.1 节）、要么是（cv 限定的）`void`，要么是边界未知的数组。

- 例如：

```cpp
is_constructible_v<int>                              // true
is_constructible_v<int,int>                          // true
is_constructible_v<long,int>                         // true
is_constructible_v<int,void*>                        // false
is_constructible_v<void*,int>                        // false
is_constructible_v<char const*,std::string>          // false
is_constructible_v<std::string,char const*>          // true
is_constructible_v<std::string,char const*,int,int>  // true
```

- 注意，`is_convertible` 对源类型与目标类型的顺序要求正好相反。

**`std::is_default_constructible<T>::value`**

**`std::is_trivially_default_constructible<T>::value`**

**`std::is_nothrow_default_constructible<T>::value`**

- 若类型 `T` 的对象可以在没有任何初始化实参的情况下初始化（不使用非平凡操作，或保证不抛出异常），则该萃取得到 `true`。

- 分别等同于 `is_constructible_v<T>`、`is_trivially_constructible_v<T>` 或 `is_nothrow_constructible_v<T>`。

- 值为 `true` 意味着该对象可以相应地销毁（即 `is_destructible_v<T>`、`is_trivially_destructible_v<T>` 或 `is_nothrow_destructible_v<T>` 得到 `true`）。

- 这些萃取要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节）、要么是（cv 限定的）`void`，要么是边界未知的数组。

**`std::is_copy_constructible<T>::value`**

**`std::is_trivially_copy_constructible<T>::value`**

**`std::is_nothrow_copy_constructible<T>::value`**

- 若类型 `T` 的对象可以通过复制另一个 `T` 类型的值来创建（不使用非平凡操作，或保证不抛出异常），则该萃取得到 `true`。

- 若 `T` 不是**可引用类型**（referenceable type）（即（cv 限定的）`void`，或用 `const`、`volatile`、`&` 和/或 `&&` 限定的函数类型），则该萃取得到 `false`。

- 在 `T` 是可引用类型的前提下，分别等同于 `is_constructible<T,T const&>::value`、`is_trivially_constructible<T,T const&>::value` 或 `is_nothrow_constructible<T,T const&>::value`。

- 要查明 `T` 的对象能否由 `T` 类型的右值拷贝构造，请使用 `is_constructible<T,T&&>`，等等。

- 值为 `true` 意味着该对象可以相应地销毁（即 `is_destructible_v<T>`、`is_trivially_destructible_v<T>` 或 `is_nothrow_destructible_v<T>` 得到 `true`）。

- 这些萃取要求给定类型要么是完整类型（见原书第 154 页第 10.3.1 节）、要么是（cv 限定的）`void`，要么是边界未知的数组。

例如：

```cpp
is_copy_constructible_v<int>                    // 得到 true
is_copy_constructible_v<void>                   // 得到 false
is_copy_constructible_v<std::unique_ptr<int>>   // 得到 false
is_copy_constructible_v<std::string>            // 得到 true
is_copy_constructible_v<std::string&>           // 得到 true
is_copy_constructible_v<std::string&&>          // 得到 false
```

```cpp
// 与之对照：
is_constructible_v<std::string,std::string>     // 得到 true
is_constructible_v<std::string&,std::string&>   // 得到 true
is_constructible_v<std::string&&,std::string&&> // 得到 true
```

**`std::is_move_constructible<T>::value`**、**`std::is_trivially_move_constructible<T>::value`**、**`std::is_nothrow_move_constructible<T>::value`**

- 若可由类型 `T` 的右值创建类型 `T` 的对象，则得到 `true`（不使用非平凡操作，或能保证不抛出异常）。

- 若 `T` 不是**可引用类型**（referenceable type，即可用于让 `declval` 返回引用的类型），则得到 `false`；所谓不是可引用类型，指 `T` 是（cv 限定的）`void`，或是带 `const`、`volatile`、`&` 和/或 `&&` 限定的函数类型。

- 在 `T` 是可引用类型的前提下，分别等同于 `is_constructible<T,T&&>::value`、`is_trivially_constructible<T,T&&>::value` 或 `is_nothrow_constructible<T,T&&>::value`。

- 值为 `true` 意味着该对象可以相应地销毁（即 `is_destructible_v<T>`、`is_trivially_destructible_v<T>` 或 `is_nothrow_destructible_v<T>` 得到 `true`）。

- 注意，要判断移动构造函数是否抛出异常，只能直接对类型 `T` 的对象调用它，别无他法。仅让该构造函数是 `public` 且未被删除还不够；还要求相应的类型不是抽象类（抽象类的引用或指针则没有问题）。

- 实现细节见原书第 443 页第 19.7.2 节。

- 例如：

```cpp
is_move_constructible_v<int>                    // 得到 true
is_move_constructible_v<void>                   // 得到 false
is_move_constructible_v<std::unique_ptr<int>>   // 得到 true
is_move_constructible_v<std::string>            // 得到 true
is_move_constructible_v<std::string&>           // 得到 true
is_move_constructible_v<std::string&&>          // 得到 true
```

```cpp
// 与之对照：
is_constructible_v<std::string,std::string>     // 得到 true
is_constructible_v<std::string&,std::string&>   // 得到 true
is_constructible_v<std::string&&,std::string&&> // 得到 true
```

!!! note "注 D.3.2　`is_copy_constructible_v<std::string&&>` 为何得到 `false`"
    把 `T` 取作 `std::string&&` 时，`is_copy_constructible<T>` 检验的是 `is_constructible<T,T const&>`，其中 `T const&` 经引用折叠成为 `std::string&`，即左值引用；而 `T` 本身是右值引用。用左值去初始化右值引用并不合法，于是结果为 `false`。这并不意味着 `std::string` 不可拷贝：同一类型上的 `is_move_constructible` 检验的是 `is_constructible<T,T&&>`，右值引用可由右值初始化，故得到 `true`。

**`std::is_assignable<TO,FROM>::value`**、**`std::is_trivially_assignable<TO,FROM>::value`**、**`std::is_nothrow_assignable<TO,FROM>::value`**

- 若类型 `FROM` 的对象可以赋值给类型 `TO` 的对象，则得到 `true`（不使用非平凡操作，或能保证不抛出异常）。

- 要求给定的类型要么是**完整类型**（complete type，见原书第 154 页第 10.3.1 节），要么是（cv 限定的）`void`，要么是未知边界的数组（array of unknown bound）。

- 注意，若第一个类型是非引用、非类类型，`is_assignable_v<>` 总是得到 `false`，因为这类类型产生纯右值（prvalue）。也就是说，语句 `42 = 77;` 并不合法。而对类类型，只要有合适的赋值运算符，右值也可以被赋值（这缘于一条老规则：可以对类类型的右值调用非 `const` 成员函数）。[^10]

- 注意，`is_convertible` 中源类型与目标类型的顺序与此相反。

- 例如：

```cpp
