1. 什么是copy constructor 以及when it will be called

```cpp

#include<iostream> 
#include<stdio.h> 
  
using namespace std; 
  
class Test 
{ 
public: 
   Test() {} 
   Test(const Test &t)   // <---- copy constructor
   { 
      cout<<"Copy constructor called "<<endl; 
   } 
   Test& operator = (const Test &t)  // <--- assignment operator
   { 
      cout<<"Assignment operator called "<<endl; 
   } 
}; 
  
int main() 
{ 
  Test t1, t2; 
  t2 = t1; // -- assignment called
  Test t3 = t1;  // copy constructor called, same as "Test t3(t1);" 
  return 0; 
} 
```

***
when will copy constructor be called 

1. When an object of the class is **returned by value**.
2. When an object of the class is passed (to a function) by value as an argument.
3. When **a new object** is constructed based on another object of the same class.
4. When compiler generates a temporary object.