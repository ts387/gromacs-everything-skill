# Chapter 39: Advanced MDP Parameters

## Core Idea
Beyond basic simulation parameters, GROMACS supports advanced .mdp options for free energy calculations, enhanced sampling (AWH, expanded ensemble, pull code), and QM/MM. These parameters enable specialized simulation workflows.

## Free Energy Parameters
| Parameter | Default | Description |
|---|---|---|
| `free-energy` | no | Enable free energy calculation |
| `couple-moltype` | — | Molecule to couple/decouple |
| `couple-lambda0` | vdw-q | Interactions at lambda=0 |
| `couple-lambda1` | none | Interactions at lambda=1 |
| `couple-intramol` | no | Couple intramolecular |
| `init-lambda` | 0.0 | Starting lambda |
| `delta-lambda` | 0.0 | Lambda step per window |
| `init-lambda-state` | -1 | Explicit lambda state |
| `nstdhdl` | 10 | dH/dλ output frequency |
| `calc-lambda-neighbors` | -1 | Lambda neighbors for BAR |
| `sc-alpha` | 0.0 | Soft-core alpha |
| `sc-power` | 1 | Soft-core power |
| `sc-sigma` | 0.3 | Soft-core sigma (nm) |
| `sc-coul` | no | Soft-core Coulomb |

## Expanded Ensemble Parameters
| Parameter | Description |
|---|---|
| `expanded-ensemble` | Enable expanded ensemble |
| `nstexpanded` | Update frequency |
| `lmc-stats` | Lambda dynamics method |
| `lmc-weights-equil` | Weight equilibration steps |
| `weight-equil-wl-delta` | Wang-Landau delta |

## Pull Code Parameters (Advanced)
| Parameter | Description |
|---|---|
| `pull-print-com` | Print center of mass |
| `pull-print-ref-value` | Print reference value |
| `pull-print-components` | Print vector components |
| `pull-nstxout` | COM output frequency |
| `pull-nstfout` | Force output frequency |
| `pull-pbc-ref-prev-step-com` | PBC reference handling |

## AWH Parameters (Advanced)
| Parameter | Description |
|---|---|
| `awh-nstout` | Output frequency |
| `awh-nstsample` | Sampling frequency |
| `awh-share-group` | Bias sharing group |
| `awh-target` | Target distribution |
| `awh-error-init` | Initial error estimate |
| `awh-growth` | Error growth strategy |
| `awh-equilibrate-histogram` | Equilibration mode |

## QM/MM Parameters
| Parameter | Description |
|---|---|
| `QMMM` | Enable QM/MM |
| `QMMM-grps` | QM atom groups |
| `QMmethod` | QM method |
| `QMbasis` | Basis set |
| `QMcharge` | QM region charge |
| `QMmult` | QM multiplicity |
| `SH` | Surface hopping |

## Key Takeaways
1. Free energy needs soft-core: sc-alpha=0.5, sc-power=1, sc-sigma=0.3
2. Expanded ensemble is convenient for lambda sampling
3. AWH convergence depends critically on diffusion estimate
4. QM/MM requires separate QM software (CP2K or MiMiC)

## Connects To
- **Ch 9**: Basic MDP parameters
- **Ch 21**: Free energy theory
- **Ch 28-30**: Special topics

## Terminology

