<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# GLSL ES

Measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z (CrossTL 3.9.0) by the [Coverage workflow](https://github.com/iamcipherdev/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 535 | 0 | 0 | 7 | compile-only | glslangValidator (Glslang Version: 11:16.6.0) |
| input | 100.0 % | 535 | 0 | 0 | 7 | compile-only | glslangValidator (Glslang Version: 11:16.6.0) |

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 28/28 | 28/28 |
| control-flow | 59/59 | 59/59 |
| function | 225/225 | 225/225 |
| graphics | 41/41 | 41/41 |
| operator | 51/51 | 51/51 |
| resource | 63/63 | 63/63 |
| stage | 6/6 | 6/6 |
| type | 62/62 | 62/62 |

## Translation pairs

The cells of the translation matrix that translate GLSL ES straight to another language or another language straight to it, measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| GLSL ES | CUDA | [100.0 %](../pairs/gles-to-cuda.md) | 238 | 0 | 0 | 2 | compile-only |
| GLSL ES | GLSL | [100.0 %](../pairs/gles-to-glsl.md) | 535 | 0 | 0 | 7 | compile-only |
| GLSL ES | HIP | [100.0 %](../pairs/gles-to-hip.md) | 239 | 0 | 0 | 2 | compile-only |
| GLSL ES | HLSL | [97.6 %](../pairs/gles-to-hlsl.md) | 373 | 8 | 1 | 7 | compile-only |
| GLSL ES | Mojo | [94.7 %](../pairs/gles-to-mojo.md) | 213 | 11 | 1 | 2 | compile-only |
| GLSL ES | Rust | [96.8 %](../pairs/gles-to-rust.md) | 391 | 12 | 1 | 5 | compile-only |
| GLSL ES | Slang | [97.9 %](../pairs/gles-to-slang.md) | 428 | 9 | 0 | 7 | compile-only |
| GLSL ES | SPIR-V | [99.4 %](../pairs/gles-to-spirv.md) | 464 | 3 | 0 | 7 | compile-only |
| GLSL ES | WebGL | [100.0 %](../pairs/gles-to-webgl.md) | 22 | 0 | 0 | 0 | compile-only |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 354 | 0 | 0 | 2 | compile-only |
| CUDA | GLSL ES | [99.6 %](../pairs/cuda-to-gles.md) | 239 | 1 | 0 | 2 | compile-only |
| GLSL | GLSL ES | [99.8 %](../pairs/glsl-to-gles.md) | 537 | 1 | 0 | 7 | compile-only |
| HIP | GLSL ES | [99.6 %](../pairs/hip-to-gles.md) | 240 | 1 | 0 | 2 | compile-only |
| HLSL | GLSL ES | [94.5 %](../pairs/hlsl-to-gles.md) | 377 | 22 | 0 | 7 | compile-only |
| Mojo | GLSL ES | [63.8 %](../pairs/mojo-to-gles.md) | 146 | 69 | 14 | 2 | compile-only |
| OpenCL C | GLSL ES | [97.9 %](../pairs/opencl-to-gles.md) | 231 | 5 | 0 | 2 | compile-only |
| Rust | GLSL ES | [68.3 %](../pairs/rust-to-gles.md) | 295 | 133 | 4 | 5 | compile-only |
| Slang | GLSL ES | [96.7 %](../pairs/slang-to-gles.md) | 441 | 15 | 0 | 7 | compile-only |
| SPIR-V | GLSL ES | [94.7 %](../pairs/spirv-to-gles.md) | 430 | 24 | 0 | 7 | compile-only |
| WebGL | GLSL ES | [100.0 %](../pairs/webgl-to-gles.md) | 298 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [98.6 %](../pairs/wgsl-to-gles.md) | 346 | 5 | 0 | 5 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`

### Input

Untested, by reason:

- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_NV_fragment_shader_interlock` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `the probe itself is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the probe itself is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the probe itself is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`
