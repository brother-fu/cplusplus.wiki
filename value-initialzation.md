[link](https://en.cppreference.com/w/cpp/language/value_initialization)
when a variable is constructed with empty **initializer**. empty () / {}

T()	(1)	
new T ()	(2)	
Class::Class(...) : member() { ... }	(3)	
T object {};	(4)	(since C++11)
T{}	(5)	(since C++11)
new T {}	(6)	(since C++11)
Class::Class(...) : member{} { ... }	(7)	(since C++11)


case 1. 如果T有用户定义的**non default** constructor: call default constructor, 如果此时**没有**default constructor, 就会跪
<br>

case 2. no default ctor or **user defined default ctor**: default intialized.
<br>

case 3. 自己的 default constructor (neither user provided nor deleted, 即是defaulted or compiler implicitly generated), 那么field 是zero-initialized.

Again: 
user provided: neither implicitly generate nor defaulted 