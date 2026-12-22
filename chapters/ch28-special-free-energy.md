# Chapter 28: Special Topics — Free Energy & Pulling

## Core Idea
The pull code applies external forces to defined groups, enabling umbrella sampling, steered MD, and AFM pulling. Combined with the free energy code, it computes potential of mean force (PMF) along reaction coordinates.

## Free Energy Implementation
- `free-energy = yes` enables alchemical transformations
- Couple parameters: `couple-moltype`, `couple-lambda0`, `couple-lambda1`
- `couple-intramol = yes` for intramolecular interactions
- Lambda schedule: `init-lambda` + `delta-lambda` or explicit `init-lambda-state`
- `calc-lambda-neighbors = 1` for BAR analysis
- `nstdhdl = 10` for dH/dλ output frequency
- Separate VdW and Coulomb coupling: `couple-lambda0 = vdw-q`, `couple-lambda1 = none`, with separate `coul-lambdas` and `vdw-lambdas`

## Potential of Mean Force

### Pull Code Setup
```ini
pull                    = yes
pull-ncoords            = 1
pull-ngroups            = 2
pull-group1-name        = Chain_A
pull-group2-name        = Chain_B
pull-coord1-type        = umbrella      ; or constraint, constant-force
pull-coord1-geometry    = distance      ; direction, direction-periodic, cylinder
pull-coord1-groups      = 1 2
pull-coord1-dim         = N N Y
pull-coord1-rate        = 0.0
pull-coord1-k           = 1000          ; force constant (kJ/mol/nm²)
pull-coord1-start       = yes
```

### Pull Types
| Type | Purpose | Key parameters |
|---|---|---|
| `umbrella` | Harmonic restraint along coordinate | `pull-coord1-k` |
| `constraint` | Fixed distance (SHAKE-like) | No force constant needed |
| `constant-force` | Constant pulling force | `pull-coord1-k` as force magnitude |
| `flat-bottom` | Harmonic only above `pull-coord1-init` | `pull-coord1-init`, `pull-coord1-k` |
| `flat-bottom-high` | Harmonic only below `pull-coord1-init` | Lower wall restraint |

### Pull Geometries
| Geometry | Description |
|---|---|
| `distance` | Center-of-mass distance |
| `direction` | Projection onto a vector |
| `direction-periodic` | As `direction`, but without periodic box corrections, for distances over half the box |
| `cylinder` | Along a vector, relative to a local cylindrical part of the reference group |
| `angle` | Angle between groups |
| `dihedral` | Dihedral angle |
| `direction-relative` | Along the vector between a third and a fourth pull group |

## Non-Equilibrium Pulling
- Constant velocity: `pull-coord1-rate > 0`
- Steered MD: time-dependent pulling
- Jarzynski equality for free energy from non-equilibrium work
- Multiple trajectories needed for convergence

## Workflow
```bash
# Generate umbrella windows
for i in $(seq 0 0.1 3.0); do
    # Set pull-coord1-init = $i and pull-coord1-start = no in each window
    mkdir -p window_${i}
    gmx grompp -f umbrella.mdp -c npt.gro -p topol.top -n index.ndx -o window_${i}/topol.tpr
done

# Run all windows
mpirun -np 31 gmx_mpi mdrun -multidir window_*

# Analyze with WHAM
gmx wham -it tpr_files.dat -if pullf_files.dat -o profile.xvg -hist histo.xvg
```

## Key Takeaways
1. Umbrella sampling is the standard method for 1D PMF calculations
2. WHAM or umbrella integration for post-processing
3. Pull force constant ~1000 kJ/mol/nm² is typical
4. Use 20-40 windows for well-converged PMF
5. Non-equilibrium pulling needs many trajectories (Jarzynski)

## Connects To
- **Ch 21**: Free energy theory
- **Ch 25**: Soft-core potentials
- **Ch 29**: AWH (automatic alternative to umbrella sampling)

## Practical Umbrella Sampling Workflow (Lemkul Tutorial)

Based on peptide dissociation from Aβ42 protofibril (Lemkul & Bevan, 2010). CC-BY 4.0.

