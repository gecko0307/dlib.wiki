# dlib.async
A cross-platform event loop and asynchronous programming capabilities. This package can be used to implement asynchronous servers. Under the hood the package is based on different multiplexing APIs: Epoll on Linux, IOCP on Windows, and Kqueue on BSD/OSX.

**Important:** since dlib 0.13.0, dlib.async is no more core part of the project. You can still find it in [async branch](https://github.com/gecko0307/dlib/tree/async), but due to the lack of maintainence it's not recommended to use it in production.

### Modules
* [[dlib.async.loop|dlib.async.loop]] - event loop interface
* [[dlib.async.protocol|dlib.async.protocol]] - common protocol interface
* [[dlib.async.transport|dlib.async.transport]] - transport interfaces
* [[dlib.async.watcher|dlib.async.watcher]] - event watcher

### Subpackages
* [[dlib.async.event|dlib.async.event]] - event loop implementations for various platforms and APIs