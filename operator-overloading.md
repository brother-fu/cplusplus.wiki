1. 为什么需要overloading，让一些操作看起来简洁好多，比如数组取某个数运算, dict的操作 dict['hello']++

2. 一些常见的操作其实底下的work方式都是[operator overloading](https://blog.csdn.net/xusiwei1236/article/details/39348205)
  * 比如<string>中输出的operator overloading
```cpp
  extern template ostream& operator<<(ostream&, const char*);
```
  * 各种container里面的[] 操作
```cpp
operator[](const key_type& __k)
{
   __profcxx_map_to_unordered_map_find(this, size());
   return _Base::operator[](__k);
}
```

3. member operator / non-member operator / friend operator 的取舍, [链接](http://www.eecs.umich.edu/courses/eecs2807/generalFAQ/Operator_Overloading.html)
  * operator可以是单目或者是双目运算，
  * member operator 默认lhs(左边操作符是自己), 故而参数只有一个，否则必须是两个 
```cpp
CoinMoney operator+ (CoinMoney lhs, CoinMoney rhs)
{
CoinMoney sum;
sum.set_nickels(lhs.get_nickels() + rhs.get_nickels() );
... etc ...
return sum;
}
```
```cpp
class CoinMoney
{
... blah blah ...

CoinMoney operator+ (CoinMoney rhs) //member function
{
CoinMoney sum;
sum.nickels = nickels + rhs.nickels;
etc
return sum;
}
... blah blah ...
};
```
  * 函数调用方式
```cpp
m3 = m1 + m2;
m3 = operator+ (m1, m2);
```

   