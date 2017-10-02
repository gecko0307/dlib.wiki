# dlib.audio
This package provides basic tools for sound processing. It currently supports bit depths 8 and 16 (signed and unsigned), as well as arbitrary sample rate and number of channels. All sample I/O and processing is meant to be done in floating point numbers ranging from -1.0 to 1.0. Design principles of dlib.audio are closely akin to [[dlib.image|dlib.image]].

### Modules
* [[dlib.audio.sample|dlib.audio.sample]] - sample types and conversion utilities
* [[dlib.audio.sound|dlib.audio.sound]] - generic sound interfaces and their implementations
* [[dlib.audio.unmanaged|dlib.audio.unmanaged]] - GC-free sound class
* [[dlib.audio.synth|dlib.audio.synth]] - simplest waveform synthesizers
* [[dlib.audio.io.wav|dlib.audio.io.wav]] - uncompressed RIFF/WAV encoder and decoder.