# Chapter 2: Installation Guide

## Core Idea
GROMACS is built from source using CMake with extensive options for compilers, parallelization (MPI/OpenMP), GPU acceleration (CUDA/OpenCL/SYCL/HIP), and optional libraries. The standard build is: `cmake .. -DGMX_GPU=CUDA && make -j && make install`.

## Frameworks Introduced
- **Quick installation**: `tar xfz gromacs-2026.2.tar.gz && cd gromacs-2026.2 && mkdir build && cd build && cmake .. -DGMX_GPU=CUDA -DGMX_FFT_LIBRARY=fftw3 && make -j && make install` — for single workstation
- **Cluster installation**: Same but with `-DGMX_MPI=ON` for multi-node; source `GMXRC` after install

## Key Concepts

### Prerequisites
- **Platform**: Linux, macOS, Windows (native compilers, e.g. MSVC), Cray
- **Compiler**: GCC recommended (newest version). Known issues with GCC 12-14 on POWER9. Clang works but check OpenMP support
- **CMake**: Version 3.28 or newer required
- **FFT library**: FFTW3 recommended. MKL or vkFFT (for GPU) alternatives. Compile FFTW yourself with correct x86 flags
- **MPI**: OpenMPI recommended for multi-node. Thread-MPI included for single-node
- **OpenMP**: Required for threading. Check compiler support

### GPU Backends
| Backend | CMake Flag | Platform |
|---|---|---|
| CUDA | `-DGMX_GPU=CUDA` | NVIDIA GPUs (recommended) |
| OpenCL | `-DGMX_GPU=OpenCL` | Cross-vendor (legacy) |
| SYCL/DPC++ | `-DGMX_GPU=SYCL -DGMX_SYCL=DPCPP` | Intel GPUs (recommended); AMD/NVIDIA experimental |
| SYCL/ACPP | `-DGMX_GPU=SYCL -DGMX_SYCL=ACPP` | AdaptiveCpp (AMD recommended) |
| HIP | `-DGMX_GPU=HIP` | AMD GPUs |

### Key CMake Options
| Option | Purpose | Default |
|---|---|---|
| `-DGMX_GPU` | GPU backend | `OFF` |
| `-DGMX_MPI` | MPI parallelization | `OFF` |
| `-DGMX_OPENMP` | Threading | `ON` |
| `-DGMX_FFT_LIBRARY` | FFT library | `fftw3` |
| `-DGMX_SIMD` | CPU SIMD level | Auto-detected |
| `-DGMX_DOUBLE` | Double precision | `OFF` |
| `-DGMX_BUILD_OWN_FFTW` | Build bundled FFTW | `OFF` |
| `-DGMX_USE_RDTSCP` | Low-level timing | `ON` (x86) |
| `-DBUILD_SHARED_LIBS` | Shared libraries | `ON` |
| `-DGMX_PREFER_STATIC_LIBS` | Static linking | `OFF` |
| `-DREGRESSIONTEST_PATH` | Test path | None |
| `-DGMX_GPU_NB_CLUSTER_SIZE` | GPU cluster size | 4 (SYCL/DPC++) / 8 (SYCL/ACPP) |
| `-DGMX_GPU_FFT_LIBRARY` | GPU FFT library | cuFFT for CUDA, VkFFT for HIP and SYCL/ACPP |

### Build Types
- **Release** (default): Optimized, no debug symbols
- **Debug**: For development, very slow
- **RelWithDebInfo**: Optimized with debug symbols — useful for profiling
- **MinSizeRel**: Size-optimized

## Code Examples
```bash
# Typical workstation build (NVIDIA GPU)
cmake .. -DGMX_GPU=CUDA -DGMX_FFT_LIBRARY=fftw3 \
         -DCMAKE_INSTALL_PREFIX=/opt/gromacs
make -j$(nproc)
make install
source /opt/gromacs/bin/GMXRC

# Cluster build (CPU-only with MPI)
cmake .. -DGMX_MPI=ON -DGMX_OPENMP=ON \
         -DGMX_FFT_LIBRARY=fftw3
make -j

# AMD GPU build
cmake .. -DGMX_GPU=HIP -DGMX_FFT_LIBRARY=fftw3

# Test the build
make check
```

## Worked Example
Building GROMACS 2026.2 on a Linux workstation with NVIDIA GPU:
1. Download: `wget https://ftp.gromacs.org/gromacs/gromacs-2026.2.tar.gz`
2. Extract: `tar xfz gromacs-2026.2.tar.gz && cd gromacs-2026.2`
3. Configure: `mkdir build && cd build && cmake .. -DGMX_GPU=CUDA`
4. Build: `make -j16` (adjust core count)
5. Test: `make check` (configure with -DREGRESSIONTEST_DOWNLOAD=ON, or download the regression tests and set REGRESSIONTEST_PATH)
6. Install: `make install`
7. Setup: `source /usr/local/gromacs/bin/GMXRC`

## Key Takeaways
1. Always use mixed precision (the default) unless you specifically need double (normal mode analysis)
2. Compile FFTW yourself with `--enable-sse2 --enable-avx --enable-avx2` on x86 for best performance
3. Use newest compiler and GPU driver versions
4. GCC gives best performance on x86 and POWER
5. AVX2 preferred over AVX512 in GPU or highly parallel MPI runs
6. Check `GMX_SIMD` is correct for your CPU architecture — log file warns if suboptimal

## Connects To
- **Ch 11**: Performance tuning after installation
- **Ch 3**: Known issues with specific compiler/platform combinations
- **Ch 12**: Common build errors

## Terminology

| Term | Notes |
|------|-------|
| out-of-source build | Approach recommended with CMake |
| build directory | Separate from the source directory |
| compiler | Latest version of gcc recommended |
| Fast Fourier Transform (FFT) | Required library, FFTW3 recommended |
| single/double precision | Mixed-precision mode is the default |
| SIMD instruction set | SSE2, AVX, AVX2, AVX-512, etc. |
| MPI parallelization | MPI is needed for multi-node runs |
| OpenMP threading | Parallelization within a single node |
| CUDA GPU acceleration | NVIDIA GPUs |
| OpenCL GPU acceleration | Cross-vendor GPUs |
| shared/static libraries | Linking method |
| regression test path | Verifies that the build is correct |
| install prefix | CMAKE_INSTALL_PREFIX |
| Debug build type | Used during development |
| build mdrun only | Cluster back-end nodes |

**Key concepts**: GROMACS uses the CMake build system (version 3.4.3+). The recommended procedure is an "out-of-source build": create a separate build directory outside the source directory. The most important build options include: -DGMX_GPU=ON to enable GPU acceleration (CUDA, or OpenCL with -DGMX_USE_OPENCL=ON), -DGMX_MPI to enable MPI, and -DGMX_FFT_LIBRARY to select the FFT library. For most users FFTW3 provides the best performance, and -DGMX_BUILD_OWN_FFTW=ON can be used to have CMake download and build it automatically. Mixed precision (the default) is sufficient for the vast majority of simulations. After the build completes, use make check to verify correctness and source GMXRC to set up the environment.

Sources: GROMACS 2019.6 manual (§2.1-2.3)
