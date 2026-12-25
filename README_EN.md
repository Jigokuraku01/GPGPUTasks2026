[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919)

# Parallel merge sort

How do you merge two sorted arrays when thousands of threads are writing at once? I give each key its own thread. It searches the other array, computes its final position and writes there directly.

![Left run 1, 4a, 7, 8 and right run 2, 4b, 5, 9 merge into 1, 2, 4a, 4b, 5, 7, 8, 9.](docs/images/merge.svg)

*The letters track the two copies of 4. The kernel stores plain unsigned integers.*

## Why the two fours land in different slots

The [merge kernel](src/kernels/cu/merge_sort.cu#L19-L42) adds two ranks, the number of earlier keys in the current run and the number that come before this key in the other run. A binary search finds the second count.

| Key | Earlier in its own run | Earlier in the other run | Output index |
| :--- | ---: | :--- | ---: |
| **4a** from the left | 1 | Only 2 is strictly smaller | **2** |
| **4b** from the right | 1 | Both 1 and 4a are smaller or equal | **3** |

A key from the left run uses `lower_bound` in the right run. A key from the right uses `upper_bound` in the left, so the left copy always comes first. The threads agree on an order without coordinating their writes.

## From pairs to 100 million keys

The [driver](src/main_merge_sort.cpp) starts with one key per run and doubles the run length after each pass. The kernel clips both ranges at the end of the array, so the final pair can be uneven.

On a Tesla V100, the median of ten runs was **76.29 ms**, or **1.31 billion keys/s**. Every output key was checked against `std::sort`. For another approach, see my [bitwise radix sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_EN.md).

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task06 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_merge_sort
./build/main_merge_sort 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU.

---

[← Radix sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Sparse matrices →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task06)
