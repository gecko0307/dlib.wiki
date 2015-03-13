dlib is primarily a _collection of libraries_. Some depend on others, some are autonomous. So you wonder, what's the point of putting together several libraries with completely different fields of application? Why violate KISS principle? Here's some considerations.

* dlib is somewhat biased towards computer graphics domain. For example, any 2D/3D game engine rely on three fundamental components: vector and matrix algebra, geometry and color/image processing. These include such common functionality as performance-optimized matrix inversion, geometric shape intersection tests, image file formats decoding, etc. Geometry obviously depends on vector math, and usually so does image processing (consider color-vector interoperability, FFT, convolution matrices and so on).

* [to be continued...]
