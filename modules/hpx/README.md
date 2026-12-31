# HPX Bazel Central Registry Overlay

This directory contains the Bazel 9+ (Bzlmod) build overlay for
[HPX](https://github.com/TheHPXProject/hpx) on Linux.

## How the overlay is generated

- **`overlay/BUILD.bazel`**: Defines the core (`:hpx_core`, `:hpx_core_headers`),
  distributed (`:hpx_full`, `:hpx_full_headers`, `:hpx_init`, `:hpx_wrap`),
  default alias (`:hpx`), and manual C++20 module (`:hpx_core_module`,
  `:hpx_full_module`) targets, plus configuration flags (`--@hpx//:std_module`,
  `--@hpx//:hwloc`, `--@hpx//:with_distributed_runtime`,
  `--@hpx//:datapar_backend`).
- **`overlay/bazel/codegen.bzl`**: Pure-Starlark rules expanding HPX's upstream
  `.in` templates directly (`hpx/config/defines.hpp`, `config_strings.hpp`,
  `version.hpp`, `cache_line_size.hpp`, `modules_enabled.hpp`,
  `std_headers.hpp`, `third_party_headers.hpp`,
  `configured_iteration_factors.hpp`, `static_parcelports.hpp`, per-module
  `hpx/modules/<mod>.hpp` umbrella headers, and `hpx_core.cppm` /
  `hpx_full.cppm`).
- **`overlay/bazel/standard_headers.bzl`**: Reproducible Bzlmod extension that
  parses upstream `cmake/standard_headers.inc` directly at repository fetch
  time into `@hpx_std_headers//:defs.bzl`.
- **`overlay/bazel/core_modules.bzl` & `overlay/bazel/full_modules.bzl`**:
  Declarative module lists and umbrella-header include/exclude metadata
  derived from upstream `libs/{core,full}/*/CMakeLists.txt`.
- **`overlay/bazel/default_defines.bzl`**: Linux default `HPX_HAVE_*` defines
  matching HPX's CMake defaults.

## Scope

- Tested on Linux (`x86_64` and `arm64`) with GCC ≥ 12 / Clang ≥ 16 and
  `--cxxopt=-std=c++20` (or newer).
- Covers `libs/core`, `libs/full` (TCP parcelport), `init/`, and `wrap/`.
- Excludes optional-SDK modules (CUDA/HIP/SYCL, MPI, GASNet, LCI, LCW,
  OpenSHMEM, NCCL, UCX, Likwid, Thrust, Tracy), `components/`, and
  `supervision` (which is off by default in CMake).
