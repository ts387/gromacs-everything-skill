# Chapter 21: Algorithms — Free Energy & Enhanced Sampling

## Core Idea
GROMACS supports multiple free energy methods: thermodynamic integration (TI), free energy perturbation (FEP), Bennett's acceptance ratio (BAR), and replica exchange. Energy minimization uses steepest descent (initial) and conjugate gradient or L-BFGS (refinement).

## Energy Minimization

| Method | Algorithm | Parallel | Use |
|---|---|---|---|
| Steepest descent | Gradient-based, robust | Yes | Initial relaxation |
| Conjugate gradient | Polak-Ribiere CG | Yes | Refinement near minimum |
| L-BFGS | Quasi-Newton | No (yet) | Fastest convergence |

- `emtol = 10.0 kJ/mol/nm` — stop when max force < tolerance
- `emstep = 0.01 nm` — initial step size
- CG + steep hybrid: `nstcgsteep = 1000` (do steep every 1000 CG steps)

## Free Energy Calculations

### Thermodynamic Integration (TI)
- ΔG = ∫₀¹ ⟨∂H/∂λ⟩_λ dλ
- Lambda: coupling parameter (0=initial, 1=final state)
- Soft-core potentials prevent endpoint singularities
- `sc-alpha = 0.5`, `sc-power = 1`, `sc-sigma = 0.3`

### Free Energy Perturbation (FEP)
- ΔG = −k_B T ln⟨exp(−ΔH/k_B T)⟩
- Forward and reverse estimates bracket the true value
- BAR combines both for optimal estimate

### Bennett's Acceptance Ratio (BAR)
- Optimal combination of forward and reverse FEP
- `gmx bar -f dhdl1.xvg dhdl2.xvg ... -temp 300` (use `-g ener1.edr ener2.edr ...` instead if `separate-dhdl-file = no`)

### Alchemical Free Energy Workflow
1. Set `free-energy = yes` in .mdp
2. Define `couple-moltype` (which molecule decouples)
3. Set `couple-lambda0 = vdw-q`, `couple-lambda1 = none`
4. Define lambda schedule: `init-lambda-state` with `coul-lambdas`, `vdw-lambdas` etc.
5. Run 20+ lambda windows in parallel with `-multidir`
6. Analyze with `gmx bar`

## Enhanced Sampling

### Replica Exchange
- Multiple replicas at different temperatures/hamiltonians
- Exchanges attempted every `n` steps, set with `gmx mdrun -replex n`
- Temperature: enhances sampling of high-barrier regions
- Hamiltonian: exchanges lambda values for alchemical transitions

### Essential Dynamics
- PCA-based sampling along collective eigenvectors
- Amplifies motions along essential subspace

### Expanded Ensemble
- Single simulation samples multiple states (lambda, temperature)
- State weights updated with `lmc-stats`, e.g. `wang-landau`
- Checkpoint issue: known problem in 2026.2

## Normal Mode Analysis
- Requires double precision compilation
- `integrator = nm` in .mdp
- Computes eigenvalues/eigenvectors of Hessian matrix
- Use for: vibrational analysis, entropy estimation, flexibility assessment

## Key Takeaways
1. Steepest descent → CG/L-BFGS: two-stage EM strategy
2. Soft-core potentials are essential for alchemical free energy
3. BAR/MBAR gives optimal free energy estimates
4. 20+ lambda windows typically needed for converged ΔG
5. Replica exchange helps overcome high energy barriers

## Connects To
- **Ch 25**: Soft-core potential details
- **Ch 28**: Pull code free energy methods
- **Ch 29**: AWH adaptive biasing
- **Ch 39**: Advanced free energy MDP parameters

## Terminology

