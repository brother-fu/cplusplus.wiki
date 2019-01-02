几种常见类型：
--------- 
**Template parameter**  used in **template <>**
1. `type ... Args(optional)  //  non-type template parameter pack`      
2. `typename|class ... Args(optional)`
3. `template < parameter-list > typename(C++17)|class ... Args(optional)`
---------
**Function parameter pack** used in **function<Args ...>**
1. `Args ... args(optional)`	
---------
**Parameter pack expansion,  used inside  body of a variadic template**
1. `pattern ...`


```cpp
// 一个non-type variadic function 的例子

template <int N, int... Rest>
int max()
{
    int tmp = max<Rest...>();  //注意这里在<>里
    return N < tmp ? tmp : N;
}
std::cout << max<3, 1, 4, 2, 5, 0>() << std::endl;

```