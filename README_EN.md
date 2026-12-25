[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769)

# Sparse matrix–vector multiplication

For a million-by-million sparse matrix, a row might contain one value or 128. I assigned **one CUDA warp per row** and measured how much the distribution of row lengths changes throughput.

![Throughput in billions of nonzeros per second. Exactly 32 per row gives 50.17, 128 gives 55.00, 1 to 32 gives 39.59, 1 to 128 gives 50.38 and 32 to 128 gives 50.65.](docs/images/sparse.svg)

*Five matrices on a Tesla V100. Each bar uses the median of ten runs. Their mean throughput is **49.16 billion nonzeros/s**.*

## Where the work goes

The [CSR representation](src/main_csr_spmv.cpp) stores values and column indices in flat arrays. Two consecutive offsets mark the start and end of a row. For each stored entry, the kernel multiplies its value by the vector element at that column.

- [Lane 0](src/kernels/cu/sparse_csr_matrix_vector_multiplication.cu) starts at the first entry, lane 1 at the second and so on. Each lane advances by 32.
- Five `__shfl_down_sync` steps fold the partial sums into lane 0, which writes the row result.
- The driver checks each row against a CPU reference, parallelized with OpenMP when available.

## Why the shortest rows lose throughput

With 32 entries, every lane has a product to compute. With just one, 31 lanes have no product, but the warp still reduces the sum. The **1–32** workload averaged about 16.5 entries per row and processed **39.59 billion nonzeros/s**. The fixed 32-entry workload reached **50.17 billion/s**.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task07 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_sparse_matrix_multiply
./build/main_sparse_matrix_multiply 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU.

---

[← Merge sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Ray tracing →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task07)
