# Chapter 9: Molecular Dynamics Parameters (.mdp options)

## Core Idea
The .mdp file controls every aspect of a GROMACS simulation. Understanding the key parameters — integrator, timestep, temperature/pressure coupling, constraints, cutoffs, and output frequency — is essential for setting up correct and efficient simulations.

## Key Parameter Reference

### Preprocessing
| Parameter | Type | Default | Description |
|---|---|---|---|
| `include` | string | — | Directories to include in topology (-I format) |
| `define` | string | — | Preprocessor defines (-DPOSRES, -DFLEXIBLE) |

### Run Control
| Parameter | Type | Default | Description |
|---|---|---|---|
| `integrator` | enum | `md` | `md`, `md-vv`, `md-vv-avek`, `sd`, `bd`, `steep`, `cg`, `l-bfgs`, `nm`, `tpi`, `tpic`, `mimic` |
| `tinit` | real | 0 | Starting time (ps) |
| `dt` | real | 0.001 | Time step (ps). Standard: 0.002 |
| `nsteps` | int | 0 | Number of steps (-1 = no maximum) |
| `init-step` | int | 0 | Starting step number |
| `simulation-part` | int | 0 | Simulation part number |
| `mts` | enum | `no` | Multiple time stepping: `no`, `yes` |

### Integrator Details
| Integrator | Description | Best use |
|---|---|---|
| `md` | Leap-frog (default) | Production MD |
| `md-vv` | Velocity Verlet | Nose-Hoover/PR coupling |
| `md-vv-avek` | VV with averaged KE | Accurate Nose-Hoover |
| `sd` | Stochastic dynamics (Langevin) | Implicit solvent, thermostat |
| `bd` | Brownian dynamics | Coarse-grained, implicit solvent |
| `steep` | Steepest descent | Initial EM |
| `cg` | Conjugate gradient | Final EM refinement |
| `l-bfgs` | Quasi-Newton BFGS | Fast EM (not parallel) |
| `nm` | Normal mode analysis | Vibrational analysis |

### Output Control
| Parameter | Default | Description |
|---|---|---|
| `nstxout` | 0 | Steps between coordinate output (.trr) |
| `nstvout` | 0 | Steps between velocity output (.trr) |
| `nstfout` | 0 | Steps between force output (.trr) |
| `nstxout-compressed` | 0 | Steps between compressed output (.xtc) |
| `nstenergy` | 1000 | Steps between energy output (.edr) |
| `nstlog` | 1000 | Steps between log output (.log) |

### Neighbor Searching
| Parameter | Default | Description |
|---|---|---|
| `cutoff-scheme` | `Verlet` | `Verlet` (only option now) |
| `nstlist` | 10 | Steps between neighbor list update |
| `rlist` | 1.0 | Neighbor list cutoff (nm) |
| `verlet-buffer-tolerance` | 0.005 | Buffer tolerance (kJ/mol/ps) |

### Electrostatics
| Parameter | Default | Description |
|---|---|---|
| `coulombtype` | `Cut-off` | `Cut-off`, `PME`, `P3M-AD`, `Reaction-Field`, `Ewald` |
| `rcoulomb` | 1.0 | Coulomb cutoff (nm) |
| `coulomb-modifier` | `Potential-shift` | Modifier at cutoff |
| `fourierspacing` | 0.12 | PME grid spacing (nm) |
| `pme-order` | 4 | PME interpolation order |
| `ewald-rtol` | 1e-5 | Ewald relative tolerance |

### VdW
| Parameter | Default | Description |
|---|---|---|
| `vdwtype` | `Cut-off` | `Cut-off`, `PME`, `Shift`, `Switch` |
| `rvdw` | 1.0 | VdW cutoff (nm) |
| `vdw-modifier` | `Potential-shift` | Modifier at cutoff |
| `DispCorr` | `no` | Dispersion correction: `no`, `EnerPres`, `Ener` |

### Temperature Coupling
| Parameter | Default | Description |
|---|---|---|
| `tcoupl` | `no` | `no`, `berendsen`, `nose-hoover`, `v-rescale`, `andersen`, `andersen-massive` |
| `tc-grps` | — | Temperature coupling groups |
| `tau-t` | — | Coupling time constant (ps) |
| `ref-t` | — | Reference temperature (K) |
| `nsttcouple` | -1 | Steps between temperature coupling |
| `nh-chain-length` | 10 | Nose-Hoover chain length |

### Pressure Coupling
| Parameter | Default | Description |
|---|---|---|
| `pcoupl` | `no` | `no`, `berendsen`, `C-rescale`, `Parrinello-Rahman`, `MTTK` |
| `pcoupltype` | `isotropic` | `isotropic`, `semiisotropic`, `anisotropic`, `surface-tension` |
| `tau-p` | 5 | Pressure coupling time constant (ps) |
| `ref-p` | — | Reference pressure (bar) |
| `compressibility` | — | Compressibility (bar⁻¹, typically 4.5e-5 for water) |
| `refcoord-scaling` | `no` | Coordinate scaling type: `no`, `all`, `com` |

