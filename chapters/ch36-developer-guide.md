# Chapter 36: Developer Guide

## Core Idea
The GROMACS developer guide covers coding standards, contribution workflow, and testing for developers contributing to the GROMACS source code. GROMACS is written in C++17 with extensive use of SIMD intrinsics and GPU programming.

## Key Concepts

### Contribution Workflow
1. Discuss changes on the GROMACS developer discussion forum
2. Fork the GROMACS GitLab repository
3. Create a feature branch
4. Follow GROMACS coding standards (see Doxygen docs)
5. Submit merge request on GitLab
6. Pass CI (continuous integration) pipeline
7. Code review by core developers

### Coding Standards
- C++17 standard
- clang-format for code formatting
- Extensive use of templates and SIMD abstractions
- GPU code: CUDA, OpenCL, SYCL, HIP backends
- Comprehensive Doxygen documentation

### Testing
- Regression tests: `make check` (requires regressiontests download)
- Unit tests: Google Test framework
- Performance tests: `gmx nonbonded-benchmark`
- CI pipeline: automated testing on multiple platforms

### Build System
- CMake-based with extensive option system
- Separate build for each configuration (CPU, CUDA, HIP, etc.)

## Key Takeaways
1. GROMACS is C++17 with extensive SIMD/GPU abstractions
2. Contributions go through GitLab merge requests
3. All changes require passing CI and code review
4. Regression tests validate correctness across platforms

## Connects To
- **Ch 2**: Build system details
- **Ch 37**: Doxygen API documentation

## Terminology

| Term | Notes |
|------|-------|
| Developer Guide | Explains the GROMACS code development model |
| Contribution | Helping GROMACS develop |
| Coding Standards | C++11 standard, uncrustify |
| Merge Request | GitLab workflow of later versions; in 2019.6 changes are submitted via Gerrit |
| Code Review | Changes are reviewed by core developers |
| Continuous Integration / Deployment (CI/CD) | Automated testing on multiple platforms |
| Regression Tests | make check verifies correctness |
| Unit Tests | Google Test framework |
| Performance Tests | gmx tune_pme (gmx nonbonded-benchmark came in a later version) |
| Build System | CMake-based option system |
| SIMD Intrinsics | C intrinsics are compiled to SIMD instructions |
| GPU Acceleration | CUDA/OpenCL backends |
| Domain Decomposition | Spatial parallelization with communication between cells |
| Cross-Compiling | Building for a different architecture |
| Gerrit | GROMACS code review system |
| Redmine | Issue tracking system |
| Contributors | List of code contributors (preface of Chapter 5) |
| GNU Lesser General Public License (LGPL) | Open-source license used by GROMACS |
| Automatic Gzip Decompression | Compressed files are decompressed automatically when read |
| Endianness | Run input files and trajectory files are hardware-independent |
| Lossy Compression | Compressed output of trajectory coordinates |
| x86/x86_64 | Mainstream processor architectures with SIMD support |
| AVX_512_KNL | Instruction set specific to Xeon Phi Knights Landing |
| Cluster Mode | Quadrant/SNC modes of KNL processors |
| MCDRAM | High-bandwidth stacked memory of Knights Landing |
| gmxapi | External API; dynamically linked library and header files |
| Module System | Manages GROMACS installations for different architectures |
| Thread-MPI | Parallelization on a single-node workstation |
| Cross-Node Parallel | Multi-node parallelization using the MPI communication protocol |

Sources: GROMACS 2019.6 manual (§5.1 Preface, §5.1.2 Free Software, §2 Installation guide, gmxapi external API)
