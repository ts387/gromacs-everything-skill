# Chapter 30: Special Topics — Advanced Methods

## Core Idea
GROMACS supports advanced simulation methods beyond classical MD: QM/MM (CP2K, MiMiC), collective variable modules (PLUMED, Colvars), neural network potentials (NNP), fast multipole method (FMM), and specialized techniques (viscosity, shear, interactive MD, membrane embedding).

## QM/MM Hybrid Simulations

### CP2K Interface
- GROMACS handles MM, CP2K handles QM
- QM atoms selected via `qmmm-cp2k-qmgroup` (an index group)
- Link atoms cap broken QM/MM bonds
- CP2K is linked into GROMACS as a library (libcp2k)
- Requires GROMACS built with `-DGMX_CP2K=ON` against CP2K 8.1 or later

### MiMiC QM/MM
- Alternative QM/MM framework
- CPMD does the integration
- `integrator = mimic` in .mdp
- Loose coupling: GROMACS and CPMD run as separate executables
- Needs a double-precision GROMACS build with MPI and `-DGMX_MIMIC=ON`

## Collective Variable Modules

### PLUMED
- PLUMED kernel loaded at run time through the `PLUMED_KERNEL` variable, no patching needed
- Extensive CV library + enhanced sampling (metadynamics, OPES, VES)
- PLUMED input file: `plumed.dat`
- Use: `gmx mdrun -plumed plumed.dat`

### Colvars Module
- Built-in Colvars collective variables module
- Standard CV types: distance, angle, RMSD, coordination, alpha, etc.
- Colvars config file: `colvars.in`
- Wall, harmonic, and ABF (adaptive biasing force) restraints

## Neural Network Potentials (NNP)
- Machine-learned force fields replacing classical potentials
- QM-quality accuracy at near-classical cost
- GROMACS interface to external NNP libraries
- Validation pending in 2026.2 — validate carefully

## Fast Multipole Method (FMM)
- Alternative to PME for long-range electrostatics
- O(N) scaling (vs O(N log N) for PME)
- Better for very large systems (>1M atoms)
- Validation pending in 2026.2; needs a build with `-DGMX_USE_EXT_FMM`

## Additional Methods

### Removing Fastest Degrees of Freedom
- Virtual sites for hydrogen atoms
- Eliminates bond-angle vibrations of hydrogen atoms
- Enables 4-5 fs timestep

### Viscosity Calculation
- Einstein relation from the time integral of off-diagonal pressure tensor elements
- Non-equilibrium: cosine acceleration method
- `gmx energy` extracts pressure tensor components

### Shear Simulations
- Deforming the triclinic unit cell with the `deform` option
- Cosine acceleration profile along z (`cos-acceleration`) for shear flow
- Used for rheology, non-Newtonian fluids

### Tabulated Interaction Functions
- User-defined potential tables
- `table.xvg` (non-bonded), `tablep.xvg` (pair)
- 7 columns: x, f(x), -f'(x), g(x), -g'(x), h(x), -h'(x)

### Interactive Molecular Dynamics (iMD)
- Real-time steering via VMD plugin
- Apply forces interactively during simulation
- Educational and exploratory tool

### Membrane Embedding
- Automated insertion of proteins into membranes
- `gmx mdrun -membed`
- Minimizes unfavorable contacts

### 3D Density Forces
- Apply forces from 3D density maps (e.g., cryo-EM)
- Guide simulation toward experimental density

## Key Takeaways
1. QM/MM with CP2K is the standard for reactive simulations
2. PLUMED provides the most extensive enhanced sampling CV library
3. Neural network potentials have the status "validation pending" — validate thoroughly
4. FMM may replace PME for million-atom systems
5. Interactive MD is useful for exploration and education

## Connects To
- **Ch 21**: Free energy methods
- **Ch 29**: AWH adaptive biasing
- **Ch 25**: Virtual sites for removing fast DOF

## Terminology

| Term | Notes |
|------|-------|
| Electric field | Pulsed/oscillating electric field: E(t)=E0exp[-(t-t0)²/2σ²]cos[ω(t-t0)] |
| Computational electrophysiology (CompEL) | Double-membrane system, an ion concentration imbalance establishes the transmembrane potential |
| Transmembrane potential ΔU | Potential difference ΔU=Δq/C_membrane, maintained by the charge imbalance |
| Ion swapping | Exchanges ions/water molecules between compartments to restore the reference ion counts |
| swap-frequency | Frequency of ion swap attempts |
| split-group | Defines the compartment boundary (channel center) |
| Channel cylinder | Tracks the species and number of ions passing through each channel |
| Reversal potential | Zero-current point of a linear fit to the I-U relation |
| Channel conductance G | G=∑niqi/(Δt·ΔU) |
| Enforced rotation | Several potentials (isotropic/parallel motion/radial motion/flexible axis) |
| Fixed axis rotation | Constant ω about the axis v̂, pivot u |
| Flexible axis rotation | Division into slabs + Gaussian weighting, removes rigid-body behavior |
| Virtual spring potential | Atoms are attached to moving reference positions |
| Parallel motion potential | Removes the force component parallel to the rotation axis |
| Radial motion potential | Removes/reduces the radial force component |
| Rotation group angle θ_av | Fixed axis: distance-weighted mean of the angular deviations |
| Torque τ | Torque from the rotation potential, kJ/mol |
| Cubic spline interpolation | Vs(x)=A0+A1ε+A2ε²+A3ε³, h=x_{i+1}-x_i |
| Shear viscosity (equilibrium) | Einstein relation: η=(V/2kBT)lim d/dt ⟨(∫Pxz)²⟩ |
| Shear viscosity (non-equilibrium) | Cosine acceleration profile: ax(z)=Acos(2πz/lz) |
| Velocity profile | vx(z)=Vcos(2πz/lz), V=Aρ(lz/2π)²/η |
| Removing fastest DOF | Virtual sites + H mass repartitioning, maximum time step ~4fs |
| Aromatic out-of-plane vibrations | Virtual sites fix the plane, eliminating improper dihedrals |
| Hydrogen virtual sites | Several construction methods: fixed bond distance/fixed bond angle/dummy masses, etc. |
| PMF via free energy code | Harmonic bonds/constraints + λ to change the distance, or the position restraint method |

**Key concepts**:
- CompEL: double-membrane system, the imbalance Δq establishes ΔU; controls the reference values of the ion counts, detects channel flux and conductance
- Electric field types: static (σ=0,ω=0), oscillating (σ=0), pulsed oscillating (σ>0)
- Enforced rotation has a wide range of potential types: isotropic/parallel motion/radial motion/radial motion 2, each with a pivot-free variant, plus the flexible-axis types flex, flex-t, flex2 and flex2-t
- Flexible axis: Gaussian-weighted sum over slabs (σ=0.7Δx, sum stays ≈1), the slab midplanes can be attached to the center of mass (tolerant to translation)
- Non-equilibrium viscosity: cosine acceleration method, shear rate sh_max=Aρlz/(2πη); make sure the system does not deviate too far from equilibrium
- Virtual site construction: hydroxyl groups use a constraint to fix the bond angle; amine groups use dummy masses to retain the rotational degree of freedom; aromatic rings use 3 constrained atoms
- Tabulated interactions: cubic splines, table lookup + interpolation to compute potentials and forces

Sources: GROMACS 2019.6 manual
