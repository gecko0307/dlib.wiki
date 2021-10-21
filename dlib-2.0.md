> dlib 2.0 is currently at conceptual planning stage. Prototyping will continue as soon as the list of features will be defined.

dlib 2.0 is the successor of dlib 0.x/1.x. It will have more thoroughly thought out architecture and more lower-level features. 

## Premises
* D community is embracing `@nogc`. New libraries should be usable together, and so they should be based on the same constraints and idioms. dlib 0.x/1.x historically went its own unique way without considering the ecosystem.
* "dlib way" should be rethought. It began as a methodology to write self-contained code and reduce SPOF risks, but these ideas were never formulated as a set of strict principles. dlib aimed to provide solutions for specific problems instead of versatile frameworks in which users would implement their own solutions.
* dlib aimed to be backward-compatible as much as possible. As a result, too many trade-offs accumulated over time while adding new features, and the code became not very consistent.
* dlib was initially created to separate common code from special case code. This requires choosing a set of common features between standards (APIs, file formats, protocols, etc). But standards are evolving, and in general it's not possible to predict whether these "common denominators" will be preserved in future. An example is Posix - it was a reference system standard making cross-platform applications possible for ages, but this is not the case anymore (consider Android, WebAssembly). The entire approach of writing libraries for desktop software should be rethought, or there will be a risk to fall behind modern tech. One possible way is to write totally new abstractions instead of keeping a logical connection between an interface and implementation.

## Principles (WIP)
dlib 2.0 should address most of the drawbacks of classic dlib, including:
* Incompatibility with `@nogc` and `betterC`
* Dependency on Phobos. dlib should implement the most basic functionality in platform-independent manner, and only use Phobos when there's no other way
* Mixed GC and GC-free code. There should be separate layers for `betterC`, `@nogc` and GC-dependent functionality

Because classes require druntime and significant background work implicitly added by the compiler, all OOP features should also be separated. The library will consist of several layers, from lowest possible level (`betterC`) to runtime-dependent. Each layer is based on previous.

## API structure
dlib 2.0 will consist of several API layers:
1. `dcore` - `betterC`-compliant low-level API, a minimal standard library replacement. Completely standalone (TODO: should it support bare metal/WebAssembly/ARM?)
   - Dynamic memory allocation (if available for target platform)
   - Standard I/O, pipelines (if available for target platform)
   - Basic filesystem (if available for target platform)
   - Portable math (use `core.stdc.math` if available for target platform)
   - Linear algebra
   - Basic containers: dynamic array, dictionary, string
2. `dlib2` - `@nogc` object-oriented API with high-level features. Serves as an abstract interface for system APIs. Will support at least Unix and Windows. Based on `dcore` and `@nogc` parts of Phobos.
   - Streams
   - Multithreading
   - Abstract filesystem
   - Image processing
   - Audio processing
   - JSON
   - Networking
3. `dlib` - classic dlib 0.x/1.x API. As much functionality as possible will go to `dcore` and `dlib2`, this API will be only for backwards compatibility. Based on `dcore`, `dlib2` and Phobos.
4. `dlib3` - a home for experimental/optional features.
   - New image decoder based on [stb](https://github.com/Temtaime/stb) which is faster than dlib's native decoders
   - GPU acceleration for image filters via OpenCL
   - Real-time 2D canvas with vector shapes and text (based on Vulkan or WebGPU)

## Platform support
dlib 2.0 will support at least Unix and Windows, x86 and x86_64. There is possibility of ARM/Android support for `dcore`.