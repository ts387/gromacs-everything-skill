# Chapter 32: Analysis

## Core Idea
GROMACS provides comprehensive trajectory analysis tools. The most common analyses — RMSD, RMSF, Rg, RDF, MSD, hydrogen bonds, and clustering — form the standard post-simulation workflow for understanding protein stability, dynamics, and interactions.

## Using Groups
- Analysis tools operate on atom groups (index groups)
- Default groups: System, Protein, Backbone, C-alpha, Water, etc.
- Create custom groups: `gmx make_ndx -f structure.gro`
- Most tools accept `-n index.ndx`

## Standard Analysis Tools

### RMSD (Root Mean Square Deviation)
```bash
gmx rms -s topol.tpr -f traj.xtc -o rmsd.xvg -tu ns
```
- Measures structural deviation from reference
- Fit to reference before calculation (typically backbone)
- Cα RMSD: stable protein ~0.1-0.3 nm

### RMSF (Root Mean Square Fluctuation)
```bash
gmx rmsf -s topol.tpr -f traj.xtc -o rmsf.xvg -res
```
- Per-atom or per-residue flexibility
- High RMSF: flexible loops, termini; Low RMSF: core, active site
- Correlate with B-factors from crystallography

### Radius of Gyration
```bash
gmx gyrate -s topol.tpr -f traj.xtc -o gyrate.xvg
```
- Measure of compactness: Rg² = Σ m_i·r_i² / Σ m_i
- Unfolding: Rg increases; compaction: Rg decreases

### Radial Distribution Function
```bash
gmx rdf -s topol.tpr -f traj.xtc -o rdf.xvg -ref "group A" -sel "group B"
```
- Pair correlation function g(r)
- Solvent structure, ion coordination, binding site analysis

### Mean Square Displacement
```bash
gmx msd -s topol.tpr -f traj.xtc -o msd.xvg -beginfit -1 -endfit -1
```
- Diffusion coefficient from Einstein relation: D = MSD/(6t)
- Fit linear region of MSD vs time

### Hydrogen Bonds
```bash
gmx hbond -s topol.tpr -f traj.xtc -num hbnum.xvg -dist hbdist.xvg -ang hbang.xvg
```
- Donor-Acceptor cutoff: 0.35 nm, Angle cutoff: 30°
- Secondary structure stabilization, protein-ligand interactions

### Clustering
```bash
gmx cluster -s topol.tpr -f traj.xtc -method gromos -cutoff 0.2 -cl clusters.pdb
```
- GROMOS method: RMSD-based, deterministic
- `-cutoff 0.2 nm`: similar conformations
- `-cl`: output cluster representatives as PDB

### Secondary Structure (DSSP)
```bash
gmx dssp -f traj.xtc -s topol.tpr -o ss.dat -num scount.xvg
```
- Per-residue secondary structure over time
- Native implementation, no external DSSP binary needed

## Other Analysis Methods

### General Properties
```bash
gmx energy -f ener.edr -o potential.xvg
```
- Extract: potential, kinetic, total energy, temperature, pressure, volume, density
- Check equilibration: stable energy, temperature, density

### Covariance Analysis
```bash
gmx covar -s topol.tpr -f traj.xtc -o eigenval.xvg -v eigenvec.trr
gmx anaeig -s topol.tpr -f traj.xtc -v eigenvec.trr -first 1 -last 2 -2d proj.xvg
```
- Principal Component Analysis of atomic fluctuations
- Essential dynamics: dominant collective motions
- First 2-3 PCs capture >70% of variance

### Correlation Functions
- Auto- and cross-correlation of time series
- Hydrogen bond lifetime, dipole relaxation

### Curve Fitting
- A limited set of functions, mainly sums of exponentials (`exp`, `aexp`, `exp_exp`, `exp5`, `exp7`, `exp9`)
- `gmx analyze -f data.xvg -g fit.log -fitfn exp`

### Dihedral Analysis
```bash
gmx rama -s topol.tpr -f traj.xtc -o rama.xvg
gmx chi -s topol.tpr -f traj.xtc -g chi.log
```
- Ramachandran plots: φ/ψ backbone dihedrals
- Chi angles: side-chain rotamer analysis

## Key Takeaways
1. Cα RMSD < 0.3 nm indicates stable protein; RMSD is a degenerate metric — cannot assess convergence alone
2. RMSF identifies flexible regions (loops > helices > sheets)
3. Rg monitors folding/compaction state
4. RDF reveals solvent/ion structure around solute
5. MSD linear region gives diffusion coefficient
6. Hydrogen bonds defined by D-A distance < 0.35 nm, hydrogen-donor-acceptor angle ≤ 30°

## Practical Analysis Workflow (Lemkul Tutorial)

Standard post-production analysis sequence. CC-BY 4.0.

### Step 0: Correct Periodicity (ALWAYS FIRST)
```bash
gmx trjconv -s md.tpr -f md.xtc -o md_noPBC.xtc -pbc mol -center
# Select Protein (1) to center, System (0) for output
```
Without this, the protein may appear broken across periodic boundaries.

### Step 1: Structural Stability
```bash
# RMSD vs starting structure (after equilibration)
gmx rms -s md.tpr -f md_noPBC.xtc -o rmsd.xvg -tu ns
# Select Backbone (4) for both fit and calculation

# RMSD vs crystal structure
gmx rms -s em.tpr -f md_noPBC.xtc -o rmsd_xtal.xvg -tu ns
# em.tpr still has the original crystal coordinates (pre-EM)

# RMSF per residue
gmx rmsf -s md.tpr -f md_noPBC.xtc -o rmsf.xvg -res
```
**Interpreting RMSD**: For a stable ~15 kDa protein, RMSD ~0.09 ± 0.01 nm. Larger complexes naturally have larger RMSD. RMSD cannot assess convergence — it's a degenerate metric that accumulates many small deviations.