| Term | Notes |
|------|-------|
| free-energy = yes | Enables free energy calculation: alchemical free-energy perturbation/integration |
| couple-moltype | Coupled molecule type: the molecule type for which the B state is defined implicitly |
| couple-lambda0 / couple-lambda1 | Coupling initial/final states: q/vdw/vdw-q/none, the parameters at λ=0 and λ=1 |
| couple-intramol | Intramolecular coupling: whether to couple the intramolecular interactions of the selected molecule type |
| fep-lambdas | Default λ array [0-1], used for the other lambda arrays when they are not specified |
| coul-lambdas | λ vector of the Coulomb component, can be scheduled independently of vdw |
| vdw-lambdas | λ vector of the VDW component |
| bonded-lambdas | λ vector of the bonded component, controls the bonded terms not marked as restraints |
| restraint-lambdas | λ vector of the restraint terms |
| mass-lambdas | λ vector of the mass component |
| init-lambda-state | Initial λ state: explicitly specifies the λ state index (-1 means not specified) |
| nstdhdl | dH/dλ output frequency: output interval for dhdl.xvg |
| calc-lambda-neighbors | Number of λ neighbors needed for BAR analysis (usually 1) |
| sc-alpha | Soft-core α: soft-core potential parameter, typical value 0.5 |
| sc-power | Soft-core power: exponent of the soft-core potential, typical value 1 |
| sc-sigma | Soft-core σ: soft-core radius (nm), typical value 0.3 |
| sc-coul | Soft-core Coulomb: whether to use soft-core for Coulomb |
| sc-sigma6 | Soft-core σ for the separate C6 parameter |
| expanded-ensemble | Expanded ensemble: Monte Carlo jumps between λ states |
| nstexpanded | Expanded ensemble update frequency: interval between attempted MC moves |
| lmc-stats | Statistical method for lambda dynamics (metropolis-gibbs/wang-landau, etc.) |
| lmc-weights-equil | Number of weight equilibration steps |
| weight-equil-wl-delta | Wang-Landau increment: increment of the WL algorithm |
| awh = yes | AWH bias: enables the accelerated weight histogram |
| awh-nstout | AWH output frequency: output interval for the energy file |
| awh-nstsample | AWH sampling frequency: sampling interval |
| awh-share-group | Bias sharing group: number of the walker group that shares the bias |
| awh-target | Target distribution type: constant/cutoff/boltzmann/local-boltzmann |
| awh-error-init | Initial error: initial bias uncertainty (kJ/mol) |
| awh-growth | Growth strategy: how the error grows (exp-linear) |
| awh-equilibrate-histogram | Histogram equilibration: whether to equilibrate the histogram before growth |
| cover-diameter | Cover diameter: spatial range of the covering criterion when the bias is shared |
| diffusion | Diffusion constant estimate: estimated diffusion coefficient of the reaction coordinate (m²/s) |
| force-constant | Force constant of the AWH harmonic coupling |
| QMMM | Quantum mechanics/molecular mechanics: enables QM/MM |
| QMMM-grps | QM atom groups: index groups for the atoms of the QM region |
| QMmethod | QM method: RHF/UHF/B3LYP, etc. |
| QMbasis | QM basis set: STO-3G/6-31G*, etc. |
| QMcharge / QMmult | QM charge/multiplicity: total charge and spin multiplicity of the QM region |
| SH | Surface hopping non-adiabatic dynamics |
| rotation = yes | Enforced rotation: enables the enforced rotation module |
| rot-group* | Rotation group: index group name |
| rot-type | Rotation type: iso/iso-pf/pm/pm-pf/rm/rm-pf/rm2/rm2-pf/flex/flex-t/flex2/flex2-t |
| k/rate/vec/pivot | Force constant/rate/vector/pivot: parameters of the rotation potential |
| slab-dist | Slab distance: distance between the slabs for a flexible axis |
| min-gauss | Minimum Gaussian cut-off: cut-off for the slab contributions with a flexible axis (0.001) |
| electric-field-x/y/z | Electric field in X/Y/Z: applied electric field E0 ω t0 σ |
| pull-print-com | Pull COM printing: whether to output the COM coordinates |
| pull-nstfout | Pull force output frequency: output frequency for pullf.xvg |
| pull-pbc-ref-prev-step-com | PBC reference handling: the COM of the previous step is used as the reference position |

**Key concepts**:
- Independent control through lambda vectors: a typical strategy is to have coul-lambdas ahead of vdw-lambdas, with bonded-lambdas in sync with vdw-lambdas
- Soft-core potential: avoids the singularity caused by particles disappearing at λ=0; sc-alpha=0.5, sc-power=1 are common settings
- Expanded ensemble: MC jumps between λ states without having to simulate all intermediate states; the Wang-Landau method adjusts the weights automatically
- Key AWH parameters: the diffusion estimate is the most important; force-constant should be set to the maximum value the time step supports
- Enforced rotation: fixed axis (isotropic/parallel/radial) + flexible axis (slab division with Gaussian weighting), 12 potential variants
- Electric field: 4-parameter format E0 ω t0 σ; σ=0 means not pulsed, ω=0 means static
- QM/MM: requires an external QM program (CP2K/MiMiC); link atoms cap the QM/MM boundary

Sources: GROMACS 2019.6 manual
