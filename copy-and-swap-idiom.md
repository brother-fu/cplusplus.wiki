在写copy **assignment** 的时候用，copy constructor 的时候用不着，
<br>
> 为什么需要在copy assignment的时候注意这个, 以及why
> [链接](https://stackoverflow.com/questions/4172722/what-is-the-rule-of-three)

basically, copy assignment的时候有很多要注意的东西，
1. 什么时候删原来的资源 ？
2. 申请新资源(new array)失败了怎么办 **Exception**？
 

copy-and-swap idiom can get the copy during **function call for free**, you get the free copy by free

Code Example
https://gist.github.com/brother-fu/2dbe6447426eb348d2a684b529a9163a

**所以需要copy-and-swap idiom**
> 具体的实现原理是
1. 先创建一个新的instance  --> copy constructor 要ready
2. 然后swap这个instance的内容到target --> 需要一个coustom的swap function,
3. **此时不能用**`std::swap`, 因为std::swap会call copy assignment.   --> 无限循环下去

实现的例子，参见 [Link](https://stackoverflow.com/questions/3279543/what-is-the-copy-and-swap-idiom#3279550)

