## virtual加到base class member的作用：

1. 当object用base 表示时（**pointer / reference**）, method resolution 能够resolve 到derived 相应的method上面去（base virtual member being overriden），
2. base member没有virtual的话，如果用base reference, 就会call base的method 而不是derived class的.

```
#include <iostream>
struct B {
    virtual void f(int) { std::cout << "B::f\n"; }
    void g(char)        { std::cout << "B::g\n"; }
    void h(int)         { std::cout << "B::h\n"; }
 protected:
    int m; // B::m is protected
    typedef int value_type;
};
 
struct D : B {
    using B::m; // D::m is public
    using B::value_type; // D::value_type is public
 
    using B::f;
    void f(int) { std::cout << "D::f\n"; } // D::f(int) overrides B::f(int)
    using B::g;
    void g(int) { std::cout << "D::g\n"; } // both g(int) and g(char) are visible
                                           // as members of D
    using B::h;
    void h(int) { std::cout << "D::h\n"; } // D::h(int) hides B::h(int)
};
 
int main()
{
    D d;
    B& b = d;
 
//    b.m = 2; // error, B::m is protected
    d.m = 1; // protected B::m is accessible as public D::m
    b.f(1); // calls derived f()
    d.f(1); // calls derived f()
    d.g(1); // calls derived g(int)
    d.g('a'); // calls base g(char)
    b.h(1); // calls base h()  -----> 要点1
    d.h(1); // calls derived h()   ----> 要点2
}
```

## using 的作用
1.  introduce namespace members into other **namespaces and block scopes**
2.  _**introduce base class members into derived class definitions (包括 constructor哦 ！)**_ 
    - 如果derived class 也定义了那个member, 会override(base virtual member) or overshadow
    - 如果derived class 没有定义那个member， 能直接用
3. 在derived class的visibility 由using定义的地方决定，而不是base class里面定义的visibility决定