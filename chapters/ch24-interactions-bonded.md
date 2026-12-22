# Chapter 24: Bonded Interactions

## Core Idea
Bonded interactions are defined by the molecular topology and include bond stretching, angle bending, proper/improper dihedrals, and restraints. GROMACS supports multiple functional forms for each, matching different force field conventions.

## Bond Stretching
| Form | Potential | Used by |
|---|---|---|
| Harmonic | ½k_b(b − b₀)² | Most force fields |
| Fourth power | ¼k_b(b² − b₀²)² | GROMOS-96 |
| Morse | D_e[1 − exp(−β(b − b₀))]² | Special cases |
| Cubic | k_b(b − b₀)² + k_b·k_cub(b − b₀)³ | Flexible SPC water (Ferguson) |
| FENE | −½k_b·b₀²·ln[1−(b/b₀)²] | Polymers |
| Restrained | Harmonic with flat bottom | Distance restraints (`[ bonds ]` type 10) |

## Angle Bending
| Form | Potential | Used by |
|---|---|---|
| Harmonic | ½k_θ(θ − θ₀)² | AMBER, CHARMM, OPLS |
| GROMOS-96 | ½k_θ(cos θ − cos θ₀)² | GROMOS |
| Cosine-based | ½k_θ(cos θ − cos θ₀)² | GROMOS variant |
| Urey-Bradley | Harmonic + 1-3 distance term | CHARMM |
| Linear | ½k_lin(x_j − x_j⁰)², x_j⁰ = a·x_i + (1−a)·x_k | Linear molecules (nitriles, CO₂) |
| Restricted | ½k_θ(cos θ − cos θ₀)²/sin²θ | Coarse-grained |

## Dihedrals

### Proper Dihedrals (4-atom torsion)
| Type | Form | Used by |
|---|---|---|
| Periodic | k_φ[1 + cos(nφ − φ_s)] | AMBER, CHARMM, GROMOS |
| Ryckaert-Bellemans | Σ_n C_n·cosⁿ(ψ) with ψ = φ − 180° | OPLS, alkanes |
| Fourier | ½[F₁(1+cos φ) + F₂(1−cos 2φ) + F₃(1+cos 3φ) + F₄(1−cos 4φ)] | OPLS |
| CMAP | Grid-based cross-term for φ/ψ backbone | CHARMM, AMBER19SB |
| Multiple periodic | Sum of periodic terms | AMBER, CHARMM (function 9) |

### Improper Dihedrals (out-of-plane)
| Type | Purpose |
|---|---|
| Harmonic | Maintain planar groups (rings) or chirality |
| Periodic | Maintain planar groups (AMBER, OPLS) |

## 1-4 Interactions
- Non-bonded interactions between atoms separated by 3 bonds
- Scaled: `fudgeLJ` (default 1.0), `fudgeQQ` (default 1.0)
- Listed in `[pairs]` section of topology

## Restraints

### Position Restraints
- Harmonic potential: ½k_pr(r − R_ref)²
- Used during equilibration to keep solute near starting position
- `-DPOSRES` define activates them

### Distance Restraints
- Time-averaged or instantaneous
- Upper/lower bounds: flat-bottom harmonic well
- NMR-derived restraints

### Angle Restraints
- Proper-dihedral-like potential on the angle between two atom pairs, or between one pair and the z-axis
- Used with NMR data

### Orientation Restraints
- Restrain orientation of vectors relative to reference
- NMR order parameter restraints (RDC)

### Dihedral Restraints
- Restrain dihedral angles to target values
- Used with NMR J-coupling data

## Key Takeaways
1. Harmonic bonds/angles are the default for most force fields
2. Ryckaert-Bellemans dihedrals are used by OPLS and for alkanes
3. CMAP corrections for backbone φ/ψ are used by CHARMM and AMBER19SB
4. Position restraints are essential during equilibration
5. 1-4 interactions are scaled separately from other non-bonded

## Connects To
- **Ch 23**: Non-bonded interactions
- **Ch 25**: Virtual sites and restraints implementation
- **Ch 26**: Topology file format

## Terminology

