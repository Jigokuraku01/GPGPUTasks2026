[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) · OpenCL · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249)

# Coalesced matrix addition

Both kernels compute `C[i] = A[i] + B[i]` for **134,217,728 elements**. Changing where adjacent work-items read and write cut the median time from **96.703 ms to 1.947 ms** on a Tesla V100.

![The first six work-items touch scattered indices in one kernel and consecutive indices in the other. Timings are 96.703 and 1.947 milliseconds.](docs/images/coalescing.svg)

*The colored cells show the first six accesses schematically. The index labels give the actual stride.*

## Follow two neighboring work-items

The [scattered kernel](src/kernels/cl/aplusb_matrix_bad.cl) maps a linear work-item index `t` to `(t × 65,537) mod N`. The first two work-items access addresses **262,148 bytes apart** in each array. Since `N = 2²⁷` and the stride is odd, this visits every element exactly once.

The [row-major kernel](src/kernels/cl/aplusb_matrix_good.cl) uses `y × width + x`. Moving one column to the right advances just four bytes. The GPU can combine neighboring requests into fewer memory transactions.

## What the benchmark measures

| OpenCL kernel | Work-group | Median of 10 runs |
| :--- | ---: | ---: |
| Scattered | 256 × 1 | 96.703 ms |
| Row-major | 128 × 2 | **1.947 ms** |

The [benchmark](src/main_aplusb_matrix.cpp) uses two input matrices and one output matrix, each 16,384 × 8,192 unsigned integers. It checks every sum on the CPU. The **49.7×** ratio compares these two implementations on that input.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and an OpenCL runtime. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task01 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGPU_CUDA_SUPPORT=OFF
cmake --build build --parallel 2 --target main_aplusb_matrix
./build/main_aplusb_matrix 0
```

The last argument selects a device. Replace `0` with the index of your OpenCL device.

---

[← Device explorer](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Mandelbrot →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task01)
