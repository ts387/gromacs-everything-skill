# Chapter 17: Preface & Introduction

## Core Idea
GROMACS is free software (LGPL) for molecular dynamics simulation of biomolecular systems. It is one of the fastest MD engines available, with extensive GPU acceleration and a comprehensive analysis toolkit.

## Citation
When publishing results obtained with GROMACS, cite the relevant reference papers listed in the manual. The primary citation depends on the features used (e.g., GPU acceleration, free energy methods).

## Free Software
GROMACS is distributed under the GNU Lesser General Public License (LGPL). This means:
- Free to use, modify, and distribute
- Can be linked with proprietary code
- Modified versions of GROMACS that you distribute must stay under the LGPL

## Computational Chemistry Background
- **Molecular Modeling**: Representing molecules with force fields (potential energy functions)
- **MD Simulation**: Numerical integration of Newton's equations of motion
- **Energy Minimization**: Finding local minima on the potential energy surface
- **Ergodicity**: Long-enough MD samples the equilibrium ensemble

## Key Takeaways
1. Always cite GROMACS in publications — specific papers for specific features
2. GROMACS is LGPL — free for academic and commercial use
3. MD simulations sample the equilibrium ensemble if run long enough

## Connects To
- **Ch 18**: Definitions and units
- **Ch 19**: MD algorithm details

## Terminology

| Term | Notes |
|------|-------|
| Molecular Dynamics (MD) simulation | Solves Newton's equations of motion to generate a phase-space trajectory |
| Computational chemistry | From quantum mechanics to the dynamics of large complex molecular aggregates |
| Molecular modeling | Describes complex chemical systems in terms of a realistic atomic model |
| Force field / Potential energy function | Pair-additive, no polarization, V = non-bonded terms + bonded terms + restraint terms |
| Energy minimization | Removes kinetic energy, reduces thermal noise, finds the nearest local minimum |
| Monte Carlo (MC) simulation | Another method for generating an equilibrium ensemble; does not require the computation of forces |
| Newton's equations of motion | m_i·d²r_i/dt² = F_i = −∂V/∂r_i |
| Ergodicity | Condition for a long MD run to sample the equilibrium ensemble |
| Ensemble | NVE (microcanonical), NVT (canonical), NPT (isothermal-isobaric) |
| Statistical mechanics | Provides the theoretical framework for simplifications, with a hierarchy from atomic to mesoscopic |
| Static equilibrium properties | Binding constant, average potential energy, radial distribution function |
| Dynamic/non-equilibrium properties | Viscosity, diffusion processes, dynamics of phase changes |
| Quantum/Classical mechanics | MD uses classical mechanics; quantum effects are significant for hydrogen atoms/low temperatures |
| Tunneling effect | Quantum tunneling of protons in hydrogen bonds, which classical MD cannot treat |
| Born-Oppenheimer approximation | Electrons always remain in the ground state and adjust instantly |
| Hyper-surface | The complex landscape of the potential energy function in a multidimensional space |
| Global/local minimum | Finding the global minimum cannot be guaranteed |
| Saddle point | The Hessian matrix has only one negative eigenvalue |
| Simulated annealing | High temperature→slow cooling, speeds up the conformational search |
| Soft-core potential | Replaces the repulsive potential to lower the energy barriers |
| Constraint | Treating a bond as a constraint is closer to the quantum ground state than a classical harmonic oscillator |
| LGPL (GNU Lesser GPL) | Free to use/modify/distribute, can be linked with proprietary code |

**Key concepts**:
1. **Unified framework for the potential energy function**: V(r₁,...,r_N) = non-bonded terms (LJ+Coulomb) + bonded terms (bond stretching+angles+dihedrals) + restraint terms (position/angle/distance/orientation/dihedral restraints)
2. **Six approximations of classical MD**: (a) classical mechanics is used (high-frequency vibrations need correction); (b) electrons are always in the ground state (BO approximation); (c) force fields are approximate; (d) the force field is pair-additive (polarization is neglected); (e) long-range interactions are cut off; (f) boundary conditions are unnatural
3. **Quantum correction formula**: U^QM = U^cl + kT(x/2 − 1 + x/(e^x−1)), where x = hν/kT. At room temperature, frequencies higher than 100 cm⁻¹ may misbehave
4. **Periodic boundary conditions** eliminate surface effects but introduce periodicity artifacts; for non-periodic systems, the artifacts of periodic boundaries are much smaller than those of vacuum boundaries
5. **Three classes of energy minimization methods**: those that require only function values (simplex), those that require derivatives (steepest descent/CG), and those that require second derivatives (Hessian matrix); GROMACS uses the second class

**Key formulas**:
- Newton's equation: m_i·d²r_i/dt² = −∂V/∂r_i = F_i
- Quantum energy correction: U^QM = U^cl + kT(½x − 1 + x/(e^x−1))
- Annealing strategy: high-temperature simulation→slow cooling→repeat; the hydrogen mass can be increased (to about 10 u) to allow a larger time step

Sources: GROMACS 2019.6 manual, §5.1-5.2
