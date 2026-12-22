# Chapter 14: Terminology

## Core Idea
GROMACS has specific terminology for its components, algorithms, and file formats. Understanding these terms is essential for reading the manual, interpreting error messages, and configuring simulations correctly.

## Key Terms

### Algorithm Terms
- **Verlet scheme**: Modern cutoff scheme using buffered pair lists; required for GPU acceleration
- **Group scheme**: Legacy cutoff scheme (removed in recent versions)
- **PME (Particle-Mesh Ewald)**: FFT-based method for long-range electrostatics
- **PPPM**: Alternative to PME (not recommended for new simulations)
- **LINCS**: Linear Constraint Solver; default bond constraint algorithm
- **SHAKE**: Iterative constraint algorithm; alternative to LINCS
- **SETTLE**: Analytical constraint for rigid 3-atom water molecules
- **Domain decomposition**: Spatial parallelization dividing box into subdomains
- **Neighbor list (pair list)**: Buffer of nearby atoms updated every nstlist steps
- **MTS (Multiple Time Stepping)**: Evaluating slow forces less frequently than fast forces
- **HMR (Hydrogen Mass Repartitioning)**: Transferring mass from heavy atoms to hydrogens for larger timestep
- **Virtual sites**: Massless interaction sites constructed from real atoms; enable 5 fs timestep

### Simulation Terms
- **EM (Energy Minimization)**: Removing steric clashes before dynamics
- **NVT**: Constant particle number, volume, temperature (canonical ensemble)
- **NPT**: Constant particle number, pressure, temperature (isothermal-isobaric)
- **NVE**: Constant particle number, volume, energy (microcanonical ensemble)
- **Equilibration**: Phase where system relaxes to target conditions before data collection
- **Production**: Data collection phase after equilibration

### Force Field Terms
- **Atom type**: Name that maps chemical environment to parameters
- **Combination rule**: Method to compute pair parameters from pure atom types
- **Non-bonded**: Interactions between atoms not connected by bonds (LJ + Coulomb)
- **Bonded**: Interactions defined by topology (bonds, angles, dihedrals)
- **1-4 interactions**: Non-bonded interactions between atoms separated by 3 bonds; scaled by fudgeLJ/fudgeQQ
- **Proper dihedral**: Torsion around a bond defined by 4 atoms
- **Improper dihedral**: Out-of-plane bending, often used to maintain chirality
- **CMAP**: Grid-based correction to backbone dihedral potentials (CHARMM)
- **Restraints**: External biases (position, distance, angle, orientation) not part of the force field

### Enhanced Sampling Terms
- **FEP (Free Energy Perturbation)**: Computing ΔG from ensemble averages
- **TI (Thermodynamic Integration)**: Computing ΔG by integrating ∂H/∂λ
- **BAR (Bennett's Acceptance Ratio)**: Optimal method combining forward/reverse FEP
- **MBAR**: Multistate BAR; combines data from all lambda windows
- **Soft-core**: Modified LJ/Coulomb potentials preventing singularities at λ=0 or 1
- **Lambda**: Coupling parameter (0 = initial state, 1 = final state)
- **Replica exchange**: Swapping configurations between parallel simulations
- **AWH (Accelerated Weight Histogram)**: Adaptive biasing method for PMF
- **Umbrella sampling**: Restraining system along reaction coordinate with harmonic bias
- **Expanded ensemble**: Sampling multiple states in a single simulation

## Key Takeaways
1. Verlet scheme is the only supported cutoff scheme in modern GROMACS
2. LINCS is the default and recommended constraint algorithm
3. HMR enables 4 fs timestep by repartitioning hydrogen masses
4. MTS evaluates PME every 2nd step for performance
5. PME is the standard for long-range electrostatics

## Connects To
- **Ch 9**: MDP parameters using these terms
- **Ch 20**: Algorithm details
- **Ch 21**: Free energy methods

## Terminology

| Term | Notes |
|------|-------|
| periodic boundary conditions (PBC) | Eliminate surface effects |
| pressure | A fluctuating property |
| thermostat | Keeps the average temperature correct, with fluctuations of the correct size |
| barostat | Keeps the average pressure at the reference value; the instantaneous pressure fluctuates |
| energy conservation | NVE ensemble |
| average structure | Average over a trajectory |
| system blow-up | Simulation crashes |
| force field | Potential energy functions and parameters |
| constraints | Fix bond lengths |
| restraints | Restrict displacements |
| environment variables | Control run-time behavior |
| floating-point arithmetic | Limited precision |
| particle type | Atom, shell or virtual site |
| moleculetype | Definition in the topology |
| center of mass (COM) | Weighted-average position |
| default groups | System, Protein, Water, etc. |
| united-atom | No explicit aliphatic H |
| virtual sites | Massless interaction sites |

**Key concepts**: The terminology section of the GROMACS 2019.6 manual covers all the core concepts in GROMACS. In a simulation the pressure is a fluctuating quantity (rather than an exact constant), and periodic boundary conditions are the most commonly used boundary conditions for simulating bulk systems. Thermostats include Berendsen, V-rescale, Nose-Hoover, etc.; barostats include Berendsen, Parrinello-Rahman, etc. Constraints (e.g. fixing bond lengths at exact values) and restraints (e.g. penalizing deviations with a harmonic potential) are two different concepts. A system blow-up is usually caused by a bad starting structure, too large a time step, or wrong force field parameters. Among the environment variables, GMX_MAXBACKUP controls the number of file backups and GMX_GPU_ID selects the GPU device.

Sources: GROMACS 2019.6 manual (§3.12-3.16)
