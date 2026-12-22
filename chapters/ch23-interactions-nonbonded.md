# Chapter 23: Non-bonded Interactions

## Core Idea
Non-bonded interactions (Lennard-Jones + Coulomb) are pair-additive and computed using buffered neighbor lists. The Verlet cutoff scheme applies a potential shift at the cutoff. PME is the standard method for long-range electrostatics, using FFT on a grid.

## Interaction Forms

### Lennard-Jones Potential
V_LJ(r) = C₁₂/r¹² − C₆/r⁶ = 4ε[(σ/r)¹² − (σ/r)⁶]

- **C₁₂**: Repulsion (Pauli exclusion)
- **C₆**: Dispersion (induced dipole)
- **σ**: Distance where V_LJ = 0
- **ε**: Well depth

### Combination Rules
| Type | σ_ij | ε_ij | Used by |
|---|---|---|---|
| 1 | — | — | GROMOS (geometric C₆, C₁₂) |
| 2 | (σ_ii + σ_jj)/2 | √(ε_ii·ε_jj) | AMBER, CHARMM |
| 3 | √(σ_ii·σ_jj) | √(ε_ii·ε_jj) | OPLS |

### Buckingham Potential
V_bh(r) = A·exp(−Br) − C/r⁶

- More flexible repulsion, more expensive
- **No longer supported by gmx mdrun** — use LJ

### Coulomb Interaction
V_c(r) = f · q_i·q_j / (ε_r · r)

- **f** = 138.935458 kJ mol⁻¹ nm e⁻²
- **ε_r**: Relative dielectric constant (1.0 in vacuum)

## Cutoff Schemes

### Verlet Scheme (Only Option)
- Pair list with buffer zone
- Potential shifted to zero at cutoff
- `rlist ≥ rcoulomb ≥ rvdw` (`rcoulomb > rvdw` only with PME)
- Potential-shift: subtracts a constant; the forces do not change

### Reaction Field
- Continuum dielectric beyond cutoff
- V_rf = f·q_i·q_j/(ε_r·r) · [1 + (ε_rf − ε_r)/(2ε_rf + ε_r) · r³/r_c³] − constant

## Long-Range Electrostatics

### PME (Particle-Mesh Ewald)
1. Assign charges to FFT grid (B-spline interpolation)
2. Solve Poisson equation in reciprocal space (FFT)
3. Interpolate forces back to particles
4. `fourierspacing = 0.12 nm` (grid spacing)
5. `pme-order = 4` (interpolation order)
6. `ewald-rtol = 1e-5` (direct space tolerance)

### Ewald Summation
- Direct space: short-range real-space sum
- Reciprocal space: long-range Fourier sum
- Self-energy correction
- PME is more efficient for large systems

### PPPM
- Alternative to PME
- Not recommended for new simulations

## Long-Range VdW
- **Dispersion correction** (`DispCorr = EnerPres`): Analytical correction for missing LJ tail
- **LJ-PME**: Mesh-based long-range dispersion (like PME for LJ)
- Usually not needed: cutoff + dispersion correction is sufficient

## Key Takeaways
1. PME with fourierspacing=0.12 nm is the production standard
2. Geometric combination rules (type 1) for GROMOS, Lorentz-Berthelot (type 2) for AMBER/CHARMM
3. Buckingham potential is no longer supported
4. Verlet cutoff scheme is the only option in modern GROMACS
5. Dispersion correction (EnerPres) accounts for LJ tail

## Connects To
- **Ch 9**: MDP electrostatics parameters
- **Ch 24**: Bonded interactions
- **Ch 25**: Advanced interactions

## Terminology

