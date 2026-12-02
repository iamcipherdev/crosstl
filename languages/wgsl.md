<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z (CrossTL 3.9.0) by the [Coverage workflow](https://github.com/iamcipherdev/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/iamcipherdev/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 403 | 0 | 0 | 1 | 332 on vulkan-lavapipe | naga (30.0.1) |
| input | 100.0 % | 400 | 0 | 0 | 4 | 332 on vulkan-lavapipe | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 22/22 | 22/22 |
| control-flow | 56/56 | 56/56 |
| function | 145/145 | 142/142 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 57/57 | 57/57 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [97.2 %](../pairs/wgsl-to-cuda.md) | 207 | 6 | 0 | 3 | compile-only |
| WGSL | GLSL ES | [98.6 %](../pairs/wgsl-to-gles.md) | 346 | 5 | 0 | 5 | compile-only |
| WGSL | GLSL | [98.6 %](../pairs/wgsl-to-glsl.md) | 356 | 5 | 0 | 4 | yes |
| WGSL | HIP | [97.2 %](../pairs/wgsl-to-hip.md) | 210 | 6 | 0 | 3 | compile-only |
| WGSL | HLSL | [99.1 %](../pairs/wgsl-to-hlsl.md) | 344 | 0 | 3 | 4 | yes |
| WGSL | Mojo | [92.6 %](../pairs/wgsl-to-mojo.md) | 200 | 13 | 3 | 2 | compile-only |
| WGSL | Rust | [93.3 %](../pairs/wgsl-to-rust.md) | 321 | 23 | 0 | 2 | yes |
| WGSL | Slang | [97.5 %](../pairs/wgsl-to-slang.md) | 350 | 2 | 7 | 2 | yes |
| WGSL | SPIR-V | [99.4 %](../pairs/wgsl-to-spirv.md) | 360 | 2 | 0 | 4 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [95.9 %](../pairs/cuda-to-wgsl.md) | 212 | 9 | 0 | 0 | compile-only |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 354 | 0 | 0 | 2 | compile-only |
| GLSL | WGSL | [98.9 %](../pairs/glsl-to-wgsl.md) | 362 | 1 | 3 | 1 | yes |
| HIP | WGSL | [96.0 %](../pairs/hip-to-wgsl.md) | 214 | 9 | 0 | 0 | compile-only |
| HLSL | WGSL | [87.9 %](../pairs/hlsl-to-wgsl.md) | 398 | 54 | 1 | 1 | yes |
| Mojo | WGSL | [64.8 %](../pairs/mojo-to-wgsl.md) | 142 | 75 | 2 | 0 | compile-only |
| OpenCL C | WGSL | [85.9 %](../pairs/opencl-to-wgsl.md) | 195 | 29 | 3 | 0 | compile-only |
| Rust | WGSL | [65.1 %](../pairs/rust-to-wgsl.md) | 243 | 77 | 53 | 1 | yes |
| Slang | WGSL | [87.0 %](../pairs/slang-to-wgsl.md) | 329 | 18 | 31 | 1 | yes |
| SPIR-V | WGSL | [99.5 %](../pairs/spirv-to-wgsl.md) | 362 | 2 | 0 | 1 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 256 | 0 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

### Input

Untested, by reason:

- `no probe for parameters of type __atomic_compare_exchange_result<T>`: `atomicCompareExchangeWeak`
- `no probe for parameters of type __frexp_result_vec<N, T>`: `frexp`
- `no probe for parameters of type __modf_result_vec<N, T>`: `modf`
- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`
