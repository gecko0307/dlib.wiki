dlib is primarily a _collection of libraries_. Some depend on others, some are autonomous. So you wonder, what's the point of putting together several libraries with completely different fields of application? Why violate KISS principle? Here's some considerations.

* dlib is somewhat biased towards computer graphics domain and tends to provide a complete feature set in that field. For example, any 2D/3D game engine or scientific simulation rely on three fundamental components: vector/matrix algebra, computational geometry and color/image processing. These include such common functionality as performance-optimized matrix inversion, geometric shape intersection tests, image file formats decoding, etc. Geometry obviously depends on vector math, and usually so does image processing (consider color-vector interoperability, FFT, convolution matrices and so on). Breaking these up to separate projects would cause nothing but a mere unjustified dependency mess.

Though dlib itself is clearly not a game engine or scientific platform akin to Matlab, it is supposed to serve as a backend for building one. You can think of it as a "batteries" for OpenGL, for instance.

* [to be continued...]