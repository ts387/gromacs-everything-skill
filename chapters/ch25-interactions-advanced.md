# Chapter 25: Advanced Interactions

## Core Idea
Advanced interaction features include soft-core potentials for free energy, virtual interaction sites for larger timesteps, LJ-PME for long-range dispersion, and force field organization. Soft-core prevents endpoint singularities in alchemical transformations; virtual sites enable 5 fs timesteps.

## Soft-Core Potentials
Prevent singularities when atoms appear/disappear in alchemical free energy calculations:

V_sc(r) = (1−λ)·V_A(r_A) + λ·V_B(r_B)

with modified distance: r_A = (α·σ_A⁶·λ^p + r⁶)^(1/6)

- **sc-alpha = 0.5**: Soft-core α parameter
- **sc-power = 1**: Soft-core power p
- **sc-sigma = 0.3 nm**: Soft-core σ (or read from atom types)
- **sc-coul = no**: Apply soft-core to Coulomb (usually not needed)

### Lambda Dynamics
- Lambda treated as dynamical variable
- Expanded ensemble or Wang-Landau for lambda sampling

## Virtual Interaction Sites
Massless sites constructed from real atom positions:

| Type | Construction | Use |
|---|---|---|
| 2 | Linear combination of 2 atoms | Sites on the line through both atoms |
| 3 | Linear combination of 3 atoms | CH₃ groups, water |
| 3fd | Fixed distance from 3 atoms | Aromatic H |
| 3fad | Fixed angle + distance | Planar -NH₂ H |
| 3out | Out-of-plane from 3 atoms | Out-of-plane H, TIP5P lone pairs |
| 4fdn | Fixed distance from 4 atoms | H on tetrahedral CH |
| N | Linear from N atoms | General |

- Enable 5 fs timestep with `constraints=all-bonds`
- Eliminate bond-angle vibrations of hydrogen atoms
- Required for TIP4P and TIP5P water models

## Long-Range Electrostatics

### PME Detail
1. Real-space sum: short-range Coulomb + correction
2. Reciprocal sum: charge grid → FFT → potential → gradient → forces
3. Self-energy correction
4. Optional surface dipole correction (`epsilon-surface`), not for systems with free mobile charges

### Ewald Sum
- Direct: erfc(βr)/r
- Reciprocal: exp(−k²/4β²)/k²
- Optimal β balances direct/reciprocal cost

### LJ-PME
- Mesh-based long-range dispersion
- Analogous to PME for LJ interactions
- `vdwtype = PME` enables LJ-PME
- Better than simple cutoff + dispersion correction

## Force Field Organization
GROMACS force fields in `share/gromacs/top/`:
```
amber99sb-ildn.ff/
├── forcefield.itp       # [defaults], combination rule, #include of ffnonbonded.itp and ffbonded.itp
├── forcefield.doc       # Documentation
├── atomtypes.atp        # Atom type definitions
├── ffnonbonded.itp      # Non-bonded parameters
├── ffbonded.itp         # Bonded parameters
├── aminoacids.rtp       # Standard amino acids
├── aminoacids.c.tdb     # C-terminal patches
├── aminoacids.n.tdb     # N-terminal patches
├── ions.itp             # Ion parameters
├── spc.itp / tip3p.itp  # Water model
└── *.hdb                # Hydrogen database
```

## Key Takeaways
1. Soft-core is essential for alchemical free energy — prevents λ=0,1 singularities
2. Virtual sites enable 5 fs timesteps by eliminating bond-angle vibrations of hydrogen atoms
3. LJ-PME provides better long-range dispersion than cutoff + correction
4. Force fields are self-contained .ff directories
5. sc-alpha=0.5, sc-power=1, sc-sigma=0.3 are standard soft-core values

## Connects To
- **Ch 21**: Free energy calculations
- **Ch 23**: Non-bonded interactions
- **Ch 26**: Topology structure
- **Ch 30**: QM/MM, NNP

## Terminology

