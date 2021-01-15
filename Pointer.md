Pointer classes are the wrapper of real C/C++ pointer.  
Pointers are can access any address of memory. so it's unsafe functions.  
There are 4 pointer classes bdsx has.  
### VoidPointer
it does not provide access methods.  
### StaticPointer  
It provides access methods on the static address.
### PrivatePointer  
It's the same class as StaticPointer. `StaticPointer === PrivatePointer` is true.  
but methods of PrivatePointer are defined as protected  
### AllocatedPointer
It will allocate memory itself. 
optimized than `malloc`. 
no need to call `free`, memory is allocated at once with the wrapper class.
### NativePointer
Movable(Other pointers don't change address itself)  
It has similar methods with PMMP's BinaryStream  
[PMMP's-BinaryStream-vs-bdsx's-NativePointer](https://github.com/karikera/bdsx/wiki/PMMP's-BinaryStream-vs-bdsx's-NativePointer)