| Term | Notes |
|------|-------|
| Free energy calculation | Slow growth, thermodynamic integration (TI), Bennett acceptance ratio (BAR) |
| Thermodynamic cycle | ΔG₁−ΔG₂=ΔG₃−ΔG₄, for the indirect calculation of a ΔG that cannot be measured directly |
| Coupling parameter λ | λ=0→state A, λ=1→state B |
| Lambda vector | Since 4.6, the Coulomb/vdW/bonded/restraint components can be controlled independently |
| Slow growth method | λ goes slowly from 0→1; the path must be reversible (ideally infinitely slow) |
| Thermodynamic Integration (TI) | ΔG=∫₀¹⟨∂H/∂λ⟩dλ, evaluated accurately at discrete λ points |
| BAR (Bennett's Acceptance Ratio) | Optimally combines the forward and reverse FEP results |
| MBAR (Multistate BAR) | Calculates ΔG for multiple λ states simultaneously, superior to BAR |
| Helmholtz free energy A | A=−k_B T·lnQ, NVT ensemble |
| Gibbs free energy G | G=−k_B T·lnΔ, G=A+pV, NPT ensemble |
| Partition function (Q, Δ) | Integral over phase space; cannot be calculated directly from an MD simulation |
| NVT→NPT correction | G^B(p)−G^A(p)=A^B(V)−A^A(V)−∫_p^{p^B}[V^B(p')−V]dp' |
| Kinetic mass contribution | −(3/2)k_B T·ln(m^B/m^A), applies only without constraints |
| Replica Exchange MD (REMD) | Multiple replicas at different temperatures/Hamiltonians periodically exchange configurations |
| Temperature REMD | Exchange probability P=min(1, exp[(1/k_B T₁−1/k_B T₂)(U₁−U₂)]) |
| Hamiltonian REMD | Exchange between different λ values, defined by the free energy pathway |
| NPT (isothermal-isobaric) REMD | The exchange probability includes a volume term: (P₁/k_B T₁−P₂/k_B T₂)(V₁−V₂) |
| Gibbs sampling REMD | Allows swaps between replicas that are not neighbors, all possible pairs are tested |
| Essential dynamics sampling | Constrained/enhanced sampling along PCA collective modes |
| Ensemble average of ∂H/∂λ (free energy derivative) | ⟨∂H/∂λ⟩_{NVT;λ} = dA/dλ, ⟨∂H/∂λ⟩_{NpT;λ} = dG/dλ |

**Key concepts**:
1. **Limitations of the slow growth method**: Equality of the forward and backward growth results is a necessary but not sufficient condition: "equality of forward and backward growth results does not guarantee correctness of the results". In practice an infinitely slow change is needed, which is not practical
2. **TI method**: Set delta_lambda=0 and perform equilibration+sampling at a fixed λ value each time, determine the error estimate for dG/dλ from the fluctuation of ∂H/∂λ, then integrate numerically to obtain the total ΔG
3. **REMD temperature selection**: c≈1 for harmonic potentials, c≈2 for protein/water. The acceptance probability is P≈exp(−ε²·c·N_df/2); for a desired P≈0.135, ε≈2/√(c·N_df). With all bonds constrained N_df≈2N_atoms, so ε≈1/√N_atoms
4. **REMD exchange strategy**: Odd replica pairs (0-1, 2-3) are exchanged on odd attempts and even replica pairs (1-2) on even attempts, which avoids the problem of exchange dependencies

**Key formulas**:
- Thermodynamic integration: ΔG^{A→B}=∫₀¹ ⟨∂H/∂λ⟩_{NpT;λ} dλ
- Free energy and partition function: A=−k_B T·lnQ, G=−k_B T·lnΔ, G=A+pV
- Derivative as an ensemble average: dA/dλ=⟨∂H/∂λ⟩_{NVT;λ}, dG/dλ=⟨∂H/∂λ⟩_{NpT;λ}
- REMD acceptance probability: P=min(1, exp[(1/k_B T₁−1/k_B T₂)(U₁−U₂)])
- NPT REMD: P=min(1, exp[(U₁−U₂)(1/k_B T₁−1/k_B T₂)+(P₁/k_B T₁−P₂/k_B T₂)(V₁−V₂)])

Sources: GROMACS 2019.6 manual, §5.4.11-5.4.14

## Practical Workflows (Lemkul Tutorials)

### vdW Decoupling: Methane in Water
The simplest alchemical FE calculation — turn off only LJ interactions (charges already zero). Based on Shirts et al. (2003) reference data.

**Directory structure per lambda window:**
```
Lambda_0/{EM,NVT,NPT,Production_MD}
Lambda_1/{EM,NVT,NPT,Production_MD}
...
Lambda_20/{EM,NVT,NPT,Production_MD}
```

**Key .mdp settings:**
```ini
free-energy          = yes
couple-moltype       = Methane       ; must match [ moleculetype ] name
couple-lambda0       = vdw
couple-lambda1       = none
couple-intramol      = no
sc-alpha             = 0.5
sc-power             = 1
sc-sigma             = 0.3
nstdhdl              = 10
init-lambda-state    = 0             ; 0 to 20, one value per window
; 21 windows, Δλ=0.05
vdw-lambdas          = 0.00 0.05 0.10 0.15 0.20 0.25 0.30 0.35 0.40 0.45 0.50 0.55 0.60 0.65 0.70 0.75 0.80 0.85 0.90 0.95 1.00
```

**Analysis:**
```bash
gmx bar -f Lambda_*/Production_MD/md*_dhdl.xvg -o bar.xvg
# Reference: ΔG_vdW ≈ 9.0 kJ/mol (Shirts et al.)
```

### Two-Stage Hydration Free Energy: Ethanol
Computing complete ΔG_hydr requires sequential decoupling:

1. **Stage 1 — Coulomb discharge** (21 windows, Δλ=0.05):
   - `couple-lambda0 = vdw-q` (start charged)
   - `couple-lambda1 = vdw` (end with zero charge)
   - vdW stays ON throughout (prevents atomic overlap → infinite forces)

2. **Stage 2 — vdW decoupling** (21 windows, Δλ=0.05):
   - `couple-lambda0 = vdw` (start with full vdW, charges already zero)
   - `couple-lambda1 = none`

3. **Result**: ΔG_hydr = −(ΔG_coul + ΔG_vdW), because both stages remove the interactions
   - Validate against experiment (ethanol ΔG_hydr ≈ −20 kJ/mol with OPLS)

**Critical rule — always discharge BEFORE decoupling vdW:**
If vdW is removed first, oppositely charged atoms approach at zero distance → singularities in the Coulomb potential → simulation blow-up.

**Efficiency tip — restart from previous window:**
```bash
# Each lambda i starts from lambda i-1's equilibrated output
coorfile=$prevlambda/Production_MD/md$prevlambda.gro
```
This uses the final configuration of λ_i as starting point for λ_{i+1}, accelerating equilibration.
