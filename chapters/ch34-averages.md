# Chapter 34: Averages & Fluctuations

## Core Idea
Thermodynamic properties from MD are ensemble averages with statistical errors. GROMACS implements block averaging and fluctuation formulas for computing properties like heat capacity, compressibility, and thermal expansion from simulation trajectories.

## Formulae for Averaging
- **Mean**: ⟨A⟩ = (1/N) Σ A_i
- **Variance**: σ² = ⟨A²⟩ − ⟨A⟩²
- **Standard error**: SEM = σ/√N_eff (corrected for correlation)
- **Block averaging**: Divide trajectory into blocks, compute mean of block means, standard deviation of block means divided by √(number of blocks) = standard error

## Key Fluctuation Formulas

### Heat Capacity (NVT)
C_V = (⟨E²⟩ − ⟨E⟩²) / (k_B T²)

### Isothermal Compressibility (NPT)
κ_T = (⟨V²⟩ − ⟨V⟩²) / (k_B T ⟨V⟩)

### Thermal Expansion Coefficient (NPT)
α = (⟨V·H⟩ − ⟨V⟩·⟨H⟩) / (k_B T² ⟨V⟩)

## Implementation in GROMACS
- Energy averages accumulated in blocks
- `gmx energy -f ener.edr -fluct_props -nmol N` computes fluctuation properties
- Block size affects error estimates — check convergence with block size

## Key Takeaways
1. Block averaging is the standard method for error estimation
2. The naive standard error σ/√N underestimates the error (correlated data)
3. Fluctuation properties converge slowly — need long trajectories
4. Heat capacity from NVT, compressibility from NPT

## Connects To
- **Ch 32**: Analysis tools
- **Ch 33**: Implementation details

## Terminology

| Term | Notes |
|------|-------|
| Ensemble Average | Macroscopic properties are ensemble averages over a statistical ensemble |
| Classical Limit | At room temperature k_B T/h ≈ 200 cm^{-1}; motions at frequencies above this may misbehave |
| Block Averaging | Divides the data set into blocks and estimates the error from the variance between the block averages |
| Mean / Average | ⟨A⟩ = (1/N) Σ A_i |
| Variance | σ² = ⟨A²⟩ - ⟨A⟩² |
| Standard Error | SEM = σ/√N_eff, accounting for time correlation |
| Autocorrelation Function | Assesses the time correlation between data points |
| Quantum Correction | Correction to the energy and specific heat of the classical harmonic oscillator (Eqs. 5.3, 5.4) |
| Heat Capacity at Constant Volume (C_V) | (⟨E²⟩-⟨E⟩²)/(k_B T²), NVT simulation |
| Heat Capacity at Constant Pressure (C_p) | NPT simulation; requires Enthalpy and Temp |
| Thermal Expansion Coefficient (alpha) | (⟨V·H⟩-⟨V⟩·⟨H⟩)/(k_B T²⟨V⟩), NPT simulation |
| Isothermal Compressibility (kappa_T) | (⟨V²⟩-⟨V⟩²)/(k_B T⟨V⟩), NPT simulation |
| Adiabatic Bulk Modulus | Requires Vol and Temp |
| Fluctuation Properties | Thermodynamic properties computed from energy fluctuations |
| Drift | Obtained by fitting a least-squares straight line; the difference between the first and last points |
| Quantum Harmonic Oscillator | In its ground state at the zero-point level ½hν; the classical harmonic oscillator absorbs too much energy |
| Constraints | Treating bonds as constraints rather than harmonic oscillators allows larger time steps |
| Configurational Space Sampling | MD simulation generates a representative equilibrium ensemble |
| Hydrogen Mass Repartitioning (HMR) | Increases the mass of hydrogen atoms to allow a larger time step |
| Virial Theorem | Fluctuations of the virial can be two orders of magnitude larger than its average |
| Least-Squares Fit | Used for energy drift analysis |
| Cumulant | Relative deviations of the third and fourth cumulants |
| `gmx energy -fluct_props` (Fluctuation Properties Analysis) | Computes thermodynamic properties based on energy fluctuations |
| Analytical Block Averaging Curve | Derived by Hess (2002); used for error estimation |
| Canonical Ensemble | NVT ensemble; sampling yields the correct distribution |
| Energy Conservation | Long-time energy conservation requires double precision |

Sources: GROMACS 2019.6 manual (§5.12 Averages and fluctuations, §5.2.2 Molecular Dynamics Simulations)
