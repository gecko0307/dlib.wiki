### 1. Why this project has the same name as [Dlib for C++](http://dlib.net/)?
Coincidence. dlib for D has no connection to Dlib for C++. Note: Dlib for C++ is usually written in title case, so it is suggested to write dlib for D in lowercase for less confusion. Also lowercase version looks nicer :3

### 2. Why not `@nogc` or `betterC`?

For historical and compatibility reasons. Core parts of dlib were written in 2011, long before `@nogc`. Initially we used GC, and later added support for GC-free programming style under the same API (such as `SuperImage` interface). 

Strict independence from Phobos and GC, which is what ensured by `betterC` and `@nogc`, is not the goal of this project, and never was. If you need it (e.g, for embedded systems, ARM, WebASM, etc.), dlib probably is not for you.

### 3. Why `DynamicArray` and `String` don't use struct destructors to free the memory?

Struct destructors are very dangerous and should be avoided. They are called when a struct leaves a visibility scope, but this is not always expected when using structs. Since they live on a stack, they should keep their state when copied by value. Invalidating them at scope exit breaks copying by value. Struct destructors are called implicitly and can't be controlled by the user. Consequiently, they are not what their name implies, and they should not be used to deallocate memory. 