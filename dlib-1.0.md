Long-term targets for dlib 1.0:

* Make dlib entirely GC-free
* 'Big' matrices in `dlib.math.matrix` (e.g. matrices stored as dynamic arrays instead of static ones). User should be able to select between big and ordinary matrices. Important topics:
  * Should these two matrix types be compatible (in terms of matrix operations)? If so, how to control what type should operations return? (probably big * ordinary should always give big)
  * How to make matrix functions understand both types? Probably, via templates and `isMatrix` type constraint?
  * Matrices as two-dimensional ranges - do we need it? There are `std.experimental.ndslice` in Phobos - can we make our matrices compatible with that?
  * Multi-dimensional matrices, generalization of vectors and matrices. Tensors?
* GC-free string manipulation. Better text encodings support
* Exporters for JPEG, BMP, TGA
* More audio formats decoding (such as FLAC and OGG). Do we need MP3 support? Exporting to FLAC would also be nice
* NURBS support