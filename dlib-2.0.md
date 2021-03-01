> dlib 2.0 is currently at conceptual planning stage. Prototyping will continue as soon as the list of features will be defined.

dlib 2.0 is the successor of dlib 0.x/1.x. It will have more thoroughly thought out architecture and more lower-level features. It will address most of the drawbacks of classic dlib, including:
* Incompatibility with `@nogc` and `betterC`
* Dependency on Phobos
* Mixed GC and GC-free code.

## Architecture proposal
dlib 2.0 will consist of two main packages, `dcore` and `dlib`. `dcore` will be minimal low-level standard library replacement with standard I/O, math, data manipulation, etc. It should be `betterC`-compliant. `dlib` will be a compatibility layer that implements classic dlib 0.x/1.0 API on top of `dcore`. Main goal is to move as much functionality as possible to `dcore`.

## Platform support
dlib 2.0 will support at least Unix and Windows, x86 and x86_64. There is possibility of ARM/Android support 
