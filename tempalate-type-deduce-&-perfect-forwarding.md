```cpp
//定义如下的template函数
template<typename T>
void f(T&& t);

int main()
{
    X x;
    f(x);   // 根据reference collapsing的规则，此时编译器认为 T = X&, 一个Lvalue
    f(X()); // 编译器认为 T = X&&, 一个Rvalue
}
```
https://www.justsoftwaresolutions.co.uk/cplusplus/rvalue_references_and_perfect_forwarding.html
