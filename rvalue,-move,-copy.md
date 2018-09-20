rvalue reference seems to have more sematics than what I have thought.

as per [link](http://www.drdobbs.com/cpp/c11-uniqueptr/240002708)

```cpp
//Move semantics will be used automatically any place you create an rvalue reference. For example, returning a 
//unique_ptr from a function doesn't require any special code to **move**:
return q;
```
In [rvalue Reference Introduction](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2027.html), 


***
[move constructor](https://en.cppreference.com/w/cpp/language/move_constructor):
1. 函数的声明类型
   - [explicit] class_name ( class_name && )
   - [implicit] compiler 会自动帮你生成如果你没有定义 copy constructor & copy assignment & destructor && move assignment
   - [force declare] class_name ( class_name && ) = default;	
   - [force not declare] class_name ( class_name && ) = delete;

2. 函数的调用触发
> The move constructor is typically called when an object is initialized (by direct-initialization or copy-initialization) from rvalue (xvalue or prvalue) (until C++17)xvalue (since C++17) of the same type, including
```cpp
T a = std::move(b); or T a(std::move(b)); //initialization
f(std::move(a)); // function argument, 此时的函数declare是** pass by value**
return a; //function return, 此时函数的声明是**return by value**
```
3. 多个constructor 函数时候的触发优先级
> If both copy and move constructors are provided and no other constructors are viable, overload resolution selects the move constructor if the argument is an rvalue of the same type (an xvalue such as the result of **std::move** or a prvalue such as a **nameless temporary** (until C++17)), and selects the copy constructor if the argument is an lvalue

rvalue: 值没有具体的memory，只是在寄存器上面又一个数，但是没有对应的memory的位置
比如function(), 或者是std:move()

4. 