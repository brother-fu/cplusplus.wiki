## Move Constructor

1. 能够从另一个对象中移出资源，并_destruct_该对象
2. 注意括号里都是 **class_name &&**
3. 没有返回值。
4. **if no move ctor exists**, can be binded to copy ctor, since `class_name ( const class_name & )` can bind to rvalue.

```cpp
class_name ( class_name && )	(1)	(C++11 起)
class_name ( class_name && ) = default;	(2)	(C++11 起)
class_name ( class_name && ) = delete;	(3)	(C++11 起)
```
example
```cpp
struct A
{
    std::string s;
    int k;
    A() : s("test"), k(-1) { }
    A(const A& o) : s(o.s), k(o.k) { std::cout << "move failed!\n"; }
    A(A&& o) noexcept :
           s(std::move(o.s)),       // class type 显式移动
           k(std::exchange(o.k, 0)) // non-class type 显式移动
    { }
};
```

Will be triggered in cases like
```cpp
// case 1
T t = std::move(t);
```

```cpp
// case 2
T t(std:move(tt));
```


## Move assignment

```cpp
class_name & class_name :: operator= ( class_name && )	(1)	(since C++11)
class_name & class_name :: operator= ( class_name && ) = default;	(2)	(since C++11)
class_name & class_name :: operator= ( class_name && ) = delete;	(3)	(since C++11)
```
[example](https://docs.microsoft.com/en-us/cpp/cpp/move-constructors-and-move-assignment-operators-cpp?view=vs-2017)
```cpp
   MemoryBlock& operator=(const MemoryBlock& other)
   {
      std::cout << "In operator=(const MemoryBlock&). length = "
                << other._length << ". Copying resource." << std::endl;

      if (this != &other)
      {
         // Free the existing resource.
         delete[] _data;

         _length = other._length;
         _data = new int[_length];
         std::copy(other._data, other._data + _length, _data);
      }
      return *this;
   }
```
