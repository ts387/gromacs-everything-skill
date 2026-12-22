# Chapter 29: Special Topics — AWH & Enhanced Sampling

## Core Idea
Accelerated Weight Histogram (AWH) is an adaptive biasing method that automatically computes the free energy along user-defined reaction coordinates. It requires no post-processing and converges faster than umbrella sampling for 1-3 CVs. Additional special methods include enforced rotation, electric fields, and computational electrophysiology.

## Adaptive Biasing with AWH

### How AWH Works
1. Define reaction coordinates (1-3 CVs)
2. AWH builds a bias potential that flattens the free energy landscape
3. Bias is updated adaptively using the weight histogram
4. Free energy = converged bias potential (inverted)
5. No post-processing needed — PMF comes directly from simulation

### AWH Setup (.mdp)
```ini
awh                     = yes
awh-nstout              = 100000
awh-nstsample           = 10
awh-nbias               = 1
awh1-ndim               = 1
awh1-dim1-coord-provider = pull        ; needs pull-coord1-type = external-potential and pull-coord1-potential-provider = awh
awh1-dim1-coord-index   = 1
awh1-dim1-start         = 0.0
awh1-dim1-end           = 3.0
awh1-dim1-force-constant = 10000        ; kJ/mol/nm^2, must be > 0
awh1-dim1-cover-diameter = 0.2
awh1-dim1-diffusion     = 1e-5
awh1-share-group        = 0
awh1-target             = constant
awh1-error-init         = 10.0
awh1-growth             = exp-linear
awh1-equilibrate-histogram = no
```

### AWH Key Parameters
| Parameter | Purpose |
|---|---|
| `awh1-dim1-cover-diameter` | Diameter one simulation must sample around a point before it counts as covered |
| `awh1-dim1-diffusion` | Estimated diffusion constant (controls update rate) |
| `awh1-error-init` | Initial bias uncertainty (kJ/mol) |
| `awh1-growth` | Bias growth strategy |
| `awh1-share-group` | Share bias across multiple walkers |
| `awh1-target` | Target distribution shape |

### AWH vs Umbrella Sampling
| Feature | AWH | Umbrella |
|---|---|---|
| Windows needed | 1 simulation | 20-40 |
| Post-processing | None (built-in) | WHAM/gmx wham |
| CVs | 1-3 | Typically 1-2 |
| Convergence | Adaptive, automatic | Manual inspection |
| Parallel efficiency | Multiple walkers | Independent windows |

## Enforced Rotation
- Apply torque to rotate groups at constant angular velocity
- Useful for: ATP synthase, motor proteins, viscosity from rotation
- `rotation = yes` in .mdp

## Electric Fields
- Apply external electric field: `electric-field-x`, `electric-field-y`, `electric-field-z` (V/nm)
- Pulsed/oscillating: `electric-field-x = E0 omega t0 sigma`
- Used for: ion transport, electroporation, dielectric response

## Computational Electrophysiology (CompEL)
- Double-membrane setup with ion concentration imbalance
- Creates transmembrane potential
- Counts ions traversing the channel
- Computes current from ion flux

## PMF Using Free Energy Code
- Alternative to pulling: use alchemical code for PMF
- Connect two atoms by a harmonic potential or constraint whose length differs between states A and B; ∂H/∂λ gives the force
- Can be more accurate for complex transformations

## Key Takeaways
1. AWH is the easiest PMF method — 1 simulation, no post-processing
2. AWH converges adaptively — monitor bias convergence, not simulation length
3. Diffusion constant estimate is the most important AWH parameter
4. CompEL enables direct electrophysiology simulations
5. AWH shares bias across multiple walkers for faster convergence

## Connects To
- **Ch 28**: Umbrella sampling (alternative PMF method)
- **Ch 30**: Colvars and PLUMED (alternative enhanced sampling)
- **Ch 39**: Advanced AWH MDP parameters

## Terminology

| Term | Notes |
|------|-------|
| Accelerated Weight Histogram (AWH) | Adaptive biasing method that computes the PMF automatically |
| Reference coordinate λ | Coordinate on which the AWH bias acts, coupled to the reaction coordinate through a harmonic potential |
| Reaction coordinate ξ(x) | The actual physical coordinate (e.g. a distance) |
| Bias function g(λ) | Free variable that adjusts the distribution along λ |
| Target distribution ρ(λ) | Predefined sampling distribution (usually uniform) |
| Probability weight ω(λ\|x) | The central sample weight of the AWH method |
| Reference weight histogram W(λ) | Represents the "ideal" history of previous samples |
| Free energy estimate Fn(λ) | Approximate free energy after each update |
| Harmonic coupling Q(ξ,λ) | ½βk(ξ-λ)², a large k gives tight coupling |
| Force constant k | Should be larger than the curvature of the PMF landscape; take the maximum value the time step supports |
| Convolution bias potential Un(ξ) | Default way of applying the bias, the convolved bias is applied directly to ξ |
| Gibbs sampling | Alternative way of applying the bias, Monte Carlo sampling of λ |
| Initial stage | Robust heuristic growth inspired by Wang-Landau, update size decays nearly exponentially |
| Final stage | The weight histogram grows linearly at the sampling rate, the free energy converges slowly |
| Covering criterion | Covered once all points in all dimensions have been "visited" |
| Cover diameter D_cover | Covering range parameter when the bias is shared |
| Initial update size N0 | 1/N0 ~ D·ε0², slow systems need a larger N0 |
| Growth factor γ | After a covering, N is scaled by a factor γ=3 |
| Local Boltzmann target | ρ(λ)∝W(λ), similar to well-tempered metadynamics |
| Cut-off target ρ_cut(λ) | Free energy cut-off, exponentially suppresses high-energy regions with F(λ)>F_cut |
| Boltzmann scaling target | ρ∝exp(-s_β·F), s_β controls the degree of flattening |
| Friction tensor ημν(λ) | Inversely proportional to the local diffusion coefficient, peaks mark regions of slow dynamics |
| Multiple walkers sharing | Multiple simulations share a single bias potential to speed up convergence |

**Key concepts**:
- Core AWH equation: P(λ) = (1/Z)·exp(g(λ)-F(λ)); when g(λ)=lnρ(λ)+F(λ), P(λ)=ρ(λ)
- Free energy update: ΔFn = -ln[ (Wn+∑ω) / (Wn+∑ρ) ], the update size ∝1/Nn decays with sampling
- Initial stage: Nn is kept constant until a covering occurs and is then multiplied by γ=3; the exit condition is that the weight of new samples ≥ the weight of old samples
- Covering criterion: in the multidimensional case, every λ point in each dimension must satisfy ΔW(λ*)≥w_peak = Π(Δλμ/(√(2π)·σk))
- Available target distributions: uniform ρ_const / cut-off ρ_cut / Boltzmann-scaled ρ_Boltz / local Boltzmann ρ_Boltz,loc
- The PMF Φ(ξ) is computed by reweighting samples on the fly and converges at the same rate as F(λ)
- Regions with high friction tensor η(λ) need longer sampling times

Sources: GROMACS 2019.6 manual
