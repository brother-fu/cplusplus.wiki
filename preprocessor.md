![](https://cdncontribute.geeksforgeeks.org/wp-content/uploads/preprocessors.png)




***
一图胜千言，preprocessor 是在compile 之前进行的操作
所有的preprocessor 都用# 开头

## There are 4 main types of preprocessor directives:

1. Macros
```cpp
#define LIMIT 5 
```
> There is no ";" at the end

***
2. File Inclusion  （**相当make sense, #include, 把外面的定义pull进来，不然就没法compile了）**
```cpp
#include <iostream> 
```
```cpp
#include "xx/xx.h"
```
> There is no ";" at the end
***

3. Conditional Compilation
```cpp
#ifdef macro_name
    statement1;
    statement2;
    statement3;
    .
    .
    .
    statementN;
#endif
```
4. Other directives
