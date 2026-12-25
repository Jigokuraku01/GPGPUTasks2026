[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task08) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/808#issuecomment-7085823559)

# Ray tracing with a GPU-built BVH

The left image shows which triangle each camera ray hits. The right shows how much of the surrounding hemisphere is blocked. Look under the beard and inside the bag, where nearby surfaces occlude the most light.

| Closest hit · triangle IDs | Any hit · ambient occlusion |
| :---: | :---: |
| ![Individual triangles on the Gnome mesh in different colors](docs/images/face_ids.webp) | ![Soft shadows under the beard and inside the bag](docs/images/ambient_occlusion.webp) |

*Gnome · 764 triangles · 2,177 × 1,901 pixels · eight occlusion rays per visible surface sample.*

## Building a tree on the GPU

The ray tracer can skip thousands of triangles with a single bounding-box test. I built a linear bounding volume hierarchy (LBVH) in CUDA to put nearby triangles together.

1. **Order the triangles.** [Morton codes](src/kernels/cu/morton_codes.cu) interleave ten bits from each coordinate of a normalized centroid. A stable Thrust sort reorders triangle indices by their 30-bit codes.
2. **Connect the nodes.** Each internal node finds its range of sorted keys and a split point from [shared bit prefixes](src/kernels/cu/build_lbvh.cu). The [bounds pass](src/kernels/cu/build_lbvh_bounds.cu) walks up from the leaves. The second child to arrive merges both boxes.
3. **Trace two kinds of rays.** Both traversals use an [explicit stack](src/kernels/cu/ray_tracing_render_using_lbvh.cu). A camera ray searches for the closest triangle. An occlusion ray can stop at the first blocker.

## Construction and rendering costs

| Scene | Triangles | Build the tree | Trace one frame |
| :--- | ---: | ---: | ---: |
| Gnome | 764 | 0.110 ms | 16.20 ms |
| San Miguel | 9,980,699 | 11.02 ms | 780.40 ms |
| Powerplant | 12,759,246 | 13.72 ms | 400.75 ms |

These are separate medians of ten runs on a **Tesla V100**. San Miguel has fewer triangles than Powerplant yet takes almost twice as long to trace.

I also ran Gnome on an **RTX 3050 Laptop GPU**. Brute-force tracing took 492.07 ms per frame. Tracing with my GPU-built tree took **58.69 ms**, plus 0.11 ms to build it. Using the CPU-built tree for the same GPU traversal produced byte-identical triangle ID and occlusion images.

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task08 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_linear_bvh
./build/main_linear_bvh 0
```

The last argument selects a device. Replace `0` with the index of your CUDA GPU.

Gnome is bundled. For the large scenes, unpack [Powerplant](https://casual-effects.com/g3d/data10/research/model/powerplant/powerplant.zip) to `data/powerplant/powerplant.obj` and [San Miguel](https://casual-effects.com/g3d/data10/research/model/San_Miguel/San_Miguel.zip) to `data/san-miguel/san-miguel.obj`. With only Gnome installed, the [driver](src/main_linear_bvh.cpp) reports `Results are incomplete!` after saving `results/gnome/framebuffer_*_with_gpu_lbvh.bmp`.

---

[← Sparse matrices](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task07/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [GLSL animation →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task08)
