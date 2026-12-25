[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task00) · OpenCL

# OpenCL device explorer

Two OpenCL platforms on one laptop reported different cache line sizes, memory limits and language versions. I wrote a C++ command-line tool to see what a kernel can use on each device before choosing where to run it.

![Intel OpenCL reports a 64-byte cache line on a Ryzen CPU. NVIDIA CUDA reports 128 bytes on an RTX 3050 GPU.](docs/images/devices.svg)

## One machine, two runtimes

This is a local run of `enumDevices`. The platform name identifies the OpenCL implementation. The device name identifies the processor. That distinction explains why the Intel runtime lists an AMD CPU.

| Reported property | Ryzen 7 6800HS | GeForce RTX 3050 Laptop |
| :--- | ---: | ---: |
| Device type | CPU | GPU |
| Global memory | 14,724 MiB | 3,790 MiB |
| Cache line | 64 bytes | 128 bytes |
| OpenCL C | 3.1 | 1.2 |
| Compiler available | Yes | Yes |

## Reading a device

In [`main.cpp`](src/main.cpp), I enumerate devices of all types under each platform. For every property, I call `clGetDeviceInfo` once to get the byte count, allocate a buffer of that size, then call it again for the value. The same query handles a short integer property and a long list of extension names.

For double precision, a single yes or no hides useful information. I decode the bits in `CL_DEVICE_DOUBLE_FP_CONFIG` to show which rounding modes, denormalized values and fused multiply-add operations the runtime supports.

## Run locally

Use a C++17 compiler, CMake, Ninja and an installed OpenCL runtime. The repository includes the OpenCL headers and loader.

```sh
git clone --single-branch --branch task00 https://github.com/Jigokuraku01/GPGPUTasks2026.git
cd GPGPUTasks2026
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2 --target enumDevices
./build/enumDevices
```

---

[All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Matrix addition →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task01/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task00)
