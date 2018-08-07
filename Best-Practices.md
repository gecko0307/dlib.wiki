This page describes an idiomatic way of writing dlib-friendly code.

### Memory
Writing effective and predictable real-time applications require full control over dynamic memory allocation and freeing. Garbage collector, which is one of the most controversial features of D, is unaffordable for a high-end game engine. Luckily we can do allocations manually with `malloc` instead of D's native heap allocator, but isn't it a step backward into the old days of С? Not with dlib! 

dlib allows you to handle memory management in two fashions: C++ style (using `New` and `Delete`) and Delphi style (using ownership). 

C++ style:
```d
import dlib.core.memory;

void main()
{
    int[] array = New!(int[])(100);
    Delete(array);

    MyClass obj = New!MyClass(1, 2, 3);
    Delete(obj);
}
```

### Files
TODO

### Strings
TODO

### Containers
TODO