| Term | Notes |
|------|-------|
| Non-bonded interactions | Pair-additive Σ_{i<j}V_ij(r_ij), centro-symmetric, F_j=−F_i |
| Repulsion term | C₁₂/r¹² (Pauli repulsion) |
| Dispersion term | −C₆/r⁶ (induced dipole) |
| C-parameter form | V_LJ = C^(12)/r^12 − C^(6)/r^6 |
| σ/ε form | V_LJ = 4ε[(σ/r)^12 − (σ/r)^6] |
| Lennard-Jones force | F_i = −(12C^(12)/r^13 − 6C^(6)/r^7)·r_ij/r_ij |
| Buckingham (exp-6) potential | V = A·exp(−Br) − C/r^6, more flexible repulsion but more expensive |
| Coulomb interaction | V_c = f·q_i·q_j/(ε_r·r_ij), f=138.935458 |
| Relative dielectric constant ε_r | Can be set in the grompp input |
| Reaction field | Continuum with dielectric constant ε_rf beyond the cut-off r_c |
| RF correction | V_crf= f·q_i·q_j/(ε_r·r)[1+(ε_rf−ε_r)/(2ε_rf+ε_r)·r³/r_c³]−constant |
| Generalized RF | Includes the inverse Debye screening length κ, corresponding to ionic strength I |
| Combination rule type 1 | C^(6)_ij=√(C^(6)_ii·C^(6)_jj), C^(12)_ij=√(C^(12)_ii·C^(12)_jj) (GROMOS) |
| Combination rule type 2 | σ_ij=½(σ_ii+σ_jj), ε_ij=√(ε_ii·ε_jj) (Lorentz-Berthelot, AMBER/CHARMM) |
| Combination rule type 3 | σ_ij=√(σ_ii·σ_jj), ε_ij=√(ε_ii·ε_jj) (OPLS) |
| Shift function | Shifts the potential or force by a specific function so that the transition at the cut-off is smooth |
| Force switch function | S_F(r)=A(r−r₁)²+B(r−r₁)³, third-degree polynomial |
| Potential switch function | Fifth-degree polynomial S_V(r) that makes the potential and force continuous at the boundaries |
| Shift vs Switch | No fundamental difference; a switch is a special case of a shift |
| Ewald modified short-range (direct space) | V(r)=f·erfc(βr_ij)/r_ij·q_i·q_j |
| erfc(βr) (complementary error function) | Controls the division between direct and reciprocal space |
| PME (Particle-Mesh Ewald) | Cardinal B-spline interpolation (SPME), accelerated by 3D FFT |
| SPME (Smooth PME) | The PME implementation in GROMACS, using spline interpolation |
| P3M-AD (P3M with analytical differentiation) | Optimized Green influence function, slightly more accurate than PME (<10%) |
| Fourier spacing | Default 0.12 nm, controls the density of the FFT grid |
| PME order (interpolation order) | Default 4th order (cubic), controls the accuracy of the B-spline interpolation |
| ewald-rtol (tolerance) | Default 1e-5, relative strength of the direct-space electrostatics |
| Dispersion correction (DispCorr) | Energy + pressure correction, analytical integration assuming a uniform distribution |
| Average dispersion constant ⟨C₆⟩ | Average over the N(N−1)/2 pairs of a homogeneous mixture |

**Key concepts**:
1. **Three parts of the potential function**: (a) non-bonded terms – LJ/Buckingham + Coulomb/modified Coulomb (dynamic list of atom pairs); (b) bonded terms – bond stretching + angles + dihedrals (fixed list of atoms); (c) restraint terms – position/angle/distance/orientation/dihedral restraints
2. **Verlet cut-off scheme**: The potential is shifted by a constant so that it is zero at the cut-off, and the potential is then the exact integral of the force. In the group scheme this equality holds only if the potential is zero at the cut-off
3. **Switch function vs shift function**: A switch multiplies by a function and a shift adds a function; there is no fundamental difference. Switching the potential can lead to artificially large forces, so it is not recommended for Coulomb; it is acceptable for LJ
4. **Origin of charge groups**: Charge groups were introduced to reduce Coulomb cut-off artifacts, by reducing the effect from the charge-charge level to the dipole-dipole level. They are no longer needed with PME, but are kept for performance optimization
5. **PME parameters**: fourierspacing=0.12nm, pme-order=4 → electrostatic energies accurate to about 5×10⁻³. The energy error is usually smaller than the LJ error, so the spacing can be increased slightly

**Key formulas**:
- LJ force: F_i(r_ij) = −(12C^(12)/r^13 − 6C^(6)/r^7)·r_ij/r_ij
- Reaction-field constants: k_rf = r_c⁻³·(ε_rf−ε_r)/(2ε_rf+ε_r), c_rf = r_c⁻¹·3ε_rf/(2ε_rf+ε_r)
- Switched force: F_s(r) = α/r^(α+1) + A(r−r₁)² + B(r−r₁)³
- Switched potential: V_s(r) = 1/r^α − (A/3)(r−r₁)³ − (B/4)(r−r₁)⁴ − C
- Ewald short-range: V(r)=f·erfc(βr_ij)/r_ij·q_i·q_j
- Generalized RF constant: k_rf = r_c⁻³·[(ε_rf−ε_r)(1+κr_c)+½ε_rf(κr_c)²]/[(2ε_rf+ε_r)(1+κr_c)+ε_rf(κr_c)²]

Sources: GROMACS 2019.6 manual, §5.5.1