| Term | Notes |
|------|-------|
| Bonded interactions | Based on a fixed list of atoms: bond stretching (2-body) + angles (3-body) + dihedrals (4-body) |
| Bond stretching | Harmonic/anharmonic potential between covalently bonded atoms i-j |
| Harmonic bond | V=½k^b(r_ij−b_ij)², used by most force fields |
| GROMOS-96 quartic bond | V=¼k^b(r²−b²)², no square root needed, high efficiency |
| Morse potential | V=D[1−exp(−β(r−b))]², asymmetric potential well, zero force at infinite distance |
| Cubic bond | V=k^b(r−b)²+k^b·k^cub(r−b)³, Ferguson flexible water |
| FENE potential | V=−½k^b·b²·ln(1−r²/b²), coarse-grained polymers, short distance → harmonic |
| Angle bending | Harmonic/cosine potential on a triplet of atoms i-j-k |
| Harmonic angle | V=½k^θ(θ−θ₀)², units kJ/mol/rad², topology input in degrees |
| GROMOS cosine angle (GROMOS-96 angle potential) | V=½k^θ(cosθ−cosθ₀)², force constant k^θ·sin²(θ₀)=k^(θ,harm) |
| Restricted bending (ReB) | V=½k·(cosθ−cosθ₀)²/sin²θ, prevents θ→180° |
| Urey-Bradley | V=½k^θ(θ−θ₀)²+½k^UB(r_ik−r⁰_ik)², characteristic of CHARMM |
| Bond-bond cross-term | V=k_rr'·(\|r_i−r_j\|−r₁e)·(\|r_k−r_j\|−r₂e) |
| Bond-angle cross-term | V=k_rθ·(\|r_i−r_k\|−r₃e)·(\|r_i−r_j\|−r₁e+\|r_k−r_j\|−r₂e) |
| Quartic angle | V=Σ_{n=0}⁴ C_n(θ−θ₀)^n |
| Proper dihedral | Torsion of four atoms i-j-k-l, 0°=cis |
| Periodic dihedral | V=k_φ[1+cos(nφ−φ_s)], AMBER/CHARMM/GROMOS |
| RB (Ryckaert-Bellemans) dihedral | V=Σ_{n=0}⁵ C_n·cos^n(ψ), ψ=φ−180°, OPLS and alkanes |
| Fourier dihedral | V=½[C₁(1+cosφ)+C₂(1−cos2φ)+C₃(1+cos3φ)+C₄(1−cos4φ)] |
| OPLS to RB conversion | C₀=F₂+½(F₁+F₃), C₁=½(−F₁+3F₃), C₂=−F₂+4F₄, etc. |
| Improper dihedral | Maintains planar groups (aromatic rings) or chirality |
| Restricted torsion (ReT) | V=½k·(cosφ−cosφ₀)²/sin²φ, prevents the dihedral from crossing between intervals |
| Combined Bending-Torsion (CBT) | V=k_φ·sin³θ_{i−1}·sin³θ_i·Σ a_n·cos^n φ_i, coarse-grained |
| CMAP correction | CHARMM-specific, grid-based φ/ψ dihedral cross-term |
| Tabulated bonded | Tabulated bonded interactions: cubic spline interpolation, custom tables possible for bonds/angles/dihedrals |
| Exclusions | First/second neighbors are excluded from the LJ list |
| 1-4 interactions | Third neighbors, separate list, parameters can be scaled |
| Position restraints | V=½k_pr\|r_i−R_i\|², the three components can be controlled separately |
| Flat-bottom position restraints | V=½k_fb[d_g(r_i;R_i)−r_fb]²·H[d_g−r_fb] |
| Sphere/Cylinder/Layer restraints | Three geometries of the flat-bottomed potential, can be inverted (negative r_fb) |
| Angle restraints | V=k_ar(1−cos(n(θ−θ₀))), angle between two pairs of atoms or with the z-axis |
| Dihedral restraints | V=½k_dihr(φ'−Δφ)², penalty potential with a flat-bottomed region |
| Distance restraints | Potential with multiple bounds, used for NMR structure refinement |
| Time-averaged distance restraints | ¯r_ij=⟨r_ij⁻³⟩^(−1/3), exponential running average with decay time τ |
| Multi-pair averaging | r_N(t)=[Σ_n ¯r_n(t)^(−6)]^(−1/6), used for NMR NOE signals |
| Ensemble-averaged distance restraints | Bounds reduced to r₁·M^(−1/6), where M is the number of molecules |
| Orientation restraints | δ_i=⅔tr(SD_i), NMR residual dipolar couplings/chemical shift anisotropy |

**Key concepts**:
1. **Choice of bond stretching potential**: harmonic (most force fields), GROMOS fourth power (efficient but anharmonic), Morse (asymmetric potential well), cubic (Ferguson flexible water), FENE (polymers). Harmonic limit of Morse: exp(−βx)≈1−βx → V≈½k(r−b)²
2. **RB vs periodic dihedrals**: RB uses cosⁿ(ψ), ψ=φ−180°; periodic uses cos(nφ−φ_s). OPLS peptides keep the 1-4 interactions and use RB; RB for alkanes requires that the 1-4 interactions are excluded
3. **Restricted bending potential (ReB)**: The denominator contains sin²θ, which prevents θ→180°. The equilibrium angle θ₀ must not be too close to 0° or 180° (a difference of at least 10° is recommended). Can be combined with standard bending potentials
4. **CBT potential**: Contains the pre-factors sin³θ_{i−1}·sin³θ_i, so the torsion potential cancels automatically when a bending angle → 180°. Can only be symmetric around 0° (an asymmetric distribution requires another potential)
5. **NMR distance restraints**: r⁻³ running averaging prevents excessive rigidity; r⁻⁶ summation over multiple pairs (physical basis); conservative vs equal force distribution; ensemble averaging lowers the bounds by M^(−1/6); the mixed approach prevents protons from being pulled too close together

**Key formulas**:
- Harmonic bond: V_b=½k^b(r−b)², F=k^b(r−b)·r_ij/r_ij
- GROMOS fourth power: V=¼k^b(r²−b²)², F=k^b(r²−b²)·r_ij
- Morse: V=D[1−exp(−β(r−b))]², F=2Dβ·exp(−β(r−b))·[1−exp(−β(r−b))]·r_ij/r_ij
- FENE: V=−½k·b²·ln(1−r²/b²), F=−k·(1−r²/b²)^(−1)·r
- Cosine angle potential: V=½k^θ(cosθ−cosθ₀)², k^(θ,harm)=k^θ·sin²(θ₀)
- Periodic dihedral: V=k_φ[1+cos(nφ−φ_s)]
- RB dihedral: V=Σ_{n=0}⁵ C_n·cos^n(ψ), ψ=φ−180°
- Position restraint: V_pr=½k_pr|r_i−R_i|², F=−k_pr(r_i−R_i)

Sources: GROMACS 2019.6 manual, §5.5.2-5.5.3