| Term | Notes |
|------|-------|
| Polarization | Shell (Drude) particle attached to an atom/virtual site |
| Simple polarization | Harmonic potential with equilibrium distance 0, k_cs = q_s²/α |
| Polarizability α | Topology input, GROMACS units nm³ (1 Å³=0.001 nm³) |
| Over-polarization | Anharmonic polarization correction: fourth-order term k_hyp(r_cs−δ)⁴ |
| Thole polarization | Screening of the interactions between shell particles, V_thole=(q_i·q_j/r)[1−(1+¯r/2)e^(−¯r)] |
| Thole magic number a | Usually 2.6, dimensionless parameter |
| Free energy interactions | (Non-)linear interpolation from A→B with λ |
| Lambda vector | Since 4.6, independent control of the λ transitions of the Coulomb/LJ/bonded/restraint components |
| Harmonic bond λ interpolation | V=½[(1−λ)k^A+λk^B][b−(1−λ)b₀^A−λb₀^B]² |
| Dihedral λ interpolation | V=[(1−λ)k^A+λk^B](1+cos[nφ−(1−λ)φ_s^A−λφ_s^B]) |
| Coulomb λ interpolation | V_c=(f/ε_r·r)[(1−λ)q_i^A·q_j^A+λq_i^B·q_j^B] |
| LJ λ interpolation | V_LJ=[(1−λ)C₁₂^A+λC₁₂^B]/r^12 − [(1−λ)C₆^A+λC₆^B]/r^6 |
| Kinetic λ contribution | ∂E_k/∂λ=−½v²(m^B−m^A), contributes when the masses change |
| Constraint λ contribution | ∂G/∂λ=−Σλ_k(d_k^B−d_k^A), LINCS; multiplied by a factor of 2 for SHAKE |
| Soft-core interactions | r_A=(α·σ_A⁶·λ^p+r⁶)^(1/6), r_B=(α·σ_B⁶·(1−λ)^p+r⁶)^(1/6) |
| Standard soft-core (6-exp) | sc-alpha≈0.5, sc-power=1 or 2, p=1 gives a smoother ∂H/∂λ |
| New soft-core 1-1-48 protocol | Exponent 48 replaces 6, sc-alpha=0.001-0.003, lower statistical variance |
| Virtual interaction sites | Formerly called "dummy atoms", massless |
| Constructing atoms (parents) | Real atoms that determine the position of the virtual site |
| Force redistribution | F_i'=F_i^(direct)+(∂r_s/∂r_i)ᵀ·F_s, tensor form |
| 2-atom linear (type 2) | r_s=w_i·r_i+w_j·r_j, w_i=1−a, w_j=a |
| 3-atom linear (type 3) | r_s=w_i·r_i+w_j·r_j+w_k·r_k, w_i=1−a−b |
| 3fd (fixed dist in-plane) | r_s=r_i+b·(r_ij+a·r_jk)/\|r_ij+a·r_jk\| |
| 3fad (fixed angle+dist) | r_s=r_i+dcosθ·r_ij/\|r_ij\|+dsinθ·r_⊥/\|r_⊥\| |
| 3out (out-of-plane) | r_s=r_i+a·r_ij+b·r_ik+c·(r_ij×r_ik) |
| 4fdn (new 4-atom fixed dist) | The topology type value is 2, replaces the unstable old 4fd (type=1) |
| N-atom linear (geometric/COM/COW) | w_i=a_i/(Σa_j), three choices of weights |
| Virial correction | With virtual sites, the forces must be redistributed **before** the virial is computed |
| Ewald summation | Direct space (erfc) + reciprocal space (exp) + self-energy correction |
| Ewald β | Determines the division between direct/reciprocal space, balancing the computational cost of the two |
| Direct space sum | V_dir=f/2·Σ q_i·q_j·erfc(βr)/r |
| Reciprocal space sum | V_rec=f/(2πV)·Σ q_i·q_j·Σ exp(−(πm/β)²+2πi·m·r_ij)/m² |
| Self-energy correction | V₀=−(fβ/√π)·Σ q_i² |
| Long-range dispersion correction | Assumes g(r)=1 for r>r_c, analytical integration |
| Energy LR correction | V_lr=−⅔πNρ·C₆·r_c⁻³ (plain cut-off) |
| Pressure LR correction | P_lr=−(4/3)π⟨C₆⟩·ρ²·r_c⁻³, SPC water ~−280 bar |
| ⟨C₆⟩ average | Average dispersion constant: ⟨C₆⟩=2/[N(N−1)]·Σ_i Σ_{j>i} C₆(i,j) |
| LJ-PME (Lennard-Jones PME) | Grid-based long-range dispersion, similar to PME but with 7 FFTs (optimization needed for L-B rules) |
| Geometric combination approximation | LJ-PME uses the geometric combination ≈ L-B combination, error <0.5% but significantly faster |
| LJ direct space correction | V_dir=C₆^dir·r^(−6)−C₆^recip[1−g(βr)]·r^(−6) |
| Force field | Potential functions (set of equations) + parameters (multiple parameter sets for the same kind of functions) |
| Charge group | Keeps the net charge at zero, no longer needed with PME but retained |

