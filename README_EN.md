[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task10) · CUDA · [V100 benchmark](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011)

# A software rasterizer in CUDA

My first CUDA rasterizer took **75.03 ms** per frame on San Miguel. After optimizing the pipeline I measured **9.07 ms** on the same Tesla V100. Each pixel stores a visible surface normal as RGB. Follow the columns on the left to see the colors change as the surfaces turn away from the camera.

![San Miguel courtyard. Columns, arches, a fountain and leaves are colored by surface orientation.](docs/images/san-miguel.webp)

*San Miguel · 9,980,699 triangles · 3,840 × 2,108 pixels · **9.07 ms** per frame on a Tesla V100.*

## From triangles to pixels

1. [Clip and project](src/kernels/cu/prepare_screen_triangles.cu) the triangles into screen space. The [pipeline](src/kernels/cu/rasterization_pipeline.cu) counts the outputs, computes [offsets](src/kernels/cu/build_offsets.cu) with a prefix scan and fills a compact array.
2. [Bin the triangles](src/kernels/cu/count_tile_triangles.cu) into 16 × 16 pixel tiles. Each tile gets a list of candidates that can reach it.
3. [Rasterize a tile](src/kernels/cu/rasterize_tiles.cu) with one block. Each thread tests a pixel against candidate triangles and keeps the closest fragment.

## Skipping work in dense tiles

Each block has eight warps. Normally each warp covers 16 × 2 pixels. On dense tiles I switch to 8 × 4 regions and use an eight-bit mask to record which regions a triangle can overlap. If a warp’s bit is clear, all 32 lanes skip that triangle.

The [packed representation](src/kernels/cu/rasterization_types.cuh) leaves 24 bits for the triangle ID. The kernel uses masks only when the IDs fit and the tile has at least 512 references.

![Powerplant normal buffer with fine girders and pipes](docs/images/powerplant.webp)

*Powerplant · 12,759,246 triangles · 3,228 × 1,901 pixels.*

## When the optimization pays off

| Scene | [First working version](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7464937129) | [Final version](https://github.com/GPGPUCourse/GPGPUTasks2026/pull/870#issuecomment-7476493011) | Change |
| :--- | ---: | ---: | ---: |
| San Miguel | 75.0306 ms | 9.0711 ms | 8.27× faster |
| Powerplant | 76.9416 ms | 16.9725 ms | 4.53× faster |
| Gnome | 0.8201 ms | 1.3405 ms | 1.63× slower |
| **Mean** | **50.931 ms** | **9.128 ms** | **5.58× faster** |

Each scene uses the median of 100 frames on a Tesla V100. The overall ratio compares the means of those three medians across two CUDA revisions. It includes all changes between the revisions. The earlier implementation still wins on the 764-triangle Gnome.

## Comparing pixels with the CPU

<p align="center">
  <img src="docs/images/gnome.webp" width="360" alt="Faceted Gnome rendered with surface normals">
</p>

The [reference check](src/main_rasterization.cpp#L339-L343) counts a pixel if any color channel differs by more than one level. Gnome and San Miguel had zero such pixels. Powerplant had **39 out of 6,136,428**. Compare the same Gnome mesh in the [ray tracer](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_EN.md).

## Run locally

Use CMake 3.20+, Ninja, a C++17 compiler, GoogleTest, the Vulkan SDK with `glslc` and the CUDA Toolkit. Replace `86` with your GPU’s compute capability without the decimal point. See the [Linux dependencies](scripts/linux/).

```sh
git clone --single-branch --branch task10 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGPU_CUDA_SUPPORT=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --parallel 2 --target main_rasterization
./build/main_rasterization 0
```

The last argument selects a device. Replace `0` with the index of your GPU with both CUDA and Vulkan support.

Gnome is bundled. For the large scenes, unpack [Powerplant](https://casual-effects.com/g3d/data10/research/model/powerplant/powerplant.zip) to `data/powerplant/powerplant.obj` and [San Miguel](https://casual-effects.com/g3d/data10/research/model/San_Miguel/San_Miguel.zip) to `data/san-miguel/san-miguel.obj`. Look for `normals_sw_CUDA.bmp` in each scene’s subdirectory under `results/`.

---

[← GLSL animation](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task09/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task10)
