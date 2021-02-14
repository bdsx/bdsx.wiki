It's for the interaction with native functions 

| RawTypeId              | C Types                         | JS Types                                    |                                                                        |
|------------------------|---------------------------------|---------------------------------------------|------------------------------------------------------------------------|
| RawTypeId.Int32        | char, short, int                | number                                      |                                              |
| RawTypeId.FloatAsInt64 | long long                       | number                                      | It loses details if the integer is bigger than Number.MAX_SAFE_INTEGER |
| ❌                     | float                          | ❌                                           |                                             |
| RawTypeId.Float        | double                          | number                                      |                                              |
| RawTypeId.StringAnsi   | const char*                     | string                                      | converted with the system default encoding   |
| RawTypeId.StringUtf8   | const char*                     | string                                      | converted with the utf-8 encoding            |
| RawTypeId.StringUtf16  | const char16_t*, const wchar_t* | string                                      |                                              |
| RawTypeId.Buffer       | const void*, any pointers       | ArrayBuffer, TypedArray, DataView, *Pointer |                                              |
| RawTypeId.Bin64        | long long                       | bin64_t(string)                             | character per 16bits. total 4 characters     |
| RawTypeId.Boolean      | bool                            | boolean                                     |                                              |
| RawTypeId.JsValueRef   | JsValueRef                      | any                                         | JS value handle for chakra-core              |
| RawTypeId.Void         | void                            | void                                        | only for return type                         |
> All pointer classes are pass-able as RawTypeId.  
> C/C++ passes the structure or class as pointers if the type size is over 8 bytes.  
> if it's less or equal to 8 bytes. it's stored as one 64bit value.

# call with std::string
std::string is a class and it's needed to allocate.  
```ts
const str = new CxxStringWrapper(true); // allocate memory for std::string
str.construct(); // call the constructor of std::string
str.value = 'text'; // assign
kind_of_native_function(str);
str.destruct(); // call the destructor of std::string
```