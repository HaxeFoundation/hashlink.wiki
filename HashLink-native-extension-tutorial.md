I would like to share here my experience on how to write a C/C++ HashLink extension. My main sources of documentation were:
* The original documentation from Nicolas Cannasse: [https://github.com/HaxeFoundation/hashlink/wiki/C-API-Documentation](https://github.com/HaxeFoundation/hashlink/wiki/C-API-Documentation)

* An example found on GitHub: [https://github.com/josuigoa/hl-extension](https://github.com/josuigoa/hl-extension)

## Why creating an HashLink extension?

I see at least 2 reasons:
* Add a wrapper to an existing C/C++ library, so it can be used inside Haxe.

* Performance: HashLink is fast, HashLink/C (HL bytecodes compiled to C and then compiled natively) is faster, but a native extension is even faster. So for specific cases where performance is critical (terrain generation in a game for example), it might be a good solution.

I wrote a little benchmarck [here](https://github.com/haddock7/hashlink_benchmark) to compare performances. Here are the results:

|| Time (seconds) | Relative time |
| --- | --- | --- |
| Native | 3.88 | 1.00 |
| HashLink/C | 5.91 | 1.52 |
| HashLink | 16.76 | 4.32 |
| Native Debug | 48.16 | 12.41 |

## Create the Visual Studio project

I used Visual Studio on Windows to create my extension. First, create an empty project and change the following settings:
* Set the 'Active solution platform' to x64 in the 'Configuration Manager'. That's important, because HashLink is a 64-bits application, thus it won't load a 32 bit extension.

* Add the HashLink include directory in 'Additional Include Directories'. On my Windows, the environment variable $(HASHLINKPATH) is already defined and point to the HashLink directory. So just add `$(HASHLINKPATH)\include` for this setting.

* In the general properties, set 'Configuration Type' to be 'Dynamic Library (.dll)'.

* Not mandatory but useful, add a Post-Build command to copy the target dll to the location where is the compiled hl project, and to rename it with an hdll file extension. Here is for example the command I used: `copy $(TargetDir)$(TargetFileName) ..\$(TargetName).hdll`

## HashLink C interface file

This file should be a c file and not a c++ file, else this would cause issues when compiling with HashLink/C. 
It has to include this HashLink header:

```c
#include <hl.h>
```

It contains all the function that will be exposed to Haxe. These functions look like this:

```
HL_PRIM <return_type> <project_name>_<function_name>(<arguments>);
```
Usually, a define is used to facilitate the function naming:

```
#define HL_NAME(n) <project_name>_##n


HL_PRIM <return_type> HL_NAME(<function_name>)(<arguments>);
```
Here is an example:
```c
#define HL_NAME(n) simplex_##n

#include <hl.h>

HL_PRIM vbyte* HL_NAME(generate)(int width, int height, int seed)
{
    vbyte* buffer = hl_alloc_bytes(width * height);
    
    ...

    return buffer;
}
```

`vbyte` is a type defined in hl.h, and in this example, the function returns a memory buffer allocated by the function `hl_alloc_bytes` from the HashLink C Api (also defined in hl.h). On the Haxe side, the returned data is here an object of type `hl.Bytes` (and not `haxe.Bytes`).

The [C API Documentation](https://github.com/HaxeFoundation/hashlink/wiki/C-API-Documentation) provides a detailed list of allocation functions which work in conjunction with the Haxe garbage collector.

At the end of the c file, the exposed functions must have their signature being declared. Here is an example:
```c
DEFINE_PRIM(_BYTES, generate, _I32 _I32 _I32);
```
This macro has 3 parts:
* The returned type.

* The function name.

* The types of the arguments (separated by a space, not a comma).

The header file hl.h defines all values that can be used to define a function signature:

| Name | C/C++ equivalent |
| --- | --- |
| _VOID	| |
| _I8 | signed char |
| _I16	| signed short |
| _I32 | signed integer |
| _I64 | signed long long |
| _F32 | float |
| _F64 | double |
| _BOOL | bool |
| _BYTES | vbyte* |
| _DYN |
| _FUN(t, args) |
| _OBJ(fields) |
| _ARR |
| _TYPE |
| _REF(t) |
| _ABSTRACT(name) |
| _NULL(t) |

Note that the Haxe `Float` is a 64 bits floating number and thus corresponds to the C/C++ `double`. The Haxe `Single` corresponds to the C/C++ `float`.

If a function has no argument, then the special macro `_NO_ARG` has to be used for the third part.

## Haxe declaration

A C/C++ extension needs to have a dedicated Haxe file to declare all functions created in the extension. It looks like this:

```haxe
package ext;

@:hlNative("simplex")
class SimplexGenerator
{
    public static function generate(width : Int, height : Int, seed : Int) : hl.Bytes {return null;}
}
```
The metadata `@:hlNative("simplex")` indicates that the functions are defined in a native extension. `"simplex"` is here the name of extension set in the previous c interface file, but also this has to be the name of the compiled hdll file. However, the package and the class name can be named differently.

The class contains all functions defined in the extension, and a default function block (here `{return null;}`) needs to be defined, even if it won't be used.

## Structure as function parameter and returned value

In the previous example, the function parameters can be packed into a structure (it can be useful for example if too many parameters need to be passed to the extension). 

On the C side, the function looks like this:

```c
HL_PRIM vbyte* HL_NAME(generate)(vdynamic* build_settings)
{
    Settings settings;

    // get values of the keys "width" and "height" from the Haxe structure (C/C++ type: int, Haxe type: Int)
    settings.width = hl_dyn_geti(build_settings, hl_hash_utf8("width"), &hlt_i32);
    settings.height = hl_dyn_geti(build_settings, hl_hash_utf8("height"), &hlt_i32);

    // get the value of key "ratio" (C/C++ type: double, Haxe Type: Float)
    settings.ratio = hl_dyn_getd(build_settings, hl_hash_utf8("ratio"));
    
    ...
```
The function `hl_hash_utf8` creates an integer hashed value of a string.

To return a structure to Haxe, a dynamic variable needs to be created and filled with keys/values:

```c
HL_PRIM vdynamic* HL_NAME(build)(vdynamic* build_settings)
{
    ...

    vdynamic* obj = (vdynamic*)hl_alloc_dynobj();       // the cast is safe here as it's the way used in the HashLink standard library
    hl_dyn_setp(obj, hl_hash_utf8("map"), &hlt_bytes, map);
    hl_dyn_seti(obj, hl_hash_utf8("level"), &hlt_i32, level);

    return obj;
}
```
The [C API Documentation](https://github.com/HaxeFoundation/hashlink/wiki/C-API-Documentation) provides a list of all `hl_dyn_getXXX` and `hl_dyn_setXXX` functions.

On the Haxe side, the extension declaration becomes:
```haxe
@:hlNative("isgen")
class SimplexGenerator
{
    public static function generate(build_settings : Dynamic) : Dynamic {return null;}
}
```
However, the parameter and the returned value have a generic Dynamic type, and it can be enhanced with a type declaration for both:

```haxe
// constraint the generic type Dynamic to the type T
abstract ExtDynamic<T>(Dynamic) from T to T {}

// parameter structure
typedef BuildSettings = {
    width : Int,
    height : Int,
    ratio : Float
}

// returned structure
typedef Simplex = {
    map : hl.Bytes,
    level : Int
}

@:hlNative("isgen")
class SimplexGenerator
{
    public static function build(build_settings : ExtDynamic<BuildSettings>) : ExtDynamic<Simplex> {return null;}
}
```
Here the function parameter and the returned value are still Dynamic, but constrained to a defined structure.

## HashLink/C compilation

When the target is HashLink/C, the bytecodes are converted to plain C code. From this c code, a Visual Studio project can be created to compile it, or it can compiled directly on the command line. 

In both cases, the extension C/C++ code has to be statically linked, it won't be loaded as a dynamic dll. That's a major difference from the hashlink execution behavior.

Also, if the extension interface file is a C++ file, then the hdll will be created and properly loaded by the HashLink VM. However, it will trigger a link error with HashLink/C. C++ and C code can be mixed within the extension, but the interface file needs to be a c file.

## Extension debugging

It can be debugged as a regular dll file. For this purpose, set the following Debugging settings:
* 'Command' has to be `$(HASHLINKPATH)\hl.exe`

* Add the name of the compiled hl file in 'Command Arguments'

* Set the path of the directory where is the hl compiled file in 'Working Directory'
