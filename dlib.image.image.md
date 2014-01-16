### class SuperImage
Defines generalized interface of an image that abstracts from specific pixel format. It is recommended to use SuperImage when implementing new filters.

Properties:

* `uint width` - width of an image in pixels
* `uint height` - height of an image in pixels
* `uint channels` - number of channels per pixel
* `uint bitDepth` - bits per channel 
* `uint pixelSize` - size of a pixel in bytes
* `PixelFormat pixelFormat` - pixel format
* `ubyte[] data` - raw pixel data