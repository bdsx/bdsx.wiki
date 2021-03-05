```
VoidPointer - No access methods.
├ StaticPointer - Has access methods.
│ ├ MantleClass - Has access methods. Has define/abstract.
│ ├ NativePointer - Has access methods. Has reading/writing methods. the movable pointer.
│ └ AllocatedPointer - Has access methods. Allocated itself with the size.
└ PrivatePointer - Has access methods but protected. (the same class with StaticPointer actually)
　 └ NativeClass - Has access methods but protected. Has define/abstract. (the same class with MantleClass actually)
```

Pointer classes are the wrapper of real C/C++ pointer.  
Pointers are can access any address of memory. so it's unsafe functions.  
### VoidPointer - The root class of all pointer
it does not provide access methods.  
### StaticPointer - The pointer with access methods.
It provides access methods on the static address.
### PrivatePointer - StaticPointer but protected
It's the same class as StaticPointer. `StaticPointer === PrivatePointer` is true.  
but methods of PrivatePointer are defined as protected  
### AllocatedPointer - StaticPointer with pre-allocation
It will allocate memory itself.  
optimized than `malloc`.  
no need to call `free`, memory is allocated at once with the wrapper class.  
### NativePointer - extends of StaticPointer but moveable.
Movable(Other pointers have the static address)  
It has similar methods with PMMP's BinaryStream.  
but there is no bound check. You can read it over and over. till occurring access violation.  
[PMMP's-BinaryStream-vs-bdsx's-NativePointer](https://github.com/karikera/bdsx/wiki/PMMP's-BinaryStream-vs-bdsx's-NativePointer)
### NativeClass - extends of PrivatePointer. the class with native fields
access methods are protected.
### MantleClass - extends of StaticPointer. NativeClass but public
It's the same class as NativeClass. 'NativeClass === MantleClass' is true.  
access methods are public.
