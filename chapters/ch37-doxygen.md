# Chapter 37: Doxygen Documentation

## Core Idea
GROMACS provides Doxygen-generated API documentation for developers. The Doxygen docs cover the internal C++ class hierarchy, module structure, and API reference for all GROMACS components.

## Key Components Documented
- **MD modules**: Integrator, force calculation, constraints, coupling
- **NB (non-bonded)**: Neighbor search, pair interactions, PME
- **GPU backends**: CUDA, OpenCL, SYCL, HIP kernel interfaces
- **Analysis tools**: Trajectory analysis framework
- **File I/O**: Format readers/writers (.tpr, .xtc, .edr, etc.)
- **Utility libraries**: SIMD abstraction, random numbers, selection engine

## Accessing Doxygen Docs
- Online: https://manual.gromacs.org/current/doxygen/html-full/index.xhtml
- Build locally: `make doxygen-all` in the build directory
- Module overview: mainpage.md under `docs/doxygen/` in the source tree

## Key Takeaways
1. Doxygen docs are the primary API reference for GROMACS developers
2. Available online at manual.gromacs.org/current/doxygen
3. Covers all internal modules with class hierarchy and dependencies

## Connects To
- **Ch 36**: Developer guide and contribution workflow

## Terminology

| Term | Notes |
|------|-------|
| Doxygen Documentation | API reference, including the class hierarchy and dependencies |
| API Documentation | Internal C++ class hierarchy and module structure of GROMACS |
| Module Structure | MD modules, non-bonded module, GPU backends, etc. |
| Class Hierarchy | Inheritance and dependency relationships of the C++ classes |
| MD Modules | Integrator, force calculation, constraints, coupling |
| Non-Bonded (NB) Interactions | Neighbor search, pair interactions, PME |
| GPU Backend | CUDA/OpenCL kernel interfaces |
| Analysis Framework | Trajectory analysis framework |
| File I/O | Reading and writing of formats such as TPR/TRR/EDR |
| Utility Libraries | SIMD abstraction, random numbers, selection engine |
| Building Documentation | build target doxygen-all (GMX_BUILD_HELP only controls man pages and shell completions) |
| mainpage.md | Module overview file in the source tree |
| Mixed Precision / Double Precision | Mixed precision by default; cmake -DGMX_DOUBLE=on |
| User Manual | Online and PDF versions of the GROMACS user manual |
| Sphinx | Documentation build tool |
| gmxapi-cppdocs | Build target; generates its output in docs/api-user |
| Installation Guide | GROMACS installation documentation |
| Reference Manual | Chapter 5 of the manual; implementation details |
| User Guide | Chapter 3 of the manual; contains quick setup and brief explanations |

Sources: GROMACS 2019.6 manual (§5 Reference manual, gmxapi external API, §2 Installation guide)