**Key concepts**:
1. **Soft-core principle**: Prevents the singularities caused by distance→0 when particles disappear/appear at λ=0/1. Standard formula r_A=(α·σ_A⁶·λ^p+r⁶)^(1/6), p=1 gives a smoother ∂H/∂λ than p=2. The new 1-1-48 protocol uses exponent 48 in place of 6, with α of 0.001-0.003
2. **Virtual site construction**: Six types, classified by the number of constructing atoms. Linear combinations are the simplest (the forces are distributed with the same weights). 3fd/3fad/3out require a more complex force distribution. dt=5 fs is achievable with virtual sites
3. **Ewald→PME**: The reciprocal space part of Ewald is O(N²) or O(N^(3/2)); PME reduces it to O(N·logN) with 3D FFT. PME defaults: pme-order=4 (cubic), fourierspacing=0.12nm, ewald-rtol=1e-5
4. **Importance of the dispersion correction**: The energy correction is usually small but is important in free energy calculations. The pressure correction is very large, about −280 bar (SPC water, r_c=0.9nm), and must not be neglected in any NPT simulation
5. **LJ-PME**: Approximates the Lorentz-Berthelot rules with the geometric combination (reciprocal space part only), with an error of <0.5% of the total dispersion energy but a significant performance improvement. The reciprocal combination rule is set by lj-pme-comb-rule

**Key formulas**:
- Simple polarization: k_cs = q_s²/α
- Thole screening: V_thole = (q_i·q_j/r)·[1−(1+¯r/2)e^(−¯r)], ¯r = a·r_ij/(α_i·α_j)^(1/6)
- Soft-core r_A: r_A = (α·σ_A⁶·λ^p + r⁶)^(1/6)
- Soft-core force: F_sc = (1−λ)·F^A(r_A)·(r/r_A)⁵ + λ·F^B(r_B)·(r/r_B)⁵
- Ewald: V=V_dir+V_rec+V₀, V_dir=f/2·Σq_i·q_j·erfc(βr)/r
- Energy LR correction (plain cut-off): V_lr = −⅔πNρ·C₆·r_c⁻³
- Pressure LR correction: P_lr = −(4/3)π⟨C₆⟩·ρ²·r_c⁻³
- Virtual site force distribution: F_i' = F_i^(direct) + (∂r_s/∂r_i)ᵀ·F_s
- Virtual site linear combination: r_s = Σ_i w_i·r_i, F_i = w_i·F_s

Sources: GROMACS 2019.6 manual, §5.5.4-5.5.9

## Practical Virtual Site Construction (Lemkul Tutorial)

Manual construction of a linear triatomic molecule (CO₂) with virtual sites. CC-BY 4.0.

### Concept
Replace C and both O atoms with massless virtual sites (νC, νO) constructed from two mass centers M1 and M2, which one constraint keeps at a fixed distance. This removes the C=O bond vibration (the fastest degree of freedom), enabling dt = 5 fs.

### Mass Redistribution
| Atom | Original mass | Mass with vsites |
|---|---|---|
| νC (virtual) | 12.011 | **0.000** (M1 and M2 get 22.0045 each, half of 12.011 + 15.999 + 15.999 = 44.009) |
| νO1 (virtual) | 15.999 | **0.000** |
| νO2 (virtual) | 15.999 | **0.000** |

### Topology Format
```
[ moleculetype ]
; Name  nrexcl
CO2     3

[ atoms ]
; nr  type   resnr  residue  atom  cgnr  charge    mass
  1   MNH3   1      CO2      M1    1     0.00      22.0045 ; mass center, type without LJ
  2   MNH3   1      CO2      M2    1     0.00      22.0045 ; mass center, type without LJ
  3   C      1      CO2      vC    1     0.70       0.000   ; ν-site
  4   O      1      CO2     vO1    1    -0.35       0.000   ; ν-site
  5   O      1      CO2     vO2    1    -0.35       0.000   ; ν-site

[ virtual_sites2 ]
; Site  from   funct  a
   3    1  2   1      0.5       ; C, midpoint
   4    1  2   1     -0.0864    ; O, 0.116 nm from C
   5    1  2   1      1.0864    ; O, 0.116 nm from C

[ constraints ]
; ai  aj  funct  b0
   1   2   1      0.1978      ; M1-M2, same moment of inertia as CO2

[ exclusions ]
1  2  3  4  5
2  3  4  5
3  4  5
4  5
```
- `[ virtual_sites2 ]` function type 1 = linear construction: r_ν = (1−a)·r_parent1 + a·r_parent2
- Use `constraints = all-bonds` in .mdp, dt = 5 fs

### HMR vs Virtual Sites
| Approach | Max dt | Constraints | Setup effort |
|---|---|---|---|
| Standard | 2 fs | `h-bonds` | None |
| HMR | 4 fs | `h-bonds` | Low (MDP flag) |
| Virtual sites | 5 fs | `all-bonds` | High for a manual topology; `pdb2gmx -vsite hydrogens` automates proteins |

HMR is the pragmatic choice for most users; virtual sites give maximum performance.

### Key Rules
- Virtual sites **cannot be constrained** — they have no mass to apply forces to
- Position restraints go on **parent atoms**, never on virtual sites
- The coordinate file **must list virtual site atoms** in the same order as topology
- ν/ν prefix in atom names is a visual convention, not a format requirement
