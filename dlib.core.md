# dlib.core
This package provides functionality that is used by all other dlib packages.

### Modules
* [[dlib.core.memory|dlib.core.memory]] - instantiator for classes, arrays and structs. Includes a simple memory profiler that can be turned on with `MemoryDebug` version switch
* [[dlib.core.ownership|dlib.core.ownership]] - object ownership mechanism that simplifies memory management
* [[dlib.core.stream|dlib.core.stream]] - binary steam interface that abstractizes common I/O tasks. dlib uses streams for all file formats decoding
* [[dlib.core.thread|dlib.core.thread]] - cross-platform thread class (supports Windows and Posix)
* [[dlib.core.oop|dlib.core.oop]] - prototype-based OOP system for D structs
* [[dlib.core.bitio|dlib.core.bitio]] - bit-level manipulations
* [[dlib.core.compound|dlib.core.compound]] - tuple+struct hybrid
* [[dlib.core.tuple|dlib.core.tuple]] - tuple constructing templates.