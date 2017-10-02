# dlib.memory
This package defines a dynamic memory allocator interface and its several implementations.

### Modules
* [[dlib.memory.allocator|dlib.memory.allocator]] - allocator interface
* [[dlib.memory.mallocator|dlib.memory.mallocator]] - standard malloc-based allocator
* [[dlib.memory.gcallocator|dlib.memory.gcallocator]] - allocator based on D's garbage collector
* [[dlib.memory.mmappool|dlib.memory.mmappool]] - fast block-based allocator