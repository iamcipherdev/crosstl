# CrossTL translation matrix: GLSL to WGSL

Measured on commit [`973611f`](https://github.com/iamcipherdev/crosstl/commit/973611f801d232ad46ce8bfcbdf4251ac160f8d0) at 2026-12-02T11:42:10Z by the [Coverage workflow](https://github.com/iamcipherdev/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.9 %: 362 supported, 1 refused, 3 wrong, 1 untested.

## Gaps

<details>
<summary>4 gaps: 1 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from glslangValidator and naga, the translation computes different results from the native probe` (3): `buffer-row-major-array`, `buffer-row-major-matrix`, `buffer-row-major-non-square`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL resource type image2DMS yet; split texture/sampler/storage bindings are required`: `imageSamples`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
