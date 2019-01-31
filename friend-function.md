Friend function example

    class dumb_array {
      public:
      // ...  !!!

      friend void swap(dumb_array& first, dumb_array& second) // nothrow
      {
          // enable ADL (not necessary in our case, but good practice)
          using std::swap;

          // by swapping the members of two objects,
          // the two objects are effectively swapped
          swap(first.mSize, second.mSize);
          swap(first.mArray, second.mArray);
      }
      // ...
    };


> more to come, if you have time
https://stackoverflow.com/questions/5695548/public-friend-swap-member-function