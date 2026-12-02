<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# CUDA

Measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z (CrossTL 3.9.0) by the [Coverage workflow](https://github.com/iamcipherdev/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/iamcipherdev/crosstl/blob/main/docs/source/backends/cuda.rst) describes how CrossTL translates CUDA.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 718 | 0 | 0 | 0 | compile-only | nvcc: NVIDIA (R) Cuda compiler driver |
| input | 100.0 % | 718 | 0 | 0 | 0 | compile-only | nvcc: NVIDIA (R) Cuda compiler driver |

## Feature lists

- [LLVM 23.1.3 device-side CUDA Math API wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_math.h), pinned at `0d261d1ca552`
- [LLVM 23.1.3 CUDA intrinsic and atomic wrappers](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_device_functions.h), pinned at `0d261d1ca552`
- [LLVM 23.1.3 CUDA warp, cache-hinted load and store, and funnel shift intrinsics](https://github.com/llvm/llvm-project/blob/0d261d1ca552c95a8f007e061c787ac7132fbcbc/clang/lib/Headers/__clang_cuda_intrinsics.h), pinned at `0d261d1ca552`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 18/18 | 18/18 |
| control-flow | 60/60 | 60/60 |
| function | 512/512 | 512/512 |
| operator | 34/34 | 34/34 |
| resource | 45/45 | 45/45 |
| stage | 1/1 | 1/1 |
| type | 48/48 | 48/48 |

## Translation pairs

The cells of the translation matrix that translate CUDA straight to another language or another language straight to it, measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| CUDA | GLSL ES | [99.6 %](../pairs/cuda-to-gles.md) | 239 | 1 | 0 | 2 | compile-only |
| CUDA | GLSL | [100.0 %](../pairs/cuda-to-glsl.md) | 276 | 0 | 0 | 0 | compile-only |
| CUDA | HIP | [100.0 %](../pairs/cuda-to-hip.md) | 532 | 0 | 0 | 0 | compile-only |
| CUDA | HLSL | [100.0 %](../pairs/cuda-to-hlsl.md) | 265 | 0 | 0 | 0 | compile-only |
| CUDA | Mojo | [88.8 %](../pairs/cuda-to-mojo.md) | 239 | 24 | 6 | 0 | compile-only |
| CUDA | Rust | [72.2 %](../pairs/cuda-to-rust.md) | 187 | 47 | 25 | 2 | compile-only |
| CUDA | Slang | [92.3 %](../pairs/cuda-to-slang.md) | 262 | 22 | 0 | 0 | compile-only |
| CUDA | SPIR-V | [97.9 %](../pairs/cuda-to-spirv.md) | 282 | 6 | 0 | 0 | compile-only |
| CUDA | WGSL | [95.9 %](../pairs/cuda-to-wgsl.md) | 212 | 9 | 0 | 0 | compile-only |
| GLSL ES | CUDA | [100.0 %](../pairs/gles-to-cuda.md) | 238 | 0 | 0 | 2 | compile-only |
| GLSL | CUDA | [100.0 %](../pairs/glsl-to-cuda.md) | 244 | 0 | 0 | 0 | compile-only |
| HIP | CUDA | [100.0 %](../pairs/hip-to-cuda.md) | 532 | 0 | 0 | 0 | compile-only |
| HLSL | CUDA | [98.8 %](../pairs/hlsl-to-cuda.md) | 237 | 3 | 0 | 0 | compile-only |
| Mojo | CUDA | [78.8 %](../pairs/mojo-to-cuda.md) | 175 | 46 | 1 | 0 | compile-only |
| OpenCL C | CUDA | [95.4 %](../pairs/opencl-to-cuda.md) | 230 | 9 | 2 | 0 | compile-only |
| Rust | CUDA | [83.7 %](../pairs/rust-to-cuda.md) | 211 | 28 | 13 | 1 | compile-only |
| Slang | CUDA | [98.0 %](../pairs/slang-to-cuda.md) | 248 | 5 | 0 | 0 | compile-only |
| SPIR-V | CUDA | [100.0 %](../pairs/spirv-to-cuda.md) | 249 | 0 | 0 | 2 | compile-only |
| WebGL | CUDA | [0.0 %](../pairs/webgl-to-cuda.md) | 0 | 177 | 0 | 0 | compile-only |
| WGSL | CUDA | [97.2 %](../pairs/wgsl-to-cuda.md) | 207 | 6 | 0 | 3 | compile-only |
