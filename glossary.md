# GROMACS Manual Glossary

## A
**AWH** — Accelerated Weight Histogram method; an adaptive biasing technique for free energy calculation along reaction coordinates (Ch 29)

## B
**BAR** — Bennett's Acceptance Ratio; method for calculating free energy differences between states (Ch 21)

**BD** — Brownian Dynamics; integrator where velocity = force/friction + thermal noise, used for implicit solvent (Ch 20)

**Berendsen thermostat** — Weak coupling thermostat that scales velocities toward target temperature; fast but does not produce correct canonical ensemble (Ch 20)

**Berendsen barostat** — Weak coupling pressure control; useful for equilibration, not recommended for production (Ch 20)

## C
**CHARMM** — Chemistry at Harvard Molecular Mechanics; force field family with extensive lipid and protein parameters (Ch 8)

**CG** — Conjugate Gradient energy minimization algorithm; more efficient than steepest descent near minima (Ch 21)

**Colvars** — Collective Variables module for free energy and enhanced sampling calculations (Ch 30)

**cpt file (.cpt)** — Binary checkpoint file containing full-precision coordinates, velocities, and simulation state for exact restarts (Ch 27)

**CUDA** — NVIDIA GPU programming platform; primary GPU acceleration path for GROMACS (Ch 11)

## D
**Domain decomposition** — Spatial parallelization scheme dividing the simulation box into domains assigned to MPI ranks (Ch 22)

## E
**edr file (.edr)** — Energy data file in binary XDR format; stores energy terms over time, read by `gmx energy` (Ch 27)

**Editconf** — `gmx editconf`; converts between structure formats, defines simulation boxes (Ch 16)

**Essential Dynamics** — PCA-based sampling method focusing on collective motions; also called PCA dynamics (Ch 21)

**Expanded Ensemble** — Method sampling multiple states (e.g. lambda values) in a single simulation (Ch 21)

## F
**FEP** — Free Energy Perturbation; computes free energy differences from ensemble averages (Ch 21)

**FFT** — Fast Fourier Transform library required for PME electrostatics; FFTW is recommended (Ch 2)

## G
**Genion** — `gmx genion`; replaces solvent molecules with ions to neutralize or set salt concentration (Ch 16)

**gmx** — GROMACS command-line wrapper; all tools accessed as `gmx <tool>` (Ch 13)

**Grompp** — `gmx grompp`; preprocessor combining .gro, .top, .mdp into .tpr run input file (Ch 13)

**gro file (.gro)** — GROMOS coordinate/velocity file; human-readable fixed-column format (Ch 27)

**GROMOS** — GROMOS force field family; historically tied to GROMACS, uses geometric combination rules (Ch 8)

## H
**HIP** — AMD GPU programming platform; GROMACS supports HIP for AMD GPU acceleration (Ch 11)