### Step 2: Compactness
```bash
gmx gyrate -s md.tpr -f md_noPBC.xtc -o gyrate.xvg -sel Protein -tu ns
```
Stable Rg ≈ stable fold. Drifting Rg → unfolding or compaction.

### Step 3: Secondary Structure
```bash
gmx dssp -s md.tpr -f md_noPBC.xtc -tu ns -o dssp.dat -num dssp_num.xvg
```
Native implementation, no external `dssp` binary needed. Tracks α-helix/β-sheet/coil persistence per residue over time.

### Step 4: Hydrogen Bond Analysis
GROMACS uses two criteria (NOT the conventional donor-H-acceptor angle):
- Donor-acceptor distance ≤ 0.35 nm (`-hbr` flag)
- Hydrogen-donor-acceptor angle ≤ 30° (`-hba` flag)

```bash
# Backbone H-bonds (use MainChain+H, NOT Backbone — Backbone has no H!)
gmx hbond -s md.tpr -f md_noPBC.xtc -tu ns -num hbnum_mainchain.xvg
# Select MainChain+H (7) for both groups

# Sidechain H-bonds
gmx hbond -s md.tpr -f md_noPBC.xtc -tu ns -num hbnum_sidechain.xvg
# Select SideChain (8) for both groups

# Protein-water H-bonds
gmx hbond -s md.tpr -f md_noPBC.xtc -tu ns -num hbnum_prot_wat.xvg
# Select Protein (1) and Water/SOL (12/13)
```

### Step 5: Smoothing with Running Averages
In XmGrace: Data → Transformations → Running Averages → select dataset → set window (e.g., 500 ps = 50 frames at 10 ps/frame). Smoothing reduces noise while preserving trends.

## Connects To
- **Ch 13**: Command reference for all analysis tools
- **Ch 19**: PBC, minimum image, trjconv periodicity correction
- **Ch 33**: Implementation details

## Terminology

| Term | Notes |
|------|-------|
| Trajectory analysis | The various computations and analyses performed on MD trajectories |
| Index groups | Sets of atoms that the analysis tools operate on |
| RMSD | Root mean square deviation from a reference structure after fitting (usually on the backbone) |
| RMSF | Root mean square fluctuation: time-averaged fluctuation of each atom/residue |
| Radius of gyration (Rg) | Rg² = Σ mi·ri² / Σ mi; measures compactness |
| Radial distribution function (RDF, g(r)) | Pair correlation function; characterizes solvent/ion structure |
| Mean square displacement (MSD) | D = MSD/(6t); diffusion coefficient from the Einstein relation |
| Hydrogen bonds | Donor-acceptor distance ≤ 0.35 nm, hydrogen-donor-acceptor angle ≤ 30° |
| Clustering | GROMOS method (RMSD-based, deterministic clustering) |
| Secondary structure | DSSP algorithm; requires the dssp binary |
| PCA / Essential dynamics | Diagonalization of the covariance matrix; the first 2-3 PCs capture >70% of the variance |
| Energy analysis | Extracts potential/kinetic/total energy/temperature/pressure/volume/density |
| Ramachandran plot | Distribution of φ/ψ backbone dihedral angles |
| Chi (χ) angles | Side-chain rotamer analysis |
| Correlation functions | Autocorrelation (hydrogen bond lifetime/dipole relaxation) and cross-correlation |
| Curve fitting | Fitting to a limited set of functions, mainly sums of exponentials |
| PBC correction | trjconv -pbc mol -center makes molecules whole |
| Running averages | Smoothing in XmGrace/data analysis; reduces noise while preserving trends |
| Distance analysis | `gmx distance` computes the distance between two atoms/groups |
| Angle analysis | `gmx angle` computes bond angle distributions |
| Solvent accessible surface (SASA) | Solvent accessible surface area |
| Order parameter | Lipid tail order parameter -Scd |
| Density profile | Number density/mass density profile along an axis |
| Dielectric constant | Computed from dipole moment fluctuations |
| Free energy landscape | PMF landscape along 2 CVs |
| Gyration tensor | Anisotropy of the protein shape |
| Bond/angle/dihedral distributions | Statistical distributions of the bonded structural parameters (bond lengths/angles/dihedrals) |

**Key concepts**:
- PBC correction is mandatory before analysis: `gmx trjconv -pbc mol -center`; otherwise the protein may appear broken across the boundaries
- RMSD is a degenerate metric and cannot be used alone to assess convergence; backbone RMSD of a stable ~15 kDa protein is ~0.09±0.01 nm
- Hydrogen bond criteria: GROMACS uses the donor-acceptor distance (≤0.35 nm) and the hydrogen-donor-acceptor angle (≤30°), not the conventional DHA angle
- With `gmx hbond`, use the MainChain+H group rather than Backbone (Backbone contains no H!)
- Linear fitting of the MSD requires choosing a suitable region; the beginning and end are usually discarded
- GROMOS clustering: RMSD cut-off 0.2 nm; a deterministic algorithm that repeatedly takes the structure with the most neighbors within the cut-off, with all its neighbors, as a cluster
- PCA: covar computes the covariance and diagonalizes it; anaeig projects the trajectory onto the principal components

Sources: GROMACS 2019.6 manual
