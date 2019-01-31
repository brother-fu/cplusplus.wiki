在写copy **assignment** 的时候用，copy constructor 的时候用不着，
<br>
> 为什么需要在copy assignment的时候注意这个, 以及why
> [链接](https://stackoverflow.com/questions/4172722/what-is-the-rule-of-three)

basically, copy assignment的时候有很多要注意的东西，
1. 什么时候删原来的资源 ？
2. 申请新资源(new array)失败了怎么办 ？

**所以需要copy-and-swap idiom**

实现的例子，参见 [Link](https://stackoverflow.com/questions/3279543/what-is-the-copy-and-swap-idiom#3279550)

