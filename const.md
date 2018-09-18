It also works with pointers but one has to be careful where ‘const’ is put as that determines whether the pointer or what it points to is constant. For example,

`const int * Constant2`
declares that Constant2 is a variable pointer to a constant integer and

`int const * Constant2`
is an alternative syntax which does the same, whereas

`int * const Constant3`
declares that Constant3 is constant pointer to a variable integer and

`int const * const Constant4`
declares that Constant4 is constant pointer to a constant integer. 
***
**Basically ‘const’ applies to whatever is on its immediate left (other than if there is nothing there in which case it applies to whatever is its immediate right).**