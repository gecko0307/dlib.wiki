### 1. Why not `@nogc` or `betterC`?

For compatibility reasons. We support GC-compatible and GC-free programming styles under one unified API, which consequently can't be constrained as `@nogc`. Strict independence from Phobos and GC, which is what ensured ny `betterC` or `@nogc`, is not the goal of this project. dlib provides manual memory allocators, but it doesn't prevent you from using GC.
dlib also uses Phobos, which is not `betterC` compatible. If you want strict independence of druntime (e.g, for embedded systems, ARM, WebASM, etc.), dlib probably is not for you.

### 2. Why `DynamicArray` and `String` don't use struct destructors to free the memory?

Struct destructors are very dangerous and should be avoided. They are called when a struct leaves a visibility scope, but this is not always expected when using structs. Since they live on a stack, they should keep their state when copied by value. Invalidating them at scope exit breaks copying by value. Struct destructors are called implicitly and can't be controlled by the user. Consequiently, they are not what their name implies, and they should not be used to deallocate memory. 