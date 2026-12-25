# GPU computing and rendering

**English** · [Русский](README_RU.md) · [Graphics](#projects) · [Parallel algorithms](#parallel-algorithms) · [Benchmarks](#benchmarks)

**Andrei Kashenin** · 11 projects in C++, CUDA, OpenCL and GLSL

I use the GPU to render scenes with millions of triangles, sort 100 million keys and multiply matrices on Tensor Cores. Select a preview for the code, a walkthrough and instructions for running it.

## Projects

[![The San Miguel courtyard with surface normals encoded as color](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10)

[**CUDA rasterization**](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) · San Miguel · 9.98 million triangles · NVIDIA Tesla V100

I brought the median frame time down from **75.03 to 9.07 ms**. On the small Gnome mesh the first version was faster. [Compare all three scenes →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README.md#when-the-optimization-pays-off)

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08"><img src="docs/images/ambient_occlusion.webp" alt="A Gnome mesh with soft shadows under its beard"><br><strong>Ray tracing</strong></a><br>
      <sub>GPU-built LBVH and ambient occlusion</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09"><img src="docs/images/sdf.webp" alt="A green one-eyed character waves and blinks"><br><strong>A waving character</strong></a><br>
      <sub>A whole scene in one GLSL shader</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02"><img src="docs/images/mandelbrot.webp" alt="Gold spirals on the boundary of the Mandelbrot set"><br><strong>Mandelbrot set</strong></a><br>
      <sub>One OpenCL work-item per pixel</sub>
    </td>
  </tr>
</table>

## Parallel algorithms

The two sorts below work on 100 million keys. One groups the keys by a single bit. The other finds each key’s destination by searching a neighboring run.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05"><img src="docs/images/radix.svg" alt="Even and odd keys in the first radix pass"><br><strong>Radix sort</strong></a><br>
      <sub>Stable partition, one bit at a time</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06"><img src="docs/images/merge.svg" alt="Two sorted runs merge while preserving ties"><br><strong>Merge sort</strong></a><br>
      <sub>Binary search gives each key a slot</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04"><img src="docs/images/prefix-scan.svg" alt="Carry between two tiles of a prefix scan"><br><strong>Inclusive scan</strong></a><br>
      <sub>100 million running totals in 1.001 ms</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07"><img src="docs/images/sparse.svg" alt="Throughput at five different row lengths"><br><strong>Sparse matrices</strong></a><br>
      <sub>One warp per row, five workloads</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03"><img src="docs/images/tensor-cores.svg" alt="One row and one column contribute to one output cell"><br><strong>Tensor Cores</strong></a><br>
      <sub>61.37 TFLOP/s with FP32 accumulation</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01"><img src="docs/images/coalescing.svg" alt="Scattered and contiguous memory accesses"><br><strong>Memory coalescing</strong></a><br>
      <sub>Matrix addition · 96.70 → 1.95 ms</sub>
    </td>
  </tr>
</table>

### [OpenCL device explorer](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00)

The CPU and GPU on my laptop report different OpenCL C versions and cache line sizes. I wrote a small C++ utility that lists both devices and shows which features each runtime exposes.

<p align="center">
  <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00"><img width="680" src="docs/images/devices.svg" alt="OpenCL platforms and cache lines of 64 and 128 bytes"></a>
</p>

## Benchmarks

I measured the CUDA and OpenCL kernels on an **NVIDIA Tesla V100** through the CS Space benchmark runner. Local RTX 3050 Laptop GPU runs are labeled separately on the project pages.

<details>
<summary>All 11 branches and benchmark logs</summary>

| Branch | Project | Results or platform |
| :--- | :--- | :--- |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [CUDA rasterization](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Ray tracing](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559) |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [A waving character](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | GLSL · Shadertoy |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Mandelbrot set](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869) |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Memory coalescing](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249) |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Inclusive scan](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513) |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Radix sort](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581) |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Merge sort](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919) |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Sparse matrices](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769) |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [OpenCL device explorer](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | C++ · OpenCL |

</details>

The [CS Space course](https://github.com/GPGPUCourse/GPGPUTasks2026) provided the framework, scenes and test harnesses. [Original materials](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/bca4d90808ef9100d82e0f758bf7171ce429f372/README.md) · [Lecture slides](slides/) · [Recorded lectures](https://www.youtube.com/watch?v=H0NVZ8k3wno&list=PLBD2NlYIwZ2d9Vii8OEKOJqdm74zOXZEY)
