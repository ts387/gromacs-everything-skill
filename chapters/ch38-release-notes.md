# Chapter 38: Release Notes

## Core Idea
GROMACS 2026.2 is a patch release focusing on bug fixes, platform compatibility improvements, and performance enhancements. Release notes are available online at http://manual.gromacs.org/current/release-notes/index.html.

## Key Changes in 2026.2
- deltaH history is restored correctly from checkpoints written between `nstdhdl` steps
- PME mixed mode (spread/gather on GPU, FFT and solve on CPU) and `mdrun -ddorder cartesian` with PME-only ranks fixed
- Performance fix for the GPU free-energy kernel (`-nbfe gpu` with Gapsys soft-core)
- AMBER14SB and AMBER19SB: Lennard-Jones fudge factor and SPC atom types corrected
- SYCL backend updates for Intel oneAPI
- CMake now stops if cuFFTMp, HeFFTe or NVSHMEM is requested without `GMX_MPI`

## Release History
- **2026.2**: Bug fixes, platform compatibility (May 2026)
- **2026.1**: Previous patch release
- **2026**: Major release with new features

## Known Limitations
- See Ch 3 for known issues affecting 2026.2
- Expanded ensemble checkpoint issue
- SVE performance regression with LLVM 20
- NbnxmTest crash with oneAPI 2024.1

## Key Takeaways
1. 2026.2 is a bug-fix release — no major new features
2. Check known issues before upgrading
3. The expanded ensemble checkpoint issue is still open in 2026.2
4. Online release notes have full changelog

## Connects To
- **Ch 3**: Known issues
- **Ch 15**: Validation status

## Terminology

| Term | Notes |
|------|-------|
| Release Notes | Description of the changes in each GROMACS version |
| Version | GROMACS 4.6, 5.0, 2019.6, 2026, 2026.2, etc. |
| gmx Wrapper Binary | Introduced in version 5.0; format: gmx <tool> |
| Symbolic Links | Version 5.0 is backward compatible with the old tool names |
| Backward Compatibility | Only version 5.0 created symbolic links for the old tool names by default; since 5.1 there are none |
| Verlet Cutoff Scheme | Version 4.6 supports two cut-off schemes |
| Group Scheme | Cut-off scheme based on groups of particles; no longer recommended |
| Cutoff Scheme | Verlet scheme vs. group scheme |
| Charge Groups | Required by the plain cut-off electrostatics algorithm |
| User Table Potential | Supported in the group scheme; yet to be implemented for the Verlet scheme |
| Native GPU Support | CUDA GPU acceleration since version 4.6 |
| Free Volume | Computed using Monte Carlo sampling (version 5.0) |
| gmx sasa (SASA Surface Area) | Rewritten and renamed in version 5.0 |
| Application Programming Interface (API) | FFTW-compatible API |
| CMake | Build system |
| Thread-MPI | Single-node parallelization |
| Message Passing Interface (MPI) | Standard parallel communication protocol |
| Regression Tests | Tests are downloaded and run automatically |
| GMX_SIMD | Selects the SIMD instruction set for the CPU architecture |
| Known Issues | Known issues affecting specific versions |
| Patch Release | Version that fixes bugs (e.g. 2019.6) |
| Major Release | Contains new features |
| Free Energy Calculation (FEP) | Free-energy perturbation/thermodynamic integration |
| Module System | Manages different GROMACS installations |
| gmx tune_pme (PME Tuning) | Optimizes the PME parameters |
| Test Suite | Contains regression tests and unit tests |
| Energy Drift | Importance of temperature control |
| Memory Leak | A common problem fixed in the tools |

Sources: GROMACS 2019.6 manual (§1.1 Introduction, §1.2 Release notes, §5.0 version, gmxapi)
