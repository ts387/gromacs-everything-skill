# Chapter 18: Definitions & Units

## Core Idea
GROMACS uses a consistent unit system (nm, ps, kJ/mol, K, e, bar) that simplifies MD calculations. Understanding the notation conventions and precision considerations is essential for correct parameter specification.

## MD Units
| Quantity | Unit | Value |
|---|---|---|
| Length | nm | 1 nm = 10 Å |
| Time | ps | 1 ps = 10⁻¹² s |
| Mass | amu (u) | 1.66054×10⁻²⁷ kg |
| Energy | kJ/mol | 1 kJ/mol ≈ 0.239 kcal/mol |
| Temperature | K | Boltzmann constant implicit |
| Charge | e | 1.60218×10⁻¹⁹ C |
| Pressure | bar | 1 bar = 10⁵ Pa |
| Force | kJ/mol/nm | 1 kJ/mol/nm ≈ 1.66 pN |
| Velocity | nm/ps | 1 nm/ps = 1000 m/s |

## Key Constants
- **Electrostatic constant f**: 1/(4πε₀) = 138.935458 kJ mol⁻¹ nm e⁻²
- **Boltzmann constant k_B**: Implicitly included via temperature
- **Gas constant R**: 8.3144621×10⁻³ kJ mol⁻¹ K⁻¹

## Notation
- **Bold**: Vector quantities (r, v, F)
- **Italic**: Scalar quantities (r, V, T)
- **Subscript i,j**: Particle indices
- **r_ij**: Vector from particle i to particle j, r_j − r_i
- **r_ij**: Distance between particles i and j

## Precision
- **Single precision**: 7 significant digits, not used for critical variables
- **Double precision**: 15 significant digits, required for normal mode analysis, energy minimization to very high accuracy
- **Mixed precision**: The default build; coordinates, velocities and forces in single precision, critical variables such as the virial in double

## Reduced Units
Used in some specialized contexts where quantities are expressed in dimensionless form using Lennard-Jones parameters σ and ε as base units.

## Key Takeaways
1. Always use consistent units: nm, ps, kJ/mol, K, e, bar
2. The electrostatic constant f = 138.935458 is used internally
3. Mixed precision is sufficient for 99% of MD simulations
4. Use double precision only for normal mode analysis, very accurate minimization or long-term energy conservation of large systems

## Connects To
- **Ch 9**: MDP parameters (use these units)
- **Ch 23**: Non-bonded interaction formulas

## Terminology

| Term | Notes |
|------|-------|
| Vector (bold italic) | E.g. r_i, position vector |
| Scalar, vector length (italic) | E.g. r_i, scalar distance |
| Position vector | r_i, the position of particle i |
| Inter-particle vector | r_ij = r_j − r_i |
| Inter-particle distance | r_ij = \|r_ij\| |
| Force vector | F_i, the force acting on particle i |
| Length unit | nm (10⁻⁹ m), basic MD unit |
| Mass unit | u (atomic mass unit) = 1.66054×10⁻²⁷ kg |
| Time unit | ps (10⁻¹² s), basic MD unit |
| Charge unit | e (elementary charge) = 1.60218×10⁻¹⁹ C |
| Temperature unit | K, basic MD unit |
| Energy unit | kJ/mol, derived unit |
| Force unit | kJ mol⁻¹ nm⁻¹, derived unit |
| Pressure unit | bar, derived unit |
| Velocity unit | nm/ps = 1000 m/s |
| Dipole moment unit | e·nm |
| Electric potential unit | kJ mol⁻¹ e⁻¹ ≈ 0.010364 V |
| Electric field unit | kJ mol⁻¹ nm⁻¹ e⁻¹ ≈ 1.036×10⁷ V/m |
| Electrostatic constant f (electric conversion factor) | f = 1/(4πε₀) = 138.935458 kJ mol⁻¹ nm e⁻² |
| Boltzmann/gas constant, k_B and R (same value) | 0.0083144621 kJ mol⁻¹ K⁻¹ (k_B = R in MD units) |
| Planck constant h | 0.399031271 kJ mol⁻¹ ps |
| Dirac constant ℏ | 0.0635077993 kJ mol⁻¹ ps |
| Speed of light c | 299792.458 nm/ps |
| Avogadro's number N_AV | 6.02214129×10²³ mol⁻¹ |
| Reduced units | ε_ii = σ_ii = m_i = k_B = 1, used for LJ systems |
| Mixed precision | Critical variables in double precision, state vectors in single precision, default configuration |
| Double precision | 20%-100% slower than mixed precision, requires cmake -DGMX_DOUBLE=on |

**Key concepts**:
1. **The MD unit system is self-consistent**: The basic units are nm, ps, e, u, K. All derived units follow from these. Units must not be changed arbitrarily, as this leads to inconsistencies. For example, if Å is used instead of nm, the unit of time becomes 0.1 ps; if kcal/mol is used instead of kJ/mol, the unit of time becomes 0.488882 ps
2. **k_B = R**: In MD units there is no distinction between Boltzmann's constant and the ideal gas constant; both are 0.0083144621 kJ mol⁻¹ K⁻¹. This is the result of expressing quantities per mole
3. **The special case of reduced temperature**: The reduced temperature is k_B T, that is 0.008314... times the GROMACS temperature T. A GROMACS temperature T=1 corresponds to a reduced temperature of about 0.008; for a reduced temperature of 1, the GROMACS temperature should be 120.27236
4. **Mixed precision is sufficient**: Energies are accurate up to the last decimal, and the last one or two decimals of the forces are non-significant. The virial is less accurate than the forces. Because MD is chaotic, trajectories diverge faster in mixed precision than in double precision
5. **When to use double precision**: normal mode analysis, calculation/diagonalization of the Hessian matrix, long-term energy conservation (large systems)

**Key formulas**:
- Electrostatic conversion: V = f·q²/r, F = f·q²/r², where f = 1/(4πε₀) = 138.935458
- Electric potential/field: Φ(r) = f·Σ_j q_j/|r−r_j|, E(r) = f·Σ_j q_j·(r−r_j)/|r−r_j|³
- LJ potential (reduced units): V_LJ = 4ε[(σ/r)¹² − (σ/r)⁶]

Sources: GROMACS 2019.6 manual, §5.3
