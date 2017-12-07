When you `#include <hl.h>` you get access to various HashLink API calls that can be used to implement bindings.

The full source is available [here](https://github.com/HaxeFoundation/hashlink/blob/master/src/hl.h)

You can look at various examples on how it is used in [standard library](https://github.com/HaxeFoundation/hashlink/tree/master/src/std) and [additional libraries](https://github.com/HaxeFoundation/hashlink/tree/master/libs)

A few additional notes are following.

# Memory allocation

You can allocate different kind of memory in HashLink:

- `hl_gc_alloc_noptr(size)` allows you to allocate "opaque" memory that should not contain any pointer. It is used for example for string representation or numerical arrays / binary data. It will not be scanned by garbage collector.

- `hl_gc_alloc_raw(size)` allocates memory that might contains HashLink pointers. For instance an array of 4 HL values. Please note that storing non memory pointers inside this memory (int or doubles for example) might have them mistaken for actual pointers to values in HL memory heap, creating false-positive memory leaks.

- `hl_gc_alloc_finalizer(size)` similar to hl_gc_alloc_noptr but the first pointer in the memory should be a `void finalize( void * )` function that will be called (unless NULL) when the memory block gets garbage collected. This can be useful to automatically release some underlying resources (closing files, deleting C++ objects, etc.) when it's no longer reachable from Haxe code.

- `hl_gc_alloc(type,size)` this allocate memory for a given type. The first pointer in memory will store the `hl_type*` that will help the garbage collector scan its content. You rarely have to use this as objects are usually allocated on Haxe side.

