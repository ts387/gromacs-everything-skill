# Chapter 3: Known Issues

## Core Idea
GROMACS 2026.2 has several known platform-specific issues that users should check before compiling and running. These are being actively worked on for future releases.

## Known Issues

### "Cannot find a working standard library" with ROCm Clang
- **Symptom**: CMake fails to find standard library when using ROCm-bundled Clang
- **Workaround**: Install a compatible C++ standard library (e.g. `libstdc++-12-dev` on Ubuntu 22.04) or set `-DGMX_GPLUSGPLUS_PATH=/path/to/bin/g++`
- **Status**: Under investigation

### Expanded Ensemble Does Not Checkpoint Correctly
- **Symptom**: Checkpoint files from expanded ensemble simulations did not record successful MC steps that fell on checkpoint steps (legacy simulator only)
- **Impact**: Restarts from checkpoint may not be exact
- **Workaround**: Avoid relying on checkpoint restarts for expanded ensemble simulations
- **Status**: Checkpointing is disabled in the legacy simulator; it works correctly in the modular simulator

### GCC 12-14 on POWER9 Architectures
- **Symptom**: Compilation issues or incorrect code generation with GCC 12-14 on POWER9
- **Workaround**: Use GCC 11 or test thoroughly with specific GCC version
- **Status**: Known compatibility issue

### NbnxmTest Crash with oneAPI 2024.1
- **Symptom**: The NbnxmTest (non-bonded kernel test) crashes when built with Intel oneAPI 2024.1
- **Impact**: Test suite failure, potential runtime issues with non-bonded calculations on SYCL backend
- **Workaround**: Use oneAPI 2024.2 or newer
- **Status**: Resolved in oneAPI 2024.2

### Severe Performance Regression with SVE and LLVM 20
- **Symptom**: Significant performance degradation on ARM SVE-enabled processors when compiled with LLVM 20
- **Impact**: Reduced simulation throughput on ARM-based HPC systems (e.g., NVIDIA Grace)
- **Workaround**: Use GCC instead of LLVM/Clang on SVE platforms
- **Status**: Expected to be fixed in LLVM 21

### CMake OpenMP_CUDA Detection Issue on Windows
- **Symptom**: CMake fails to detect OpenMP_CUDA correctly on Windows
- **Impact**: May prevent GPU-accelerated builds on Windows
- **Workaround**: Use the `-G Ninja` generator, or set `-DOpenMP_CUDA_FLAGS=-Xcompiler=-openmp -DOpenMP_CUDA_LIB_NAMES=""` manually
- **Status**: Known issue with CMake's FindOpenMP on Windows

## Key Takeaways
1. Always check known issues before compiling — your platform may be affected
2. GCC is generally the safest compiler choice across all platforms
3. GPU builds (CUDA/HIP/SYCL) require extra attention to compiler and driver versions
4. Expanded ensemble users should be cautious about checkpoint restarts

## Connects To
- **Ch 2**: Installation guide — platform-specific compilation instructions
- **Ch 11**: Performance tuning — platform-specific optimization

## Terminology

| Term | Notes |
|------|-------|
| known issues | Specific platforms/compilers |
| compatibility | Compiler/hardware combinations |
| fatal error | Serious compile-time/run-time problem |
| warning message | Acceptable, or needs attention |
| tested platforms | Officially verified configurations |
| benchmark | Performance reference data |
| cross-compilation | Compiling between different architectures |
| platform-specific notes | Special requirements of each architecture |
| build failure | Error during compilation |
| performance regression | Significant drop in performance |
| checkpoint | Checkpoint issue with expanded ensemble (known issue in 2026.2) |
| standard library | libstdc++ compatibility |
| SIMD mismatch | Incompatible CPU instruction set |

**Key concepts**: GROMACS may have specific compatibility issues on different platforms. Common types of known issues include: incompatible compiler versions (such as xlc 16.1 on POWER), GPU driver/toolkit version conflicts, and performance degradation caused by SIMD instruction set mismatches. Users should check the list of known issues before building and use the recommended latest compiler version (gcc is the best choice). If you run into problems, first check the detection results in the CMake cache to confirm that the compiler, FFT library, and GPU backend are configured correctly. For emerging architectures such as ARM, the choice of compiler and math library versions is especially critical.

Sources: GROMACS 2019.6 manual (§2.4-2.6)
