[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513)

# A single-pass prefix scan

An inclusive scan returns a running total at **every** position. My CUDA kernel scans 100 million unsigned integers in **1.001 ms** on a Tesla V100, carrying totals between blocks in the same launch.

![The first four numbers sum to 10. Adding 10 to the local prefixes of the second tile gives 15, 16, 18 and 21.](docs/images/prefix-scan.svg)

*Two four-element tiles illustrate the calculation. The kernel uses 4,096 elements per tile.*

## How one tile learns about its neighbors

1. **Scan locally.** A block of 256 threads claims a tile. Each thread loads four adjacent values at a time with `uint4` and computes their running totals. [Warp shuffles](src/kernels/cu/prefix_sum_01_reduction.cu#L25-L39) combine those totals across lanes.
2. **Publish a subtotal.** The first warp scans the segment totals. One lane stores the tile sum and a state flag together in a 64-bit atomic value.
3. **Look back.** The [look-back loop](src/kernels/cu/prefix_sum_01_reduction.cu#L41-L87) walks earlier tiles in groups of 32. It adds their subtotals until it finds a complete prefix. At that point every earlier tile is accounted for.
4. **Write once.** The block adds the incoming prefix to its local results, publishes the complete prefix for later tiles and writes its [output](src/kernels/cu/prefix_sum_01_reduction.cu#L139-L189).

## Checking the result

The [driver](src/main_prefix_sum.cpp) builds a sequential CPU reference and compares all 100 million outputs. The reported time is the median of ten GPU runs. The operation processes about **99.86 billion values per second** at this size.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task04 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_prefix_sum
./build/main_prefix_sum 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU.

---

[← Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Radix sort →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task04)
