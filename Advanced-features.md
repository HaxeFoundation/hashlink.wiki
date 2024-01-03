While HashLink is a high level virtual machine, it is highly compatible with C code as it follows C standard for data layout and functions calls.

## Structs

One thing that HashLink does is that each class instance starts with `hl_type*` type information that allows to know what object this pointer represents, do reflection, etc.

But if you want to directly be able to call C functions from HashLink you might need to be able to define structures like C `struct`. This can be done by using the `@:struct` Haxe metadata and as a result it will omit the type information at the beginning of the data.

So the following Haxe struct:

```haxe
@:struct class Point {
   var x : Float;
   var y : Float;
}
```

Is exactly equivalent to C:

```c
struct _Point {
  double x;
  double y;
};
typedef struct _Point *Point;
```

Please note that struct are still always passed as reference and not as value to function calls so it's always a pointer on the struct in terms of C.

As a consequence, when a struct needs to be passed as a Dynamic or stored into an Array, a small vdynamic* wrapper will be allocated each time in order to store both the data and the type information.

=== Packed struct

To-do

=== C Array

To-do

=== Prefetch

To-do 

=== Assembly

To-do


