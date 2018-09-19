c++中常见的struct和array的用法

1. array 怎么写，回忆下right-left rule
   int f[]： f is an array of integer

2. struct 就当是一个class，一旦declare好，就能开始使用
```cpp
struct type_name {
member_type1 member_name1;
member_type2 member_name2;
member_type3 member_name3;
.
.
} object_names, array[3];   # 可以顺道把object creation 给做了
```
也可以分开
```cpp
struct product {
  int weight;
  double price;
} ;

product apple;
product banana, melon;
```
****
other data types
```cpp
typedef oldtype newtype;    # create an alias of old type
```