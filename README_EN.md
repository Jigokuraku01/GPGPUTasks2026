![GPU Computing · 11 projects in C++, CUDA, OpenCL and GLSL. A shaded Gnome mesh blends into a wireframe.](docs/images/cover-en.png)

<p align="center">
  <a href="#projects"><strong>Graphics</strong></a> ·
  <a href="#parallel-algorithms"><strong>Algorithms</strong></a> ·
  <a href="#benchmarks"><strong>Benchmarks</strong></a> ·
  <a href="#quick-start"><strong>Quick start</strong></a> ·
  <a href="README.md"><strong>Русский</strong></a>
</p>

**Andrei Kashenin** · My projects for the [CS Space GPU computing course](https://csspace.io/course/2026fall-gpu). Click a preview for a walkthrough, source code and run instructions.

## Projects

The Gnome on the cover has **764 triangles**. I rendered it two ways in CUDA. On the left, each face is colored by its normal. In the center, notice how the beard blocks the light.

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_EN.md"><img src="docs/images/gnome.webp" alt="Gnome with face normals mapped to color"><br><strong>10 · Rasterization</strong></a><br>
      <sub>One CUDA block per 16 × 16 tile</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_EN.md"><img src="docs/images/ambient_occlusion.webp" alt="Ray tracing reveals the shadow under the beard"><br><strong>08 · Ray tracing</strong></a><br>
      <sub>GPU-built LBVH and ambient occlusion</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_EN.md"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/images/sdf-still.png"><img src="docs/images/sdf.webp" alt="A green character waves and blinks"></picture><br><strong>09 · GLSL animation</strong></a><br>
      <sub>One shader, no textures</sub>
    </td>
  </tr>
</table>

My first rasterizer was faster on the small Gnome mesh. In **San Miguel**, with 9.98 million triangles, I brought median frame time down from **75.03 to 9.07 ms** on a Tesla V100. [Compare all three scenes →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_EN.md#when-the-optimization-pays-off)

[![The San Miguel courtyard with surface normals encoded as color](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_EN.md)

## Parallel algorithms

<table>
  <tr>
    <td align="center" width="36%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_EN.md"><img src="docs/images/mandelbrot.webp" alt="Gold spirals along the edge of the Mandelbrot set"></a>
    </td>
    <td>
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_EN.md"><strong>02 · Mandelbrot set</strong></a>
      <p>Each OpenCL work-item handles one pixel independently. Computing the 2,048 × 2,048 image took <strong>0.928 ms</strong> on a Tesla V100.</p>
      <p>The second problem in this branch brings 100 million values down to one sum. Summing within groups of 256 work-items cut the time from 2.270 to <strong>0.512 ms</strong>.</p>
    </td>
  </tr>
</table>

The two sorts below work on 100 million keys. One groups the keys by a single bit. The other finds each key’s destination by searching a neighboring run.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_EN.md"><img src="docs/images/radix.svg" alt="Even and odd keys in the first radix pass"><br><strong>05 · Radix sort</strong></a><br>
      <sub>Stable partition, one bit at a time</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_EN.md"><img src="docs/images/merge.svg" alt="Two sorted runs merge while preserving ties"><br><strong>06 · Merge sort</strong></a><br>
      <sub>Binary search gives each key a slot</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_EN.md"><img src="docs/images/prefix-scan.svg" alt="Carry between two tiles of a prefix scan"><br><strong>04 · Inclusive scan</strong></a><br>
      <sub>100 million running totals in 1.001 ms</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_EN.md"><img src="docs/images/sparse.svg" alt="Throughput at five different row lengths"><br><strong>07 · Sparse matrices</strong></a><br>
      <sub>One warp per row, five workloads</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_EN.md"><img src="docs/images/tensor-cores.svg" alt="One row and one column contribute to one output cell"><br><strong>03 · Tensor Cores</strong></a><br>
      <sub>61.37 TFLOP/s with FP32 accumulation</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_EN.md"><img src="docs/images/coalescing.svg" alt="Scattered and contiguous memory accesses"><br><strong>01 · Memory coalescing</strong></a><br>
      <sub>Matrix addition · 96.70 → 1.95 ms</sub>
    </td>
  </tr>
</table>

### [00 · OpenCL device explorer](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_EN.md)

The CPU and GPU on my laptop report different OpenCL C versions and cache line sizes. I wrote a small C++ utility that lists both devices and shows which features each runtime exposes.

<p align="center">
  <a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_EN.md"><img width="680" src="docs/images/devices.svg" alt="OpenCL platforms and cache lines of 64 and 128 bytes"></a>
</p>

## Quick start

**In a browser.** Copy the [shader source](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/src/sdf_main.glsl) into the **Image** tab in [Shadertoy](https://www.shadertoy.com/new) and press **Play**. Watch for the blink at 3.5 seconds. [Freeze the blink while the arm keeps moving →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_EN.md#try-it-in-a-browser)

**In a terminal.** Try [listing OpenCL devices](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_EN.md#run-locally) or [computing prefix sums in CUDA](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_EN.md#run-locally). Each guide includes a command to clone the right branch.

## Benchmarks

I measured the CUDA and OpenCL kernels on an **NVIDIA Tesla V100** through the CS Space benchmark runner. Local RTX 3050 Laptop GPU runs are labeled separately on the project pages.

<details>
<summary>All 11 branches and benchmark logs</summary>

| Branch | Project | Results or platform |
| :--- | :--- | :--- |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [CUDA rasterization](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Ray tracing](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559) |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [A waving character](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_EN.md) | GLSL · Shadertoy |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Mandelbrot set](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869) |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Tensor Cores](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Memory coalescing](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249) |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Inclusive scan](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513) |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Radix sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581) |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Merge sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919) |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Sparse matrices](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_EN.md) | [V100 log](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769) |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [OpenCL device explorer](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/README_EN.md) | C++ · OpenCL |

</details>

The [CS Space course](https://github.com/GPGPUCourse/GPGPUTasks2026) provided the framework, scenes and test harnesses. [Original materials](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/bca4d90808ef9100d82e0f758bf7171ce429f372/README.md) · [Lecture slides](slides/) · [Recorded lectures](https://www.youtube.com/watch?v=H0NVZ8k3wno&list=PLBD2NlYIwZ2d9Vii8OEKOJqdm74zOXZEY)

The cover is a stylized view of the course’s [Gnome mesh](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/data/gnome/gnome.ply).
