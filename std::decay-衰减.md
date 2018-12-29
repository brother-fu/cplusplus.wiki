> Simply put, decay<T>::type is the identity type-transformation except if T is an array type or a reference to a function type. In those cases the decay<T>::type yields a pointer or a pointer to a function, respectively.

**一般的type不变，但是把array 或者 是函数的reference改变**
1. array --> pointer
2. function --> pointer to function

example:
```cpp
template <class T1, class T2> 
inline pair< typename decay<T1>::type, typename decay<T2>::type > // 但是又能够足够有效率，不会被infer成数组
make_pair(T1&& x, T2&& y)  //我们需要这个来方便的forward参数 -------------- A
{ 
    return pair< typename decay<T1>::type, 
                 typename decay<T2>::type >(std::forward<T1>(x), 
                                            std::forward<T2>(y)); 
}
```
参见 
1. [c++ type 种类](https://en.cppreference.com/w/cpp/language/type)
2. [Template argument deduction](https://en.cppreference.com/w/cpp/language/template_argument_deduction)