### Velocity Generation
| Parameter | Default | Description |
|---|---|---|
| `gen-vel` | `no` | Generate velocities: `no`, `yes` |
| `gen-temp` | 300 | Temperature for velocity generation (K) |
| `gen-seed` | -1 | Random seed (-1 = pseudo random seed) |

### Constraints
| Parameter | Default | Description |
|---|---|---|
| `constraints` | `none` | `none`, `h-bonds`, `all-bonds`, `h-angles`, `all-angles` |
| `constraint-algorithm` | `LINCS` | `LINCS`, `SHAKE` |
| `continuation` | `no` | Continuing from checkpoint: `no`, `yes` |
| `lincs-order` | 4 | LINCS expansion order |
| `lincs-iter` | 1 | LINCS iterations |
| `lincs-warnangle` | 30 | LINCS warning angle (degrees) |

### Energy Minimization
| Parameter | Default | Description |
|---|---|---|
| `emtol` | 10.0 | EM tolerance (kJ/mol/nm) |
| `emstep` | 0.01 | Initial EM step size (nm) |
| `nstcgsteep` | 1000 | Steps between steep for CG |
| `nbfgscorr` | 10 | BFGS correction steps |

## Worked Example: Standard Production MD .mdp
```ini
integrator          = md
dt                  = 0.002
nsteps              = 50000000    ; 100 ns
nstxout-compressed  = 5000        ; every 10 ps
nstenergy           = 1000        ; every 2 ps
nstlog              = 1000

cutoff-scheme       = Verlet
nstlist             = 20
rlist               = 1.0
coulombtype         = PME
rcoulomb            = 1.0
vdwtype             = Cut-off
rvdw                = 1.0
fourierspacing      = 0.12
pme-order           = 4

tcoupl              = v-rescale
tc-grps             = Protein Non-Protein
tau-t               = 0.1   0.1
ref-t               = 300   300

pcoupl              = Parrinello-Rahman
pcoupltype          = isotropic
tau-p               = 5.0
ref-p               = 1.0
compressibility     = 4.5e-5

constraints         = h-bonds
constraint-algorithm = LINCS
continuation        = yes
```

## Key Takeaways
1. `dt=0.002` with `constraints=h-bonds` is the production standard
2. Set `rcoulomb = rvdw` (e.g. 1.0 nm); `rlist` is set by the Verlet buffer
3. Use `tc-grps = Protein Non-Protein` to couple protein and solvent separately
4. V-rescale for thermostat, Parrinello-Rahman for barostat in production
5. `continuation=yes` is critical for restarts from checkpoint

## Connects To
- **Ch 4**: Getting started workflow
- **Ch 20**: Thermostat/barostat algorithms
- **Ch 25**: Electrostatic and VdW interaction details

## Terminology

| Term | Notes |
|------|-------|
| preprocessing | include / define |
| run control | integrator / dt / nsteps |
| integrator | md, md-vv, sd, steep, cg, etc. |
| time step (dt) | Standard 0.002 ps (2 fs) |
| number of steps (nsteps) | -1 means no maximum |
| output control | nstxout / nstvout / nstenergy |
| neighbor searching / neighbor list | nstlist / rlist / verlet-buffer-tolerance |
| cutoff scheme | Verlet by default; the group scheme is deprecated |
| Coulomb interaction | coulombtype / rcoulomb |
| PME (Particle-Mesh Ewald) | fourierspacing / pme-order |
| van der Waals interactions | vdwtype / rvdw / DispCorr |
| temperature coupling / thermostat | tcoupl / tc-grps / tau-t / ref-t |
| pressure coupling / barostat | pcoupl / pcoupltype / tau-p / ref-p |
| bond constraints | constraints / constraint-algorithm |
| LINCS algorithm | Linear constraint solver, default |
| velocity generation | gen-vel / gen-temp / gen-seed |
| EM (energy minimization) tolerance | emtol / emstep |
| center-of-mass pulling | pull / pull-ncoords |
| free energy calculation | free-energy / couple-lambda, etc. |

**Key concepts**: The .mdp file contains all the parameter settings of a simulation. The most important parameters include: the integrator (md is the default leap-frog integrator), the time step (the standard is 2 fs together with h-bonds constraints), neighbor searching (the Verlet scheme is the default and the only one recommended), the Coulomb type (PME is the standard method for long-range electrostatics), temperature coupling (v-rescale is the most robust choice), pressure coupling (Parrinello-Rahman is the standard for production simulations), and constraints (constraints=h-bonds together with the LINCS algorithm). The mdp options in the GROMACS 2019.6 manual are organized by topics such as preprocessing, run control, output control, neighbor searching, electrostatics, VdW, temperature coupling, pressure coupling, constraints, velocity generation, pulling, and free energy calculations.

Sources: GROMACS 2019.6 manual (§3.8)
