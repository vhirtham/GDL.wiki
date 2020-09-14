# Table of Content
- [**Books**](#Books)
- [**C++**](#c)
    - [Endianess](#Endianess)
    - [Memory Allocation](#Memory-Allocation)
    - [SSE](#SSE)
    - [Standards](#Standards)
    - [Misc](#Misc)
- [**Optimization**](#Optimization)
- [**CMake**](#CMake)
- [**Rendering Techniques**](#Rendering-Techniques)
- [**OpenGL**](#OpenGL)
    - [Buffers](#Buffers)
    - [Culling](#Culling)
    - [Performance](#Performance)
    - [Shaders](#Shaders)
    - [Tutorials](#Tutorials)
- [**Vulkan**](#Vulkan)
    - [Tutorials](#Tutorials-1)
- [**Math and Physics**](#Math-and-Physics)
    - [Linear Algebra](#Linear-Algebra)
    - [Projection](#Projection)
    - [Rotation](#Rotation)
    - [Collision](#Collision)
    - [FEM](#FEM)
- [**Network**](#Network)
- [**Misc**](#misc-1)
 
***

# Books
 - [Pharr, Jakob, Humphreys - Physically based rendering](http://www.pbr-book.org/)

***

# **C++**



#### Endianess

- https://commandcenter.blogspot.de/2012/04/byte-order-fallacy.html

#### Memory Allocation

- [Example: VMem lib](http://www.puredevsoftware.com/vmem/index.htm)
- [Example: VMem documentation](http://www.puredevsoftware.com/vmem/VMem.pdf)
- [Interesting thread - Discussion about allocators starting at page 2](https://www.gamedev.net/forums/topic/702109-game-engine-api-smart-pointers-or-not/?page=3)


#### SSE
- [Intel Guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/#expand=3591,3831)
- [Short introduction](https://www.cs.virginia.edu/~cr4bd/3330/F2018/simdref.html)
- [Latency and throughput](https://stackoverflow.com/questions/40878534/latency-vs-throughput-in-intel-intrinsics)
- [Compiler Definitions](https://stackoverflow.com/questions/28939652/how-to-detect-sse-sse2-avx-avx2-avx-512-avx-128-fma-kcvi-availability-at-compile)
- [Overview PDF](https://www.inf.ethz.ch/personal/markusp/teaching/263-2300-ETH-spring11/slides/class17.pdf)
- [Shuffle integers](https://stackoverflow.com/questions/35936635/shuffle-16-bit-vectors-sse)
- [Shuffle avx](https://stackoverflow.com/questions/40805099/shuffle-avx-256-vector-elements-by-1-position-left-right-c-intrinsics)
- [Quaternion multiplication](http://momchil-velikov.blogspot.com/2013/10/fast-sse-quternion-multiplication.html)
- [Example implementations](https://www.agner.org/optimize/#vectorclass)
- [Example Implementations Intel](https://software.intel.com/en-us/articles/optimized-matrix-library-for-use-with-the-intel-pentiumr-4-processors-sse2-instructions/) 
- [4x4 Inverse](https://lxjk.github.io/2017/09/03/Fast-4x4-Matrix-Inverse-with-SSE-SIMD-Explained.html)

#### Standards


- [C++17 - 1](https://stackoverflow.com/questions/38060436/what-are-the-new-features-in-c17)
- [C++17 - 2](http://www.bfilipek.com/2017/01/cpp17features.html)
- [C++20 - operator <=>](https://brevzin.github.io/c++/2019/07/28/comparisons-cpp20/)

#### Misc

- https://stackoverflow.com/questions/237804/what-new-capabilities-do-user-defined-literals-add-to-c

***
# Optimization

- [Multiple Optimization topics](https://www.agner.org/optimize/)

***
# CMake

- [Modern CMake 1](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/)
- [Modern CMake 2](https://cliutils.gitlab.io/modern-cmake/)

***
# Rendering Techniques

- [GPU Gems](https://developer.nvidia.com/gpugems/GPUGems/gpugems_ch01.html)
- [forward+ shading](https://www.3dgep.com/forward-plus/)
- [forward+ shading (pdf)](https://takahiroharada.files.wordpress.com/2015/04/forward_plus.pdf)
- [tiled deferred shading (pdf)](http://www.cse.chalmers.se/~uffe/tiled_shading_preprint.pdf)
- [Shadow Volumes](https://developer.nvidia.com/sites/all/modules/custom/gpugems/books/GPUGems/gpugems_ch09.html)

***
# OpenGL

#### Buffers
- [Vertex Buffers - optimal usage](https://developer.apple.com/library/content/documentation/3DDrawing/Conceptual/OpenGLES_ProgrammingGuide/TechniquesforWorkingwithVertexData/TechniquesforWorkingwithVertexData.html)
- [Buffer streaming methods](https://www.khronos.org/opengl/wiki/Buffer_Object_Streaming)
- [Using UBOs as fast as possible (post #17)](https://www.gamedev.net/forums/topic/655969-speed-gluniform-vs-uniform-buffer-objects/) 
- https://www.gamedev.net/forums/topic/674379-solved-uniform-buffer-actually-viable/
- [buffer streaming techniques (also check the links at the end)](https://www.bfilipek.com/2015/01/persistent-mapped-buffers-in-opengl.html)

#### Culling
- [Occlusion Culling Overview](https://www.gamesindustry.biz/articles/2016-12-07-overview-on-popular-occlusion-culling-techniques)



#### Performance
- [Approaching zero driver overhead](https://www.slideshare.net/CassEveritt/approaching-zero-driver-overhead)


#### Shaders
- [Why you should avoid geometry shaders](https://gamedev.stackexchange.com/questions/48432/why-does-this-geometry-shader-slow-down-my-program-so-much)

#### Tutorials
- [Learn OpenGL](https://learnopengl.com/)




***

### Vulkan

#### Tutorials
- [Learn Vulkan](https://learnvulkan.com/book/)
- [Khronos Samples](https://github.com/KhronosGroup/Vulkan-Samples)


***
# Math and Physics
#### Linear Algebra
- [Determinants of block matrices with commuting blocks](https://math.stackexchange.com/questions/1296257/determinant-of-block-matrix-with-commuting-blocks)
- [Determinant of block matrices (Paper)](http://www.ee.iisc.ac.in/new/people/faculty/prasantg/downloads/blocks.pdf)
- [LU and Cholesky decomposition](http://www.math.iit.edu/~fass/477577_Chapter_7.pdf)
- [Gauss vs. LU](https://autarkaw.org/2008/06/04/lu-decomposition-takes-more-computational-time-than-gaussian-elimination-what-gives/)
- [Fast linear algebra library (high performance computing)](http://apfel.mathematik.uni-ulm.de/~lehn/ulmBLAS/)
- [Blocked LU (just a reminder that there are optimizations for larger systems - not sure if needed, since we are dealing with small systems)](http://www.netlib.org/lapack/lawnspdf/lawn40.pdf)

#### Projection
- [Orthogonal projection](https://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix/orthographic-projection-matrix)

#### Rotation
- [Fast rotations with quaternions](https://blog.molecular-matters.com/2013/05/24/a-faster-quaternion-vector-multiplication/)
- [Quaternions](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation)

#### Collision
- [Rectangle - Rectangle](https://stackoverflow.com/questions/31022269/collision-detection-between-two-rectangles-in-java)

#### FEM

- [Large deformations](https://en.wikipedia.org/wiki/Finite_strain_theory)
- [Newmark and other time integration schemes](https://www.sciencedirect.com/topics/engineering/newmark-method)

*** 

# Network
- [List of papers](https://gafferongames.com/tags/networking/)
- [Nice answer to general problems](https://gamedev.stackexchange.com/questions/249/how-to-write-a-network-game)

*** 

# Misc

- [Skinning Tutorials](https://www.youtube.com/playlist?list=PLRIWtICgwaX2tKWCxdeB7Wv_rTET9JtWW)
- [Why is it hard to make an MMO (3. or 4. answer for links to other one Person MMOs)](https://gamedev.stackexchange.com/questions/90/why-is-it-so-expensive-to-develop-an-mmo?noredirect=1&lq=1)
- [Law and Licensing](https://www.reddit.com/r/gamedev/comments/5pxldd/ultimate_as_promised_guide_to_legal_needs_and/)
- [Microfacets --- interesting thread](https://www.gamedev.net/forums/topic/702116-glossiness-pseudorandom-perturbation/)