# Chapter 15: Validation

## Core Idea
GROMACS features are categorized by validation status: validated, experimental, or pending validation. Understanding these categories helps assess simulation reliability.

## Key Concepts
- **Validated features**: Tested extensively, suitable for production use
- **Experimental features**: Implemented but not fully validated — use with caution
- **Features with validation pending**: New features awaiting systematic testing

## Experimental Features (2026.2)
- Expanded ensemble checkpointing (known issue)
- MiMiC QM/MM coupling
- Neural Network Potentials (NNP)
- Fast Multipole Method (FMM)
- Multiple Time Stepping (MTS)

## Features with Validation Pending
- GPU FFT with vkFFT for some backends
- SYCL backend on some platforms
- New NNP architectures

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
| experimental features | Use with caution |
| validation pending | New features awaiting testing |
| compatibility | Support in the different schemes |
| twin-range | Not supported by the group scheme |
| Buckingham potential | Not supported by the Verlet scheme |
| user tables | Custom interaction tables |
| energy group exclusions | Not supported by the Verlet scheme |
| normal modes | Vibrational analysis |
| Neural Network Potentials (NNP) | Experimental feature |
| Fast Multipole Method (FMM) | Experimental feature |
| MiMiC hybrid QM/MM | Experimental feature |
| vkFFT GPU FFT | Validation pending for some backends |

**Key concepts**: GROMACS features are managed in tiers according to how mature their validation is. Validated features have been tested extensively and are suitable for production simulations. Experimental features have been implemented but not yet fully validated; use them with caution and consult the known issues and release notes. The GROMACS 2019.6 manual documents in detail how the group scheme and the Verlet scheme differ in their support for various features. As GROMACS develops, some old features (such as the group cut-off scheme and Buckingham VdW interactions) are being phased out, while new features (such as neural network potentials and FMM) are at the experimental stage. Users should follow the release notes to learn the validation status of the latest features.

Sources: GROMACS 2019.6 manual (§3.6, release notes)
