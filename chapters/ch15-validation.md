# Chapter 15: Validation

## Core Idea
GROMACS features are categorized by validation status: validated, experimental, or pending validation. Understanding these categories helps assess simulation reliability.

## Key Concepts
- **Validated features**: Tested extensively, suitable for production use
- **Experimental features**: Not sufficiently tested, not suitable for production simulations
- **Features with validation pending**: New features awaiting systematic testing

## Experimental Features (2026.2)
- CUDA graphs (`GMX_CUDA_GRAPH`)
- NVSHMEM communication (`-DGMX_NVSHMEM=ON`)
- Parallel PME over multiple GPUs with the HIP backend
- H5MD trajectory output
- VkFFT on non-AMD and non-Apple platforms

## Features with Validation Pending
- Neural network potential interface (`nnpot-active`)
- SYCL backend on some platforms
- Fast Multipole Method interface, HIP GPU backend, Colvars and PLUMED interfaces

## Key Takeaways
1. Check validation status before using features in production
2. Experimental features may have known issues — read release notes
3. Report validation results to help the community

## Connects To
- **Ch 3**: Known issues
- **Ch 38**: Release notes

## Terminology

| Term | Notes |
|------|-------|
| validation | Assessment of the reliability of a feature |
| validated features | Suitable for production use |
| experimental features | Not suitable for production simulations |
| validation pending | New features awaiting testing |
| compatibility | Support in the different schemes |
| twin-range | Not supported by either scheme |
| Buckingham potential | Not supported by the Verlet scheme |
| user tables | Custom interaction tables |
| energy group exclusions | Not supported by the Verlet scheme |
| normal modes | Vibrational analysis |
| Neural Network Potentials (NNP) | Not in 2019.6; validation pending in 2026.2 |
| Fast Multipole Method (FMM) | Not in 2019.6; validation pending in 2026.2 |
| MiMiC hybrid QM/MM | Available since GROMACS 2019 |
| vkFFT GPU FFT | Not in 2019.6; experimental in 2026.2 on non-AMD and non-Apple platforms |

**Key concepts**: GROMACS features are managed in tiers according to how mature their validation is. Validated features have been tested extensively and are suitable for production simulations. Experimental features have not received sufficient testing and are not suitable for production simulations; consult the known issues and release notes. The GROMACS 2019.6 manual documents in detail how the group scheme and the Verlet scheme differ in their support for various features. As GROMACS develops, some old features (such as the group cut-off scheme and Buckingham VdW interactions) are being phased out, while newer features that 2019.6 does not have (such as neural network potentials and FMM) have validation pending in 2026.2. Users should follow the release notes to learn the validation status of the latest features.

Sources: GROMACS 2019.6 manual (§3.6, release notes)
