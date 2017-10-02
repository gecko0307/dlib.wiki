# dlib.async
A cross-platform event loop and asynchronous programming capabilities. This package can be used to implement asynchronous servers. Under the hood the package is based on different multiplexing APIs: Epoll on Linux, IOCP on Windows, and Kqueue on BSD/OSX.

### Modules
* [[dlib.async.loop|dlib.async.loop]] - event loop interface
* [[dlib.async.protocol|dlib.async.protocol]] - common protocol interface
* [[dlib.async.transport|dlib.async.transport]] - transport interfaces
* [[dlib.async.watcher|dlib.async.watcher]] - event watcher

### Subpackages
* [[dlib.async.event|dlib.async.event]] - event loop implementations for various platforms and APIs