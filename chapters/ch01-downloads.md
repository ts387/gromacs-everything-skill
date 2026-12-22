# Chapter 1: Downloads

## Core Idea
GROMACS 2026.2 source code and regression tests are distributed via FTP/HTTPS from the official servers. Source compilation is the primary installation method.

## Key Concepts
- **Source tarball**: `gromacs-2026.2.tar.gz` from ftp.gromacs.org (md5: 74c859cb7f53919f9c7760c287b43323)
- **Regression tests**: `regressiontests-2026.2.tar.gz` for verifying build correctness (md5: 074be6e754e7db6e89a1c78347a1d0ac)
- **Other versions**: Available at the GROMACS website

## Key Takeaways
1. Always verify md5sum after download to ensure file integrity
2. Regression tests should be downloaded separately and used to validate your build
3. Source compilation is the standard way to get GROMACS — binary packages are not officially distributed

## Connects To
- **Ch 2**: Installation guide — what to do after downloading

## Terminology

| Term | Notes |
|------|-------|
| molecular dynamics simulation | MD |
| source code | Archive format .tar.gz |
| regression tests | Used to verify that the build is correct |
| md5sum / checksum | Verifies file integrity |
| Newton's equations of motion | Theoretical basis |
| free software | LGPL license |
| non-bonded interactions | The most time-consuming calculation in a simulation |
| SIMD (Single Instruction Multiple Data) | Instruction-level parallelism |
| GPU acceleration | Based on CUDA or OpenCL |
| C preprocessor (cpp) | #include mechanism of topology files |
| endianness | Files are hardware independent |
| lossy compression | Compressed storage of trajectory coordinates |
| trajectory viewer | Built-in gmx view |
| thread-MPI | Single-node parallelization |

**Key concepts**: GROMACS is a versatile molecular dynamics simulation package that can be used to simulate the Newtonian equations of motion for systems with hundreds to millions of particles. It is primarily designed for biochemical molecules (proteins, lipids, nucleic acids), but since it is extremely fast at calculating the non-bonded interactions, it is also widely used for non-biological systems such as polymers. The algorithms in the GROMACS code are highly optimized, and GPU acceleration has been built in since version 4.6. After downloading the source code and regression tests from the official website, verify the md5sum to ensure file integrity.

Sources: GROMACS 2019.6 manual (§1.1-1.3)
