# About me

My main interest is research in machine learning, but here I’m just trying to enjoy coding in a world dominated by AI.

## Open-source contributions

### [Apple, mlx](https://github.com/ml-explore/mlx)

Extended MLX’s numerical API with a new operation across the CPU, Metal, and CUDA backends.
Improved Python type definitions to match runtime behavior, fixing type-checking errors for valid API calls.

- Fixed precision loss in the CPU Hadamard transform for FP16 and BF16 inputs by keeping intermediate results in FP32. Large BF16 transforms ran up to 2.7× faster. [#5041](https://github.com/ml-explore/mlx/pull/5041)
- Added `signbit` operation for `cpu`, `metal` and `cuda` for all supported `dtype` and with vectorization. [#4959](https://github.com/ml-explore/mlx/pull/4959)
- Corrected scalar-input type annotations for 33 operations. [#4978](https://github.com/ml-explore/mlx/pull/4978)
- Corrected the optional `step` argument in `arange`. [#4855](https://github.com/ml-explore/mlx/pull/4855)
- Fixed optional metadata typing and documentation for `save_gguf`. [#4942](https://github.com/ml-explore/mlx/pull/4942)
- Aligned positional and keyword argument signatures for `astype`, `roll`, `count_nonzero`, and `vecdot`. [#4944](https://github.com/ml-explore/mlx/pull/4944)

### [OpenAI/Astral, ty](https://github.com/astral-sh/ty)

Improved type analysis, diagnostic suggestions, and Python environment discovery.

- Added suggestions to use `self.<attribute>` when an unresolved name matches an instance attribute. [#18444](https://github.com/astral-sh/ruff/pull/18444)
- Recognized lambdas as `types.FunctionType` instances, enabling typed access to attributes such as `__code__`. [#18431](https://github.com/astral-sh/ruff/pull/18431)
- Added support for legacy generic annotations such as `typing.List[T]` and `typing.Dict[K, V]`. [#18404](https://github.com/astral-sh/ruff/pull/18404)
- Added diagnostics for functions whose implicit `None` return conflicts with their return annotation. [#18359](https://github.com/astral-sh/ruff/pull/18359)
- Added `async with` suggestions when asynchronous context managers are used in regular `with` statements. [#18299](https://github.com/astral-sh/ruff/pull/18299)
- Added Python environment discovery through `CONDA_PREFIX`, supporting Conda and Pixi environments. [#18267](https://github.com/astral-sh/ruff/pull/18267)
