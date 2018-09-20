rvalue reference seems to have more sematics than what I have thought.

as per [link](http://www.drdobbs.com/cpp/c11-uniqueptr/240002708)

```cpp
//Move semantics will be used automatically any place you create an rvalue reference. For example, returning a 
//unique_ptr from a function doesn't require any special code to **move**:
return q;
```
In [rvalue Reference Introduction](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2027.html), 