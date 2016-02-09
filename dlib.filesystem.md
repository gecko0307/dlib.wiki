# dlib.filesystem
Platform-independent file I/O abstraction. Includes file system interfaces and their implementations for Posix and Windows. Files are represented as streams (see [[dlib.core.stream|dlib.core.stream]]). GC-free version also exists.

* [[dlib.filesystem.filesystem|dlib.filesystem.filesystem]] - abstract part (interfaces)
* [[dlib.filesystem.local|dlib.filesystem.local]] - statically selected default implementation
* [[dlib.filesystem.stdfs|dlib.filesystem.stdfs]] - GC-free implementaion based on standard C library (where possible) and platform-specific APIs (where not)