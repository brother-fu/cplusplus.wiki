1. declaration must come before definition (either with include / forward declaration)

2. #include real effect check [here](http://www.goldsborough.me/c/c++/linker/2016/03/30/19-34-25-internal_and_external_linkage_in_c++/), just put the declaration into the translation unit

3. **RULE OF THUMB: can only have one definition**

4. since in c++, `int x` not only declares but also **defines** the variable, we can not use it in a header file unless we lead it with extern

5. different symbol has different default link visibility
Non-const global variables have external linkage by default
Const global variables have internal linkage by default
Functions have external linkage by default