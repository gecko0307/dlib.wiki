Long-term targets for dlib 1.0:

* Make dlib entirely GC-free
* 'Big' matrices in `dlib.math.matrix` (e.g. matrices stored as dynamic arrays instead of static ones) - partially solved, now we have `dlib.math.tensor` to build generic matrices upon.
* GC-free string manipulation. Better text encodings support
* Exporters for JPEG, BMP, TGA (BMP exporter is already implemented). Progressive JPEG support
* More audio formats decoding (such as FLAC and OGG). Do we need MP3 support? Exporting to FLAC would also be nice
* NURBS support