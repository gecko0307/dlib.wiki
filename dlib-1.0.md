Long-term targets for dlib 1.0:

* Make dlib entirely GC-free
* 'Big' matrices in `dlib.math.matrix` (e.g. matrices stored as dynamic arrays instead of static ones) - partially solved, now we have `dlib.math.tensor` to build generic matrices upon.
* GC-free string manipulation. Better text encodings support
* Exporters for JPEG and HDR. Progressive JPEG support. Full-featured APNG reading and writing
* More audio formats decoding (such as FLAC and OGG). Exporting to FLAC would also be nice
* More unittests