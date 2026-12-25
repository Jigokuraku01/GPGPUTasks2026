# GPU computing and rendering

**Andrei Kashenin** · [CS Space 2026](https://github.com/GPGPUCourse/GPGPUTasks2026) · [All 11 solutions](#solutions) · [Run the ray tracer](#run-the-ray-tracer) · [По-русски](COURSE_RU.md)

My work spans OpenCL and CUDA kernels, a ray tracer, a software rasterizer and a GLSL animation. Each assignment lives on its own branch. The course provides the framework, scenes and test harnesses.

[![San Miguel courtyard with arches, trees and a fountain. The CUDA rasterizer maps surface normals to RGB.](docs/images/san-miguel.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10)

*San Miguel · 9,980,699 triangles · 3,840 × 2,108 pixels · [9.07 ms per frame on a Tesla V100](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011)*

## Solutions

Choose a branch for the full project or an implementation for the source file. The last column links to the course benchmark logs or the submission.

| Branch | Implementation | Result | Evidence |
| :--- | :--- | :--- | :--- |
| [task00](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) | [OpenCL device discovery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task00/src/main.cpp) | List platforms, vendors and device memory | [#23](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/23) |
| [task01](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task01) | [Coalesced matrix addition](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/src/kernels/cl/aplusb_matrix_good.cl) | 16,384 × 8,192 elements in 1.947 ms, down from 96.703 ms | [#211](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/211#issuecomment-5859472249) |
| [task02](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task02) | [Mandelbrot](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/src/kernels/cl/mandelbrot.cl) and [reduction](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/src/kernels/cl/sum_03_local_memory_atomic_per_workgroup.cl) | 2,048 × 2,048 pixels in 0.928 ms | [#310](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/310#issuecomment-6000969869) |
| [task03](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task03) | [Transpose](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/src/kernels/cu/matrix_02_transpose_coalesced_via_local_memory.cu) and [matrix multiplication](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/src/kernels/cu/matrix_05_multiply_wmma.cu) | 61.37 TFLOP/s with Tensor Cores | [#405](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) |
| [task04](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task04) | [Inclusive prefix sum](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task04/src/kernels/cu/prefix_sum_01_reduction.cu) | Scan 100 million integers in 1.001 ms | [#496](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/496#issuecomment-6273781513) |
| [task05](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task05) | [Radix sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task05/src/kernels/cu/radix_sort_04_scatter.cu) | Sort 100 million keys in 64.18 ms | [#602](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/602#issuecomment-6425839581) |
| [task06](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task06) | [Merge sort](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task06/src/kernels/cu/merge_sort.cu) | Sort 100 million keys in 76.29 ms | [#672](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/672#issuecomment-6581913919) |
| [task07](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task07) | [Sparse matrix–vector product](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/src/kernels/cu/sparse_csr_matrix_vector_multiplication.cu) | 49.16 billion nonzeros/s across five CSR workloads | [#729](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/729#issuecomment-6748276769) |
| [task08](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Ray tracing](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/src/kernels/cu/ray_tracing_render_using_lbvh.cu) | Build a tree for 12.76 million triangles in 13.72 ms | [#808](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559) |
| [task09](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) | [Signed distance fields](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/src/sdf_main.glsl) | Animate a character in a single GLSL fragment shader | [#856](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/856) |
| [task10](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) | [Software rasterization](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/src/kernels/cu/rasterization_pipeline.cu) | Cut mean frame time from 50.93 to 9.13 ms | [#870](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) |

The course benchmark machine used an **NVIDIA Tesla V100-SXM2-16GB**. The compute and ray tracing timings are medians of 10 runs. The sparse matrix result averages the five throughputs calculated from those medians. The rasterizer uses 100 frames per scene.

## CUDA rasterization

I split the screen into 16 × 16 tiles. On dense tiles, each warp covers an 8 × 4 region. A [coverage mask](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/src/kernels/cu/rasterize_tiles.cu) lets the warp skip triangles that miss its region. Both large scenes got faster. On the 764-triangle Gnome, the earlier version still wins.

| Scene | Triangles | [First passing version](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7464937129) | [Final version](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) | Change |
| :--- | ---: | ---: | ---: | ---: |
| San Miguel | 9,980,699 | 75.031 ms | 9.071 ms | 8.27× faster |
| Powerplant | 12,759,246 | 76.942 ms | 16.973 ms | 4.53× faster |
| Gnome | 764 | 0.820 ms | 1.341 ms | 1.63× slower |
| **Mean** | | **50.931 ms** | **9.128 ms** | **5.58× faster** |

The speedup compares the arithmetic means of the three scene medians. Both versions rasterize in CUDA.

[![Powerplant in false color. The normal buffer reveals thin beams, pipes and trusses.](docs/images/powerplant.webp)](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/src/kernels/cu/rasterize_tiles.cu)

*Powerplant · 3,228 × 1,901 pixels. The colors encode the direction each surface faces.*

I compared the normal buffers with the [CPU reference](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/src/main_rasterization.cpp#L339-L343). A pixel counts as different if any channel differs by more than one level. Powerplant had **39 such pixels out of 6,136,428**. San Miguel and Gnome had zero.

## One mesh, two renderers

| [Ray tracing · triangle IDs](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) | [Ray tracing · ambient occlusion](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/src/kernels/cu/ray_tracing_render_using_lbvh.cu) | [Rasterization · normals](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) |
| :---: | :---: | :---: |
| ![Gnome with a different color for each visible triangle](docs/images/face_ids.webp) | ![Ambient occlusion darkens the folds of the beard and the inside of the bag](docs/images/ambient_occlusion.webp) | ![Gnome with the surface normal at each pixel encoded as a color](docs/images/gnome.webp) |

I sorted triangles by [Morton code](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/src/kernels/cu/morton_codes.cu) and built a [linear bounding volume hierarchy (LBVH)](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/src/kernels/cu/build_lbvh.cu) on the GPU. A ray can then skip entire groups of triangles when it misses their bounding box.

On my **RTX 3050 Laptop GPU**, tracing Gnome took **492.07 ms** by brute force and **58.69 ms** with the GPU-built tree. Building the tree took another **0.11 ms**. These are local medians of 10 runs with eight ambient occlusion samples. I also traced the scene with the CPU-built tree. Both output files matched the GPU-built version byte for byte.

## Procedural images

<table>
  <tr>
    <td width="50%"><a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task02/src/kernels/cl/mandelbrot.cl"><img src="docs/images/mandelbrot.webp" alt="Gold spirals along the boundary of the Mandelbrot set on a dark blue background"></a></td>
    <td width="50%"><a href="https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/src/sdf_main.glsl"><img src="docs/images/sdf.webp" alt="A green one-eyed character waves and blinks as the light moves"></a></td>
  </tr>
  <tr>
    <td><strong>OpenCL · Mandelbrot</strong><br>Each work-item follows one point in the complex plane. The color records how quickly the orbit escapes.</td>
    <td><strong>GLSL · Signed distance fields</strong><br>I combined simple shapes with smooth unions and animated the arm and eyelid with time. The shader computes the surface normals and shadows.</td>
  </tr>
</table>

The fractal comes from the OpenCL kernel on the RTX 3050. The animation shows 4.2 seconds of the shader rendered locally. To try it in a browser, paste [`sdf_main.glsl`](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/src/sdf_main.glsl) into the Image tab on [Shadertoy](https://www.shadertoy.com/new).

## Tensor Core matrix multiplication

For a 2,048 × 1,024 matrix multiplied by a 1,024 × 4,096 matrix, I packed the inputs into FP16 and accumulated products in FP32 with [Volta `mma.sync` instructions](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task03/src/kernels/cu/matrix_05_multiply_wmma.cu). The timings include input packing.

| Revision | Median time | Throughput |
| :--- | ---: | ---: |
| [Submitted solution · `8770cc3`](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6128087099) | 0.280 ms | **61.37 TFLOP/s** |
| [Earlier experiment · `22231ec`](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/405#issuecomment-6127620133) | 0.267 ms | **64.28 TFLOP/s** |

The submitted version had a median relative error of 0.000265 against the CPU reference. The 99th percentile was 0.0169.

## Run the ray tracer

The [task08 branch](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) includes the Gnome model. On Linux, use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the CUDA Toolkit and the Vulkan SDK with `glslc`. See the [course setup scripts](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08/scripts/linux) for dependencies.

```sh
git clone --single-branch --branch task08 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --target main_linear_bvh --parallel 2
./build/main_linear_bvh 1
```

Here `86` is the CUDA architecture for my RTX 3050 and `1` is its device index. Adjust both for your machine. If you have several devices, run the executable without an argument to list them.

Find the two images from the GPU-built tree with `results/gnome/framebuffer_*_with_gpu_lbvh.bmp`. The program prints `Results are incomplete!` if you skip the larger [Powerplant and San Miguel downloads](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08#датасеты).

[Back to solutions](#solutions) · [Course materials](COURSE_RU.md) · [Lecture slides](slides/) · [Course leaderboard](https://github.com/GPGPUCourse/GPGPUTasks2026/blob/main/LEADERBOARD.md)
