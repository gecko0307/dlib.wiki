# dlib.math
dlib.math brings vector and matrix types to D, as well as numerical analysis and complex/hypercomplex algebra. Not full MATLAB yet good - and written with a bias to performance-critical applications. dlib.math is great as a math library for games, graphics/physics engines and rendering pipelines. All types are POD and OpenGL-friendly: you can pass your 4x4 matrices to OpenGL functions directly, without any conversion.

### Modules
* [[dlib.math.tensor|dlib.math.tensor]] - N-dimensional numeric data structure
* [[dlib.math.vector|dlib.math.vector]] - vectors of Euclidean space
* [[dlib.math.matrix|dlib.math.matrix]] - square matrices with static memory allocation
* [[dlib.math.quaternion|dlib.math.quaternion]] - quaternions
* [[dlib.math.affine|dlib.math.affine]] - affine transformations
* [[dlib.math.decomposition|dlib.math.decomposition]] - matrix decomposition
* [[dlib.math.complex|dlib.math.complex]] - complex numbers
* [[dlib.math.dual|dlib.math.dual]] - dual numbers
* [[dlib.math.dualquaternion|dlib.math.dualquaternion]] - dual quaternions
* [[dlib.math.interpolation|dlib.math.interpolation]] - interpolation
* [[dlib.math.smoothstep|dlib.math.smoothstep]] - smoothstep family functions
* [[dlib.math.linsolve|dlib.math.linsolve]] - linear equation system solvers
* [[dlib.math.combinatorics|dlib.math.combinatorics]] - combinatorics
* [[dlib.math.diff|dlib.math.diff]] - automatic differentiation
* [[dlib.math.fft|dlib.math.fft]] - fast Fourier transform
* [[dlib.math.sse|dlib.math.sse]] - SSE-based optimizations for some commonly used vector and matrix operations
* [[dlib.math.utils|dlib.math.utils]] - utility math functions
* [[dlib.math.fixed|dlib.math.fixed]] - fixed-point arythmetics