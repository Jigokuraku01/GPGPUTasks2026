[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099)

# Matrix multiplication on Tensor Cores

On a Tesla V100, my CUDA kernel multiplied a **2,048 × 1,024** matrix by a **1,024 × 4,096** matrix in **0.280 ms**. That includes the time to pack the input data for the Tensor Cores.

![A highlighted row of A and column of B meet at one output cell, accumulated in FP32.](docs/images/tensor-cores.svg)

## Reusing a tile

A single output value takes 1,024 multiply-adds. Computing a rectangle of outputs together lets neighboring threads reuse the same rows of A and columns of B.

| Implementation | Input / accumulator | Median time |
| :--- | :--- | ---: |
| [Direct multiplication](src/kernels/cu/matrix_03_multiply_naive.cu) | FP32 / FP32 | 9.512 ms |
| [Shared memory tiles](src/kernels/cu/matrix_04_multiply_via_local_memory.cu) | FP32 / FP32 | 1.748 ms |
| [Tensor Cores](src/kernels/cu/matrix_05_multiply_wmma.cu) | FP16 / FP32 | **0.280 ms** |

In the tiled FP32 kernel, each thread accumulates an 8 × 4 patch of output values. For the Tensor Core path, I pack the inputs into half precision. The Volta path uses `mma.sync` instructions and can split a 128 × 128 tile into four 64 × 64 tiles to keep more blocks busy near the end of a launch.

## Speed and precision

The [version in this branch](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) reached **61.37 TFLOP/s**. An [earlier experiment](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6127620133) reached **64.28 TFLOP/s**. Both figures use the median of ten runs. With FP16 inputs, the [comparison with the CPU](src/main_02_matrix_multiply.cpp) reported a median relative error of 0.000265 and a 99th percentile of 0.0169 for the current version.

## Transposing a 512 MiB matrix

The [transpose kernel](src/kernels/cu/matrix_02_transpose_coalesced_via_local_memory.cu) stages a 64 × 64 tile in shared memory. Giving each row one extra float changes how a column maps to the memory banks. Both global reads and writes can then run along contiguous rows. The [8,192 × 16,384 test](src/main_01_matrix_transpose.cpp) went from 189.39 ms to **1.43 ms**.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task03 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_matrix_transpose main_matrix_multiply
./build/main_matrix_transpose 0
./build/main_matrix_multiply 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU. The Volta-specific path requires an SM 70 build with a toolkit that supports it. The example targets SM 86 and uses the WMMA fallback.

---

[← Mandelbrot](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Prefix scan →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task03)
