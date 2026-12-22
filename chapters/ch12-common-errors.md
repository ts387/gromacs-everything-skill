# Chapter 12: Common Errors

## Core Idea
Most GROMACS errors occur during three stages: pdb2gmx (force field/topology issues), grompp (parameter/topology validation), and mdrun (runtime crashes). Each error has a specific diagnostic message and a systematic fix.

## pdb2gmx Errors

### Force Field Not Found
```
No force fields found (files with name 'forcefield.itp' in subdirectories ending on '.ff')
```
- **Cause**: GMXLIB not set or force field directory missing
- **Fix**: `export GMXLIB=/path/to/gromacs/share/gromacs/top` or use absolute path

### Atom Naming Mismatch
```
Atom X in residue YYY not found in rtp entry
```
- **Cause**: PDB atom names don't match force field .rtp entries
- **Fix**: Edit PDB to use standard atom naming, or create custom .rtp entry

### Missing Residue
```
Residue 'XXX' not found in residue topology database
```
- **Cause**: Non-standard residue (ligand, modified amino acid)
- **Fix**: Create custom .rtp entry or use external parameterization (ACPYPE, CGenFF)

### Terminus Handling
- Use `-ter` flag for interactive terminus selection
- Common issue: N-terminal NH3+ vs NH2, C-terminal COO- vs COOH

## grompp Errors

### Topology Directive Order
```
Invalid order for directive xxx
```
- **Cause**: Wrong order of `[moleculetype]`, `[atoms]`, `[bonds]` sections
- **Fix**: Follow correct topology directive order

### Missing Include File
```
Topology include file "xxx.itp" not found
```
- **Cause**: Include file not in search path
- **Fix**: Check GMXLIB, add `-I` to include parameter

### Non-Zero Total Charge
```
System has non-zero total charge
```
- **Cause**: Unbalanced ions, missing counterions
- **Fix**: Use `gmx genion -neutral` or manually adjust ion count

### Inconsistent Atom Count
```
Number of coordinates in coordinate file does not match topology
```
- **Cause**: Topology and structure files don't match
- **Fix**: Regenerate topology with current structure, or check for missing/wrong molecules

## mdrun Errors

### LINCS/SETTLE Warnings
```
Step N: One or more water molecules can not be settled
```
- **Cause**: Bad geometry, overlapping atoms, too large timestep
- **Fix**: Run EM first, reduce dt, check starting structure

### Atoms Moved Too Far
```
One or more atoms moved too far between two domain decomposition steps
```
- **Cause**: System is blowing up: not well equilibrated, or a wrong topology
- **Fix**: Minimize and equilibrate better, reduce dt, check the topology

### PME Load Imbalance
- **Cause**: Wrong number of PME ranks
- **Fix**: `gmx tune_pme -mdrun 'gmx_mpi mdrun' -np 16 -s topol.tpr`

### Segfault at Start
- **Cause**: Wrong GMX_SIMD for CPU, incompatible GPU driver, bad build
- **Fix**: Check `gmx mdrun -version`, recompile with correct SIMD

### Domain Decomposition Error
```
There is no domain decomposition for N ranks that is compatible with the given box
```
- **Cause**: Too many MPI ranks for system size
- **Fix**: Reduce MPI ranks, keep more than ~100 atoms/core (scaling limit)

## Key Takeaways
1. pdb2gmx errors are usually naming/format issues in the input PDB
2. grompp errors are parameter validation — read the error message carefully
3. LINCS warnings at step 0 = bad starting geometry (run EM first)
4. "Atoms moved too far" = the system is blowing up (equilibrate better, reduce dt)
5. Always check .log file after mdrun for warnings
6. `GMXLIB` is the most common environment variable issue

## Tutorial-Specific Troubleshooting (Lemkul)

### Membrane System Crashes
- **Intra-headgroup H-bonds collapsing**: Use position restraints or freeze groups on lipid headgroups during initial equilibration; reduce charges on headgroup H atoms temporarily
- **Acyl chain overlap from InflateGRO**: Don't over-pack — if area/lipid is already target, stop shrinking
- **Water/ion-headgroup overlap**: genion may place CL⁻ next to phosphate → explosion. Visualize after genion, manually remove problematic ions if needed
- **Incorrect cutoff values**: Berger lipids parametrized with 1.0 nm cutoff; GROMOS96 with 0.9 nm electrostatics, 1.4 nm vdW. Mismatched cutoffs = wrong physics

### Ligand Simulation Failures
- **Coupling ligand to its own thermostat group** (`tc-grps = Protein JZ4 SOL CL`): Ligand (22 atoms) and ions (few atoms) lack sufficient DOF → thermostat instability → crash. Always group: `Protein_Ligand Water_and_ions`
- **Wrong `#include` order for ligand .itp**: Must be AFTER parent force field but BEFORE `[ moleculetype ]`. Wrong order = undefined atom types → fatal error
- **CGenFF topology not edited**: Server output is a standalone system topology. Must remove standalone parts (forcefield include, water, ions, system section) to convert to .itp

### Free Energy Calculation Failures
- **Simulation blows up at intermediate λ**: Missing or wrong soft-core parameters. Verify `sc-alpha=0.5`, `sc-power=1`, `sc-sigma=0.3`
- **Decoupling vdW before charge**: Charged atoms approach at zero distance → infinite Coulomb force. Always discharge Coulomb first
- **BAR fails with NaN**: Check for overlapping phase space between neighboring lambda windows — insufficient overlap = BAR can't converge. Increase number of windows

### Umbrella Sampling Issues
- **WHAM fails**: No histogram overlap between adjacent windows. Decrease window spacing or decrease `pull-coord1-k`
- **PMF not smooth**: Insufficient sampling per window. Run > 10 ns per window
- **Pull reference group drifts**: Reference must be immobile — apply position restraints to reference group

## Connects To
- **Ch 4**: Getting started workflow
- **Ch 9**: MDP parameters
- **Ch 13**: Command reference

## Terminology

| Term | Notes |
|------|-------|
| common errors | Classified by stage |
| out of memory | Error when allocating |
| residue not found | Missing from the residue topology database |
| long bonds | Bonds that are too long, caused by missing atoms |
| chain identifier | Same identifier used in non-sequential blocks |
| force field not found | Problem with the GMXLIB path; force field files not found |
| invalid directive order | Order of the sections in the topology |
| non-zero total charge | Unbalanced ions |
| fatal error | No such moleculetype |
| T-coupling group | Too few atoms |
| cutoff length | Longer than half the box |
| LINCS/SETTLE/SHAKE warnings | Constraints cannot be satisfied |
| stepsize too small | No change in energy |
| force not finite | Infinite force: the force on an atom is not finite |
| domain decomposition error | Number of ranks does not match the box |
| system blowing up | System is unstable |

**Key concepts**: GROMACS errors fall into three classes according to the simulation stage: pdb2gmx errors (related to the naming/format of the input PDB), grompp errors (parameter validation stage), and mdrun errors (run time). Common pdb2gmx problems include residue naming mismatches, missing atoms, and force field files that cannot be found (check GMXLIB). Common grompp problems include topology directives in the wrong order, a non-zero total charge of the system, and a mismatch between the number of atoms in the topology and in the coordinates. Common mdrun problems include LINCS/SETTLE warnings (usually a bad starting geometry; run EM first), a simulation that blows up (time step too large, wrong force field parameters), and an incompatible domain decomposition (too many ranks). The GROMACS 2019.6 manual gives the error message and an explanation for each error.

Sources: GROMACS 2019.6 manual (§3.11)
