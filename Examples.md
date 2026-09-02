This page covers some example uses of this library's components.
# Linear Algebra
Import the component:
```c++
#include "eulerus/linear_algebra.hpp"
using namespace eulerus::linear_algebra;
```
## Vectors
### Creating Vectors
```c++
Vector<2, double> vector_a{1.0, 2.0}; // 2D double vector
Vector<3, float> vector_b{1.0f, 2.0f, 3.0f}; // 3D float vector
Vector<4> vector_c; // Defaults to a double vector initialized to 0: [0.0, 0.0, 0.0, 0.0]
Vector vector_d{1, 2, 3}; // Automatically deduces the size and type as a 3D int vector
```
### Vector Operations
```c++
Vector<3> a{1.0, 2.0, 3.0};
Vector<3> b{0.0, 2.0, 4.0};

Vector<3> sum = a + b; // [1.0, 4.0, 7.0]
Vector<3> difference = a - b; // [1.0, 0.0, -1.0]
Vector<3> scaled_up = 3.0 * a; // [3.0, 6.0, 9.0]
Vector<3> scaled_down = b / 2.0; // [0.0, 1.0, 2.0]
double dot_product = a * b; // 1.0 * 0.0 + 2.0 * 2.0 + 3.0 * 4.0 = 16.0
```
### Printing Vectors
```cpp
Vector<2> v{1.0, 2.0};
std::cout << v;
```
Console output:
```
[1]
[2]
```