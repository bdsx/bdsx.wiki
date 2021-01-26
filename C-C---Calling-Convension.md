This document is for `makefunc.js`

### This Call
If the function is called with this in C++, will pass the `this` pointer at the first argument
```cxx
void This::hello(int world); // C++
void hello(This* this, int world); // LowLevel
```

### Returning the class or the structure
If the function returns a class or a structure in C/C++, will pass the pointer for returning at the first argument
```cxx
// returning the class
std::string hello(int world); // C++
std::string* hello(std::string* out, int world); // LowLevel

// returning the class with this
std::string This::hello(int world); // C++
std::string* hello(This* this, std::string* out, int world); // LowLevel
```
std::string will construct in the function. it does not need to initialize before calling.