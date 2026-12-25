[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581)

# Stable radix sort

My CUDA radix sort orders **100 million unsigned keys in 64.18 ms**. Each pass looks at one bit, splits the keys into two groups and preserves their order within each group.

![First radix pass. Even keys 6, 4, 2, 0 move before odd keys 3, 1, 7, 5. Both groups retain their original order.](docs/images/radix.svg)

*Follow the 4 and the 2. The first pass leaves 4 before 2 because both have a zero in the low bit.*

## How each key finds its destination

1. [Count](src/kernels/cu/radix_sort_01_local_counting.cu) the zeros and ones in the current bit for each block of 256 keys. Store all zero counts first, then all one counts.
2. [Reduce the counts](src/kernels/cu/radix_sort_02_global_prefixes_scan_sum_reduction.cu) and [propagate the offsets](src/kernels/cu/radix_sort_03_global_prefixes_scan_accumulation.cu). An exclusive prefix scan gives each block a starting position for each group.
3. [Scatter](src/kernels/cu/radix_sort_04_scatter.cu) to that starting position plus the key’s rank within its group. A warp ballot turns the bits into a mask. A population count tells each lane how many earlier lanes saw a one.

The [host loop](src/main_radix_sort.cpp) alternates two buffers for 32 passes, starting at the least significant bit. Stability preserves the ordering already established by the lower bits.

## Result

The Tesla V100 processed **1.56 billion keys/s** at the median of ten runs. The driver checks each output against `std::sort`. The [merge sort implementation](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_EN.md) solves the same size problem by searching for each key’s rank in another sorted run.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task05 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_radix_sort
./build/main_radix_sort 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU.

---

[← Prefix scan](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Merge sort →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task05)
