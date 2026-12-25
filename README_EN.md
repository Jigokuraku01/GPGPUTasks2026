[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) · OpenCL · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869)

# Mandelbrot and parallel reduction

A fractal needs millions of independent calculations. Summing an array forces those calculations to converge on one value. I used OpenCL for both, starting with a **2,048 × 2,048** view of the Mandelbrot set.

<p align="center">
  <a href="docs/images/mandelbrot.webp"><img src="docs/images/mandelbrot.webp" width="620" alt="Fine golden branches spiral into the center of the Mandelbrot image on a deep blue background"></a>
</p>

*Rendered on an RTX 3050 Laptop GPU. Open the image at full resolution to follow the smaller spirals.*

## One work-item per pixel

The [Mandelbrot kernel](src/kernels/cl/mandelbrot.cl) maps the center of each pixel to a complex number `c` and iterates `z ← z² + c` starting at `z = c`. Points that escape early finish in a few steps. Points near the boundary can occupy a lane for all 256 iterations. The [host program](src/main_mandelbrot.cpp) maps the escape values to color.

On the Tesla V100, the median GPU time was **0.928 ms** over ten runs. The mean absolute difference from the CPU result was **0.942%** on the normalized escape values.

## From 100 million values to one sum

With an atomic addition per value, every work-item competes for the same address. In my two kernels, groups of 256 first combine their values in local memory. Only a group total leaves the group.

| Strategy | Global update | V100 median |
| :--- | :--- | ---: |
| [Baseline](src/kernels/cl/sum_01_atomics.cl) | One atomic add per input | 2.270 ms |
| [Batched baseline](src/kernels/cl/sum_02_atomics_load_k.cl) | One atomic add per batch | 1.188 ms |
| [Group reduction](src/kernels/cl/sum_03_local_memory_atomic_per_workgroup.cl) | One atomic add per group | **0.512 ms** |
| [Two-pass reduction](src/kernels/cl/sum_04_local_reduction.cl) | Store partial sums, then reduce again | **0.514 ms** |

The [two-pass version](src/main_sum.cpp) reduces 100 million unsigned integers to 4,096 partial sums and then to one value. Removing the remaining global atomics made little difference at this size.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and an OpenCL runtime. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task02 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGPU_CUDA_SUPPORT=OFF
cmake --build build --parallel 2 --target main_mandelbrot main_sum
./build/main_mandelbrot 0
./build/main_sum 0
```

The last argument selects a device. Replace `0` with the index of your OpenCL device. Open `mandelbrot GPU.bmp` in the working directory to see the result.

---

[← Matrix addition](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Tensor Cores →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task02)
