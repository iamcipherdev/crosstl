# CrossTL translation matrix: GLSL to Slang

Measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z by the [Coverage workflow](https://github.com/iamcipherdev/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.1 %: 476 supported, 14 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>14 gaps: 14 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.slang-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array 'position' is not a resource array: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of` (7): `tessellation-control`, `tessellation-domain-isolines`, `tessellation-domain-quads`, `tessellation-evaluation`, `tessellation-level-input`, `tessellation-patch-input`, `tessellation-patch-output`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: call to beginInvocationInterlockARB: beginInvocationInterlockARB is a built-in function of another language, and Slang declares no function of that name; call to endInvocationInterlockARB: endInvocationInterlockARB is a built-in function of another language, and Slan` (2): `rasterizer-ordered-buffer`, `rasterizer-ordered-image`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to fwidth_coarse: fwidth_coarse is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `fwidthCoarse`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to fwidth_fine: fwidth_fine is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `fwidthFine`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to interpolate_at_centroid: interpolate_at_centroid is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `interpolateAtCentroid`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to interpolate_at_sample: interpolate_at_sample is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `interpolateAtSample`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`

</details>
