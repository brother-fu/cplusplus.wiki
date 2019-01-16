> why: 从函数的argument（实参）推导出template argument, 
```cpp
template<typename To, typename From> To convert(From f);
void g(double d) 
{
    int i = convert<int>(d);    // calls convert<int, double>(double) <-- 这里int, double 是template argument
    char c = convert<char>(d);  // calls convert<char, double>(double)
    int(*ptr)(float) = convert; // instantiates convert<int, float>(float)
}
```
> 发生在function call / address of a function template is taken
```cpp
int(*ptr)(float) = convert; 
```
> How: function parameter与function argument对应起来
>
>    [P是template函数declare参数类型，A是实际传入的参数类型](https://en.cppreference.com/w/cpp/language/template_argument_deduction#Other_contexts)

> [非常重要]推导T的过程，A的reference永远被移除，如果P不是reference/pointer的话，cv也被移除, P的cv特性可能不在T上面反应，但是会在最终的P上面反应，具体为P为const的话，最后的应该也是const
> 即便是template,也是lvalue reference只能接收lvalue, rvalue reference 接受rvalue, 所以需要overload, 注意universal reference 是个特殊情况，T&&


### P非reference： A是数组或者函数的话，P decay成指针； A的CV特点不能保留
```CPP
template<class T> void f(T);
const int c = 13;
f(c); // P = T, A = const int, adjusted to int: deduced T = int
```
### P是cv-qualified，cv-qualified 被忽视

### P reference or pointer: 完全copy被reference的位置参数的特点，包含CV特性
```CPP
template<class... Types> void f(Types&...);  // reference 能够完整保留cv-qualification特性
 
void h(int x, float& y)
{
    const int z = x;
    f(x, y, z); // P = Types&..., A1 = x: deduced first member of Types... = int
                // 解析： P是template函数参数类型，A是实际传入的参数类型 <<<<
                // P = Types&..., A2 = y: deduced second member of Types... = float
                // P = Types&..., A3 = z: deduced third member of Types... = const int  <--- watch "const" here
                // calls f<int, float, const int>
}
```
### P是非CV-qualified rvalue reference, aka universal reference （特殊情况， perfect forwarding 基础）：
```CPP
template<class T>
int f(T&&);   

    int n1 = f(i); // argument is lvalue: calls f<int&>(int&) (special case)
    int n2 = f(0); // argument is not lvalue: calls f<int>(int&&)
```

-----
> 能推导的parameter类型

- T;
- cv-list T;
- T*;
- T&;
- T&&;
- T[integer-constant];
- class-template-name<T>;
- type(T);
- T();
- T(T);
- T type::*;
- type T::*;
- T T::*;
- T(type::*)();
- type(T::*)();
- type(type::*)(T);
- type(T::*)(T);
- T (type::*)(T);
- T (T::*)();
- T (T::*)(T);
- type[i];
- class-template-name<I>;
- TT<T>;
- TT<I>;
- TT<>;