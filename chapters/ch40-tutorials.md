# Chapter 40: Tutorials & Resources

## Core Idea
GROMACS provides official tutorials and there are many third-party resources for learning. Background reading in molecular simulation theory is recommended before attempting production simulations.

## Official Tutorials
- **Lysozyme in water**: Standard protein solvation and MD tutorial (most common starting point)
- **Membrane protein**: CHARMM-GUI + GROMACS workflow
- **Free energy**: Alchemical transformation tutorial

## Third-Party Tutorials
- **Justin Lemkul's tutorials**: http://www.mdtutorials.com/gmx/ — comprehensive, widely used
- **GROMACS tutorial on proteins**: Various university course materials
- **CHARMM-GUI**: Web-based system builder that generates GROMACS input files

## Background Reading
- **MD fundamentals**: Allen & Tildesley, "Computer Simulation of Liquids"
- **Biomolecular simulation**: Leach, "Molecular Modelling: Principles and Applications"
- **Free energy methods**: Chipot & Pohorille, "Free Energy Calculations"
- **Force fields**: Ponder & Case, "Force Fields for Protein Simulations" (Adv. Protein Chem., 2003)

## External Tools That Work with GROMACS
| Tool | Purpose |
|---|---|
| **CHARMM-GUI** | Membrane system builder, solution builder |
| **ACPYPE** | AMBER/GAFF to GROMACS parameter conversion |
| **CGenFF** | CHARMM general force field parameters |
| **ATB** | Automated topology builder (GROMOS-compatible) |
| **VMD** | Visualization and analysis with GROMACS plugin |
| **PyMOL** | Molecular visualization |
| **PLUMED** | Enhanced sampling and free energy |
| **gmx_MMPBSA** | MM-PBSA binding free energy |
| **MDTraj/MDAnalysis** | Python trajectory analysis |
| **LOOS** | Lightweight object-oriented structure library |

## Where to Find Help
- **GROMACS website**: https://www.gromacs.org
- **User discussion forum**: https://gromacs.bioexcel.eu
- **Developer discussion forum**: https://gromacs.bioexcel.eu
- **GitLab**: https://gitlab.com/gromacs/gromacs
- **Online manual**: https://manual.gromacs.org

## Key Takeaways
1. Start with the lysozyme tutorial for your first simulation
2. Justin Lemkul's tutorials are the best third-party resource
3. CHARMM-GUI simplifies membrane system construction
4. Allen & Tildesley is the essential MD theory reference
5. Use the GROMACS user discussion forum for community support

## Connects To
- **Ch 4**: Getting started with GROMACS
- **Ch 16**: How-to guides for specific tasks

## Terminology

| Term | Notes |
|------|-------|
| Tutorials | Cover all aspects of using GROMACS |
| Background Reading | Basic knowledge of simulation theory |
| System Preparation | Various methods for preparing a system for simulation |
| Protein-Ligand | Atomic-level free energy simulations |
| Coarse-Grained (CG) | Simplified models, high-density systems |
| Topology Builder | Tools for automatically building protein/nucleic acid topologies |
| Standard Amino Acids | The 20 standard residues |
| Modified Amino Acids | Specially modified residues |
| Nucleotides | 4 nucleotides and 4 deoxynucleotides |
| Lipids | Key molecules in membrane simulations |
| Carbon Nanotubes (CNT) | Andrea Minoia's tutorial |
| Flexible Water Model | Used for energy minimization |
| Position Restraints | Restraints on specific atoms |
| Distance Restraints | NMR distance restraints |
| Solvation | Adding water or other solvent molecules |
| CHARMM-GUI | Web-based system builder |
| ATB (Automated Topology Builder) | GROMOS-compatible automated topology building |
| CGenFF (CHARMM General Force Field) | Ligand parameterization server |
| AmberTools / Antechamber (AMBER force field tools) | GAFF general force field parameters |
| ACPYPE (AnteChamber PYthon Parser interfacE) | AMBER to GROMACS parameter conversion |
| Periodic Boundary Conditions | Simulating bulk systems |
| Visualization | Trajectory viewing with VMD, PyMOL |
| `editconf` (Edit Configuration) | Defines box type and dimensions |
| `solvate` | Fills the system with solvent molecules |
| `genion` (Add Ions) | Neutralizes the system or sets the salt concentration |
| `grompp` (GROMACS Preprocessor) | Preprocesses and merges all inputs |
| `mdrun` (MD Run) | Main simulation engine |
| `trjconv` (Trajectory Conversion) | Trajectory conversion and PBC treatment |
| `gmx rms` (RMSD Analysis) | Structural deviation analysis |
| `gmx rmsf` (RMSF Analysis) | Atomic fluctuation analysis |
| `gmx gyrate` (Radius of Gyration) | Protein compactness analysis |
| `gmx hbond` (Hydrogen Bond Analysis) | Number and dynamics of hydrogen bonds |
| `gmx energy` (Energy Analysis) | Extraction of energy terms and averages |
| `gmx wham` (WHAM Analysis) | PMF reconstruction from umbrella sampling |
| `gmx bar` (BAR Analysis; MBAR needs the external pymbar package) | Free energy calculations |
| `gmx cluster` (Clustering) | Structure clustering analysis |
| Membrane Protein Simulation | Embedding in a lipid bilayer |
| Umbrella Sampling | Calculating the PMF along a reaction coordinate |
| Free Energy Tutorial | Solvation free energy, binding free energy |
| Custom Force Field | Force field parameters can be modified by the user |

Sources: GROMACS 2019.6 manual (§3.1.5 Tutorial material, §3.1.6 Background reading, §3.2 System preparation, §1.1 Introduction)
