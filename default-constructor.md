[link](https://en.cppreference.com/w/cpp/language/default_constructor)

1. default constructor: 无需参数或者所有参数有默认值的constructor

2. user provided ctor: not implicitly declared, or **defaulted** 

3. when no user provided ctro，会declare, 但是definition 会被主动的deleted (=deleted) or 被动deleted
<br>

> when reference does not have default initializer, or const member no default constructor.
(含有**reference** / **const** member)的时候.  
> 

4. 如果没有deleted, 可能会是trivial default ctor (虽然定义了，**但是不做任何事情**)
- ctor is not user defined
- T has no virtual member function / base class
- every base / non-static member has trivial default constructor.
