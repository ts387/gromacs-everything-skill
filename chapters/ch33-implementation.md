# Chapter 33: Implementation Details

## Core Idea
GROMACS implements the single sum virial for pressure calculation and various computational optimizations. Understanding these implementation choices helps interpret results and diagnose issues.

## Single Sum Virial
- Pressure calculated from virial tensor: P = (2/V)(E_kin − Ξ)
- Single sum virial: Ξ = −½ Σ_i<j r_ij ⊗ F_ij
- Takes the virial calculation out of the inner force loop
- Consistent with PME electrostatic forces

## Key Optimizations
- **SIMD**: Single Instruction Multiple Data for vectorized force kernels
- **GPU offloading**: Most expensive calculations (non-bonded) on GPU
- **Neighbor list buffering**: Amortize list construction over nstlist steps
- **Grid search**: O(N) scaling for neighbor list construction
- **Dynamic load balancing**: Redistribute atoms when domains become imbalanced
- **MTS**: Evaluate PME less frequently than direct-space forces
- **Domain decomposition**: Spatial parallelization minimizing communication

## Computational Flow (per MD step)
1. Build neighbor list (every nstlist steps)
2. Compute short-range non-bonded forces (LJ + direct Coulomb)
3. PME: spread charges to grid → FFT → solve Poisson → inverse FFT → interpolate forces
4. Compute bonded forces
5. Update velocities and positions (integrator)
6. Apply constraints (LINCS/SHAKE/SETTLE) to the new positions and correct the velocities
7. Apply temperature/pressure coupling
8. Write output if at output interval

## Key Takeaways
1. Single sum virial is the standard pressure calculation method
2. SIMD acceleration is critical for CPU performance
3. Neighbor list buffering amortizes the pair search cost
4. PME is the computational bottleneck for large systems

## Connects To
- **Ch 19-22**: Algorithm details
- **Ch 11**: Performance optimization
- **Ch 34**: Averages and fluctuations

## Terminology

| Term | Notes |
|------|-------|
| Molecular Dynamics (MD) Simulation | Solves Newton's equations of motion |
| Energy Minimization | Local energy minimization, including steepest descent, conjugate gradient and L-BFGS |
| Force Field | Conservative force field that provides the forces; pair-additive |
| Periodic Boundary Conditions (PBC) | Minimum image convention |
| Cutoff Radius | Cuts off LJ and Coulomb interactions |
| Particle-Mesh Ewald (PME) | Algorithm for long-range electrostatic interactions |
| Virial | Estimated for the pressure calculation: P = (2/V)(E_kin - Xi) |
| Born-Oppenheimer Approximation | Assumes the electronic ground state |
| Classical Mechanics | Quantum effects matter for hydrogen atoms and the like |
| Global Minimum | Lowest point of the potential energy hypersurface |
| Local Minimum | All first derivatives of the potential energy function are zero |
| Simulated Annealing | High temperature → cooling, to search for the global minimum |
| Steepest Descent | Moves in the direction of the negative gradient |
| Conjugate Gradient | Uses gradient information from previous steps to speed up convergence |
| L-BFGS | Quasi-Newton minimization method |
| SIMD | C intrinsics are compiled to SIMD machine instructions |
| GPU Acceleration | Based on CUDA/OpenCL |
| Mixed Precision | State vectors in single precision, critical variables in double precision |
| Double Precision | All variables in double precision; 20%-100% slower than mixed precision |
| Free Software | LGPL 2.1 license |
| Contribute | Submit via Gerrit |
| Free Energy Calculation | Phase equilibria, binding constants, solubilities |
| Ensemble Average | Macroscopic property = ensemble average |
| Monte Carlo Simulation | Unlike MD, does not compute forces |
| Single Sum Virial | Takes the virial calculation out of the inner force loop |
| Neighbor List | Amortizes the pair search cost |
| Domain Decomposition | Spatial parallelization scheme |
| Multiple Time Stepping (MTS) | Not implemented in 2019.6 (added in a later version) |

Sources: GROMACS 2019.6 manual (Chapter 5 Reference manual, §5.1-5.3)