### Step 1: Generate Configurations via Pulling
```ini
pull                    = yes
pull-ncoords            = 1
pull-ngroups            = 2
pull-group1-name        = Chain_A      ; the molecule being pulled
pull-group2-name        = Chain_B      ; immobile reference
pull-coord1-type        = umbrella
pull-coord1-geometry    = distance
pull-coord1-groups      = 1 2
pull-coord1-start       = yes          ; reference starts at the initial COM distance
pull-coord1-rate        = 0.01         ; nm/ps — SLOW for near-equilibrium
pull-coord1-k           = 1000         ; kJ/mol/nm²
```
```bash
gmx grompp -f pull.mdp -c npt.gro -p topol.top -n index.ndx -t npt.cpt -o pull.tpr
gmx mdrun -deffnm pull -pf pullf.xvg -px pullx.xvg
```

### Step 2: Extract Frames at Target Spacings
Read `pullx.xvg` to find the frame where COM distance ≈ target for each window. Extract with `trjconv`. Typical spacing: 0.1–0.2 nm, ensuring ~1–2 Å overlap in position distributions.

### Step 3: Run Umbrella Windows
Each window: fixed restraint (`pull-coord1-rate = 0.0`), 5–20 ns production, independent directory.
```ini
pull-coord1-init        = <target_distance>
pull-coord1-rate        = 0.0          ; fixed position
pull-coord1-k           = 1000
```

**Force constant tuning:**
- Too weak (k < 500): system drifts, poor localization
- Too strong (k > 3000): sampling too narrow, poor overlap
- **Rule of thumb**: k should produce σ ≈ 0.05–0.1 nm in the position distribution

### Step 4: WHAM Analysis
```bash
gmx wham -it tpr-files.dat -if pullf-files.dat -o profile.xvg -hist histo.xvg
```
- **Check histogram overlap before WHAM**: visualize position distributions from each window
- Gaps = windows too far apart or force constant too strong → WHAM fails
- ΔG_bind = PMF_minimum − PMF_plateau

### Common Pitfalls
| Issue | Cause | Fix |
|---|---|---|
| WHAM fails to converge | No histogram overlap | Decrease window spacing or decrease k |
| PMF not smooth | Insufficient sampling | Longer production per window (> 10 ns) |
| Unphysical PMF shape | Pull rate too high in Step 1 | Reduce `pull-coord1-rate` to ≤ 0.005 |
| Reference drifts | Chain_B too small | Apply position restraints to reference group |

## Terminology

| Term | Notes |
|------|-------|
| free energy calculation | Thermodynamic integration or BAR method |
| end states | λ=0 (initial state) and λ=1 (final state) |
| lambda vector | Independent Coulomb/VdW/bonded/restraint/mass components |
| thermodynamic integration (TI) | Integration of ∂H/∂λ |
| potential of mean force (PMF) | Free energy profile along a reaction coordinate |
| entropy contribution | Vpmf(r) = -(nc-1)kBT log(r) |
| non-equilibrium pulling | Pulling at constant velocity |
| Jarzynski equality | Free energy from non-equilibrium work |
| pull code | Applies forces/constraints to the centers of mass of atom groups |
| umbrella pulling | Harmonic potential maintains the distance |
| constraint pulling | SHAKE constraint fixes the distance |
| constant-force pulling | Pulling with a constant force |
| flat-bottom pulling | No force within the interval |
| pull geometry | distance/direction/cylinder/angle/dihedral |
| direction-relative | As direction, but the pull vector points from the COM of a third to the COM of a fourth pull group |
| cylinder geometry | Suitable for lipid bilayer PMFs |
| cosine weighting | Cosine weighting profile, defines the reference position in periodic systems |
| WHAM analysis | Weighted histogram analysis method |

**Key concepts**: Free energy calculations in GROMACS are implemented through λ vector coupling. Since version 4.6, the Coulomb, van der Waals, bonded, restraint, and mass components can be adjusted independently, which allows gradual free energy paths where the Coulomb terms are turned off first and the van der Waals terms afterwards. There are several methods for calculating a PMF: the pull code (between the centers of mass of molecules/groups of molecules), AWH (adaptive biasing), and the free energy code combined with harmonic bonds/constraints. The Jarzynski relation can be used to calculate equilibrium free energy changes from the work of non-equilibrium pulling. The pull code supports several geometry types, of which the cylinder geometry is particularly suitable for lipid bilayer PMFs. Note the correction for the entropic effect: halving the distance contributes about 3.5 kJ/mol at 300 K. Strictly speaking, constraint pulling only applies to groups that are not connected by constraints to the rest of the system (with constraints = all-bonds: whole molecules or groups of molecules), but the error is negligible for large groups with small forces.

Sources: GROMACS 2019.6 manual (§5.8.1-5.8.4)