## I
**itp file (.itp)** — Include topology file; contains molecular topology fragments (#include'd into .top files) (Ch 26)

## L
**L-BFGS** — Low-memory Broyden-Fletcher-Goldfarb-Shanno quasi-Newton minimizer; often faster than CG but not parallelized (Ch 21)

**Leap-frog** — Default GROMACS MD integrator; staggered update of velocities and positions, numerically stable (Ch 19)

**LINCS** — LINear Constraint Solver; default constraint algorithm for bonds, faster than SHAKE (Ch 20)

**LJ-PME** — Lennard-Jones PME; long-range dispersion correction using PME mesh (Ch 25)

**log file (.log)** — Text log from mdrun containing performance data, cycle counters, and warnings (Ch 27)

## M
**MDP file (.mdp)** — Molecular Dynamics Parameters file; contains all simulation parameters (integrator, dt, nsteps, temperature, pressure, cutoffs, etc.) (Ch 9)

**Mdrun** — `gmx mdrun`; the main MD simulation engine; performs integration and writes trajectories (Ch 13)

**MTS** — Multiple Time Stepping; evaluates PME less frequently than direct-space forces for performance (Ch 9)

**MPI** — Message Passing Interface; used for multi-node parallelization via domain decomposition (Ch 22)

## N
**ndx file (.ndx)** — Index file; defines atom groups for temperature coupling, analysis, restraints, etc. (Ch 27)

**Nose-Hoover** — Canonical thermostat producing correct NVT ensemble via extended system Hamiltonian (Ch 20)

## O
**OpenCL** — Open standard for heterogeneous computing; GROMACS supports OpenCL GPU backend (Ch 11)

**OpenMP** — Shared-memory threading; used for intra-node parallelization in GROMACS (Ch 22)

**OPLS** — Optimized Potentials for Liquid Simulations; force field family using geometric combination rules (Ch 8)

## P
**Parrinello-Rahman** — Isothermal-isobaric barostat producing correct NPT ensemble (Ch 20)

**pdb file (.pdb)** — Protein Data Bank coordinate format; standard input/output for many tools (Ch 27)

**pdb2gmx** — `gmx pdb2gmx`; converts PDB file to GROMACS topology (.top) and structure (.gro) (Ch 13)

**PME** — Particle-Mesh Ewald; efficient method for long-range electrostatics using FFT grid (Ch 25)

**PPPM** — Particle-Particle Particle-Mesh; alternative to PME, not recommended for new simulations (Ch 25)

**Pull code** — Applies external forces to defined groups; used for umbrella sampling, SMD, AFM pulling (Ch 28)

## Q
**QM/MM** — Quantum Mechanics/Molecular Mechanics hybrid simulation; GROMACS interfaces with CP2K or MiMiC (Ch 30)

## R
**Replica Exchange** — Parallel simulation method where replicas at different temperatures/hamiltonians exchange configurations (Ch 21)

**RMSD** — Root Mean Square Deviation; structural comparison metric (Ch 32)

**RMSF** — Root Mean Square Fluctuation; per-atom/ residue flexibility measure (Ch 32)

**RDF** — Radial Distribution Function; pair correlation g(r), used for structural analysis (Ch 32)

## S
**SETTLE** — Analytical constraint algorithm specific to rigid 3-atom water molecules; faster than iterative methods (Ch 20)

**SHAKE** — Iterative constraint algorithm; alternative to LINCS, resets bond lengths via Lagrange multipliers (Ch 20)

**Solvate** — `gmx solvate`; fills simulation box with solvent molecules (Ch 16)

**Steep** — Steepest Descent energy minimization; simple, robust, good for initial relaxation (Ch 21)

**SYCL** — Khronos standard for heterogeneous computing; supports Intel GPUs (Ch 11)

## T
**TI** — Thermodynamic Integration; free energy method integrating ∂H/∂λ along a lambda path (Ch 21)

**tng file (.tng)** — Trajectory Next Generation; compressed, portable trajectory format (Ch 27)

**top file (.top)** — System topology file; lists molecules, force field parameters, includes .itp files (Ch 26)

**tpr file (.tpr)** — Portable run input; binary file containing all simulation parameters and coordinates; sole input needed by mdrun (Ch 27)

**trjconv** — `gmx trjconv`; trajectory conversion and manipulation tool (Ch 13)

**trr file (.trr)** — Full-precision trajectory file with coordinates, velocities, and forces (Ch 27)

## V
**V-rescale** — Velocity rescaling thermostat with stochastic term; produces correct canonical ensemble (Ch 20) 

**Velocity Verlet** — Integrator alternative to leap-frog; produces full-step velocities, better for Nose-Hoover/PR coupling (Ch 19)

## X
**xtc file (.xtc)** — Compressed trajectory format using reduced precision; much smaller than .trr, suitable for analysis (Ch 27)

**xvg file (.xvg)** — Xmgrace plot data format; used for almost all GROMACS analysis tool output (Ch 27)

---

## Tutorial & Theory Additions

### A-B
**Area per lipid** — Key membrane simulation validation metric; DPPC experimental value ~62–64 Å² (ch16)

**BAR (Bennett Acceptance Ratio)** — Free energy analysis method using energy differences between neighboring lambda states; more efficient than TI, implemented via `gmx bar` (ch21)

**Berger lipids** — United-atom lipid parameters combining GROMOS atom types with OPLS partial charges; Ryckaert-Bellemans dihedral potentials with 1-4 LJ scaling factor 0.125 (ch16)

**CGenFF** — CHARMM General Force Field server; generates ligand topologies with penalty scores (<10: reliable; 10–50: validate; >50: reparametrize) (ch08)

**Decoupling (alchemical)** — Systematic removal of solute-solvent interactions via lambda scaling; discharge first (Coulomb → 0) then decouple vdW (LJ → 0) (ch21)

**Hydrogen bonds (GROMACS criteria)** — Donor-acceptor distance ≤ 0.35 nm and hydrogen-donor-acceptor angle ≤ 30° (not donor-H-acceptor) (ch05)

### I-L
**InflateGRO** — Perl script for embedding proteins into lipid bilayers; inflates lipids (scale factor >1), deletes overlapping lipids, then iteratively shrinks (scale factor <1) until area per lipid converges (ch16)

**Insert-molecules (`gmx insert-molecules`)** — Adds molecules to simulation box with steric clash detection; used for non-water solvents where `solvate` is inappropriate (ch16)

**Lambda window** — A discrete value of the coupling parameter λ; 20+ windows (Δλ ≈ 0.05) needed for BAR convergence in free energy calculations (ch21)

**Ligand parametrization** — Process of generating topology/parameters for non-standard residues; requires external tools/servers specific to force field family (ch08)

### M-P
**Membrane packing** — InflateGRO methodology: orient → inflate → delete overlaps → EM → iteratively shrink to target area per lipid (ch16)

**Penalty score (CGenFF)** — Per-parameter quality metric; <10 = reliable for immediate use, 10–50 = validate before use, >50 = manual reparametrization required (ch08)

**Position restraints (ligand)** — Separate `posre_ligand.itp` file for restraining ligand during equilibration; controllable via independent `#ifdef POSRES_LIG` block (ch08)

**Pulling simulation** — SMD-like simulation where a harmonic restraint moves along a reaction coordinate at a defined rate; precursor to umbrella sampling windows (ch28)

### R-Z
**Reaction coordinate** — The degree of freedom along which PMF is calculated (e.g., COM distance between two groups); must be physically meaningful (ch28)

**Soft-core potentials** — Modified LJ/Coulomb functional form preventing singularities at intermediate λ values; parameters: sc-alpha=0.5, sc-power=1, sc-sigma=0.3 (ch25, ch21)

**Umbrella sampling** — Biased MD method: run multiple independent simulations with harmonic restraints at fixed positions along a reaction coordinate; WHAM reconstructs the unbiased PMF (ch28)

**Virtual sites** — Massless interaction centers constructed from real atoms; eliminate bond-angle vibrations of hydrogen atoms → enable dt = 4–5 fs with constraints=all-bonds (ch25)

**Water deletor** — Custom Perl script for removing water molecules from the hydrophobic core of lipid bilayers after `gmx solvate` (ch16)

**WHAM (Weighted Histogram Analysis Method)** — Algorithm for reconstructing unbiased PMF from umbrella sampling histograms by deconvolving the known bias potential (ch28)

**Leap-frog** — Default GROMACS MD integrator; third-order accurate in position, time-reversible (ch17/ch19/ch20)

**V-rescale** — Velocity rescaling thermostat with a stochastic term; produces the correct canonical ensemble (ch17/ch19/ch20)

**Ensemble** — Statistical mechanics term; NVT (canonical)/NPT (isothermal-isobaric)/NVE (microcanonical), etc. (ch17/ch19/ch20)

## Extended Terminology

_Source: GROMACS 2019.6 manual_

**Newton's Equations of Motion** — The core equations solved in an MD simulation: m_i * d²r_i/dt² = F_i (ch17/ch19)

**Periodic Boundary Conditions (PBC)** — Minimum image convention; the cut-off radius cannot exceed half the box size (ch19)

**Neighbor List** — Spreads the cost of the pair search over nstlist steps, reducing the computational cost (ch33)

**Domain Decomposition** — Spatially divides the simulation box into multiple domains that are assigned to different MPI ranks (ch22/ch33)

**Virial** — Physical quantity used in the pressure calculation, a sum over all forces; its fluctuations can be two orders of magnitude larger than the average, so its lower accuracy in mixed precision rarely matters (ch33)

**Steepest Descent** — Energy minimization method that moves along the negative gradient; simple and robust, but convergence may be slow (ch21)

**Conjugate Gradient** — Energy minimization method that uses gradient information from previous steps; converges fast near minima (ch21)

**Born-Oppenheimer Approximation** — Assumes that the electrons are in the ground state; they adjust instantaneously when the atomic positions change (ch17)

**Simulated Annealing** — Method that searches for the global minimum by slow cooling after a high-temperature simulation (ch33)

**Conservative Force Field** — Potential energy function that depends only on the atomic positions and does not include electronic motion (ch08)

**Cutoff Radius** — Distance limit for Lennard-Jones and Coulomb interactions (ch09/ch25)

**Quantum Correction** — Quantum mechanical corrections to the energy and specific heat of classical harmonic oscillators (ch34)

**Block Averaging** — Divides the trajectory into blocks, computes the averages, and estimates the standard error from the variance between the block averages (ch34)

**Autocorrelation Function (ACF)** — Function that measures the correlation in time between data points (ch34)

**Fluctuation Properties** — Heat capacity, compressibility, thermal expansion coefficient, etc. calculated from energy fluctuations (ch34)

**Soft-core Potentials** — Modified LJ/Coulomb functional form that prevents singularities at intermediate lambda values; parameters sc-alpha=0.5, sc-power=1, sc-sigma=0.3 (ch21/ch25)

**Decoupling (Alchemical Transformation)** — Systematic removal of solute-solvent interactions via lambda scaling: discharge first (Coulomb → 0), then decouple vdW (LJ → 0) (ch21)

**Umbrella Sampling** — Sets up multiple independent simulation windows along the reaction coordinate, with a harmonic restraint applied in each window; WHAM reconstructs the unbiased PMF (ch28)

**Potential of Mean Force (PMF)** — Free energy as a function of the reaction coordinate, calculated by methods such as umbrella sampling or AWH (ch28)

**WHAM (Weighted Histogram Analysis Method)** — Reconstructs the unbiased PMF from umbrella sampling histograms by deconvolving the known bias potential (ch28)

**Reaction Coordinate** — The degree of freedom along which the PMF is calculated (e.g. the COM distance between two groups); must be physically meaningful (ch28)

**Lambda Window** — A discrete value of the coupling parameter λ; 20+ windows (Δλ ≈ 0.05) are needed for BAR convergence (ch21)

**Pulling Simulation** — SMD-like simulation in which a harmonic restraint moves along the reaction coordinate at a specified rate, providing starting configurations for the umbrella sampling windows (ch28)

**Membrane Protein Embedding (membed)** — ProtSqueeze technique: shrink the protein in the xy plane → delete overlapping lipids → gradually restore the protein atoms (ch16)

**Semi-isotropic Pressure Coupling** — The pressure is coupled independently in the xy plane and in the z direction; required for membrane simulations (ch16/ch20)

**Area per Lipid** — Key validation quantity for membrane simulations; DPPC experimental value about 62-64 Å² (ch16)

**Berger Lipids** — United-atom lipid parameters combining GROMOS atom types and OPLS partial charges (ch16)

**CGenFF Penalty Score** — Quality metric for each parameter: <10 reliable for use, 10-50 use after validation, >50 requires manual reparametrization (ch08)

**Ligand Parametrization** — Process of generating topology/parameters for non-standard residues; requires external tools/servers specific to the force field family (ch08)

**Virtual Sites** — Massless interaction centers constructed from real atoms; eliminate bond-angle vibrations of hydrogen atoms, allowing dt=4-5 fs (ch25)

**Hydrogen Bond Criteria (GROMACS)** — Donor-acceptor distance ≤ 0.35 nm and hydrogen-donor-acceptor angle ≤ 30° (ch05)

**InflateGRO** — Perl script: inflate lipids (scale>1) → delete overlapping lipids → shrink step by step (scale<1) to the target area per lipid (ch16)

**Water Deletor** — Custom Perl script that deletes water molecules from the hydrophobic core of a lipid bilayer (ch16)

**gmx insert-molecules** — Adds molecules to the simulation box with steric clash detection; used for adding non-water solvents (ch16)

**pdb2gmx** — Converts a PDB file to a GROMACS topology (.top) and structure (.gro), with the force field and water model chosen from a menu or with -ff and -water (ch13)

**Charge Neutralization** — gmx genion replaces solvent molecules with ions to neutralize the total charge or set the salt concentration (ch05/ch16)

**Constraint Algorithm** — LINCS (default)/SHAKE/SETTLE keep bond lengths fixed, allowing a larger time step (ch20)

**Integrator** — Leap-frog (default)/Velocity Verlet/stochastic dynamics (sd); solves the equations of motion (ch19)

**Thermostat** — Temperature coupling methods: Berendsen (fast but approximate)/V-rescale (correct NVT)/Nose-Hoover (extended ensemble) (ch20)

**Barostat** — Pressure coupling methods: Berendsen (fast initialization)/Parrinello-Rahman (correct NPT) (ch20)

**Particle-Mesh Ewald (PME)** — Uses an FFT grid to compute long-range electrostatic interactions efficiently (ch25)

**Energy Minimization (EM)** — Removes kinetic energy and structural anomalies; a required step in preparing the starting structure (ch21)

**Force Field** — Provides the interatomic interaction parameters: AMBER, CHARMM, GROMOS, OPLS, etc. (ch08)

**Mixed Precision** — State vectors (coordinates/velocities/forces) in single precision, critical variables in double precision; the default option (ch33)

**Double Precision** — All variables in double precision; 20%-100% slower than mixed precision; used for normal mode analysis, etc. (ch33)

**Free Energy Perturbation (FEP)** — Method for calculating free energy differences from ensemble averages (ch21)

**Thermodynamic Integration (TI)** — Free energy method that integrates ∂H/∂λ along a lambda path (ch21)

**Bennett Acceptance Ratio (BAR)** — Free energy calculation method that is more efficient than TI (ch21)

**Expanded Ensemble** — Method that samples multiple states (e.g. lambda values) in a single simulation (ch21)

**Replica Exchange** — Parallel simulation method in which replicas at different temperatures/Hamiltonians exchange configurations (ch21)

**Accelerated Weight Histogram (AWH)** — Adaptive biasing method for free energy calculation along a reaction coordinate (ch29)

**Normal Mode Analysis** — Calculates normal mode frequencies to analyze vibrational spectra and thermochemical properties (ch34)

**Principal Component Analysis (PCA)** — Also called essential dynamics; focuses on collective motions (ch21/ch32)

**RMSD** — Root mean square deviation; structural comparison metric, used for analyzing protein stability (ch32)

**RMSF** — Root mean square fluctuation; flexibility measure for each atom/residue, used for analyzing local protein motions (ch32)

**Radial Distribution Function (RDF)** — Pair correlation function g(r), used for structural analysis (ch32)

**Dipole Moment** — Total dipole and its fluctuations; used for calculating the dielectric constant (ch32)

**Lennard-Jones Potential** — V_LJ = 4ε[(σ/r)^12-(σ/r)^6]; non-bonded repulsion and dispersion (ch23)

**Dispersion Correction** — Average correction for long-range LJ interactions; used for lipid monolayers (ch25)

**Free Energy Calculation** — Binding free energy/solvation free energy calculations (ch21/ch28)

**Transferable Intermolecular Potential** — Water models such as TIP3P/TIP4P/TIP5P (ch05)

**Topology File (.top/.itp)** — System composition, force field parameters, chemical structure (ch26)

**Run Input File (.tpr)** — Binary file containing all simulation parameters and coordinates (ch27)

**Trajectory File (.xtc/.trr)** — Coordinates as a function of time; the compressed .xtc format is used for analysis (ch27)
