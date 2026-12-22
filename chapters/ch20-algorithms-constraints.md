# Chapter 20: Algorithms — Constraints & Coupling

## Core Idea
GROMACS provides multiple thermostat and barostat options for different simulation phases, plus three constraint algorithms (LINCS, SHAKE, SETTLE) for bond length constraints. The key principle: use V-rescale + Parrinello-Rahman for production, C-rescale for fast initial box relaxation.

## Temperature Coupling

### Berendsen Thermostat
- **How**: Velocities scaled by λ = [1 + Δt/τ_T (T₀/T − 1)]^½
- **When**: Fast pre-equilibration
- **Why not production**: Does NOT produce correct canonical ensemble
- **tau_t**: 0.1 ps typical

### V-rescale (Velocity Rescaling)
- **How**: Berendsen-like scaling with stochastic correction term
- **When**: Equilibration and production (NVT or NPT)
- **Why**: Produces CORRECT canonical ensemble; more robust than Nose-Hoover
- **tau_t**: 0.1 ps (equilibration), 1.0-2.0 ps (production)

### Nose-Hoover
- **How**: Extended system with thermal reservoir, oscillatory relaxation
- **When**: Production with velocity Verlet integrator
- **Why**: Correct ensemble; can oscillate with poor settings
- **nh-chain-length**: 10 (default, for velocity Verlet; `integrator=md` supports only 1), longer chain = better but more expensive

### Andersen
- **How**: Stochastic velocity reassignment at random times
- **When**: Simple thermostat, rarely used in production

### Stochastic Dynamics (SD)
- **How**: Langevin equation: m·dv/dt = F − m·γ·v + R(t)
- **When**: Implicit solvent, coarse-grained simulations
- **tau_t**: 2 ps gives friction < water internal friction

## Pressure Coupling

### Berendsen Barostat
- **How**: Coordinates and box vectors scaled toward target pressure
- **When**: Only to reproduce previous runs; use C-rescale for fast box relaxation
- **Why not production**: Does NOT produce correct NPT ensemble
- **tau_p**: 2 ps typical
- **compressibility**: 4.5e-5 bar⁻¹ (water)

### Parrinello-Rahman
- **How**: Extended system with box vectors as dynamical variables
- **When**: Production NPT
- **Why**: Correct NPT ensemble; can oscillate — ensure stable box first
- **tau_p**: 5 ps typical
- **pcoupltype**: isotropic (solution), semiisotropic (membrane), anisotropic, surface-tension

### MTTK (Martyna-Tuckerman-Tobias-Klein)
- **How**: Fully correct integration of NPT equations
- **When**: Only with `md-vv` or `md-vv-avek`, isotropic scaling and no constraints; deprecated

## Constraint Algorithms

### LINCS (LINear Constraint Solver)
- **Default**, fastest, well-parallelized
- **lincs-order**: 4 (expansion order for coupling matrix)
- **lincs-iter**: 1 (correction iterations)
- **lincs-warnangle**: 30° (warning threshold for bond rotation)

### SHAKE
- Iterative Lagrange multiplier method
- Slower than LINCS, less parallel
- Uses relative tolerance: `shake-tol = 0.0001`

### SETTLE
- Analytical solution for rigid 3-atom water molecules
- Fastest possible, auto-applied for rigid water models
- No user parameters needed

## Simulated Annealing
- Time-dependent reference temperature via annealing groups
- Multiple annealing groups with different schedules
- Use `annealing = single` or `periodic`

## Key Takeaways
1. V-rescale for thermostat, Parrinello-Rahman for barostat in production
2. Berendsen methods give the wrong ensemble; use C-rescale instead of the Berendsen barostat, also for equilibration
3. LINCS is the default and recommended constraint algorithm
4. SETTLE is automatic for rigid water — no configuration needed
5. SD integrator with tau_t=2 ps is a good Langevin thermostat

## Connects To
- **Ch 9**: MDP coupling parameters
- **Ch 19**: MD integrator details

## Terminology

| Term | Notes |
|------|-------|
| Temperature coupling / Thermostat | From the NVE→NVT ensemble, by modifying the equations of motion |
| Weak coupling | Characteristic of the Berendsen method, first-order exponential decay, does not generate a correct ensemble |
| Velocity rescaling (V-rescale) | Berendsen thermostat with an additional stochastic term, generates a correct canonical ensemble |
| Nosé-Hoover thermostat | Extended-ensemble method, introduces the heat bath variable ξ, oscillatory relaxation |
| Heat bath variable / friction parameter ξ | Additional degree of freedom in Nosé-Hoover, with p_ξ as its momentum |
| Nosé-Hoover chain | Default chain length is 10; improves ergodicity but is still not fully ergodic |
| Mass parameter Q | Q = τ_T²T₀/(4π²), determines the strength of the Nosé-Hoover coupling |
| Andersen thermostat | Periodically re-selects velocities from a Maxwell-Boltzmann distribution, slows down the kinetics |
| Barostat / Pressure bath | Berendsen, Parrinello-Rahman, MTTK |
| Isothermal compressibility β | Water: 4.6×10⁻⁵ bar⁻¹ (7.6×10⁻⁴ MD units) |
| P-R (Parrinello-Rahman) barostat | Extended system, generates the true NPT ensemble; the time constant should be 4-5 times that of weak coupling |
| Semiisotropic scaling | Isotropic in the x/y directions + independent in the z direction, used for membrane systems |
| Fully anisotropic deformation | With constraints, requires slower scaling or a smaller time step |
| Surface tension coupling | γ(t) = (L_z/n)[P_zz − (P_xx+P_yy)/2] |
| MTTK (Martyna-Tuckerman-Tobias-Klein) pressure control | NPT method exclusive to velocity Verlet; since 5.1 only for systems without constraints |
| Constraint algorithms | LINCS (default), SHAKE, SETTLE |
| SHAKE | Iterative Lagrange multipliers, converges to a relative tolerance, parallelizes poorly |
| SETTLE | Analytical solution for rigid water molecules, which often make up more than 80% of the simulation system |
| RATTLE | Second constraint step for velocity Verlet, removes the velocity component parallel to the bond vector |
| LINCS | Non-iterative two-step method, inverts the matrix by a power expansion, faster and more stable than SHAKE |
| P-LINCS | Parallel version of LINCS, handles bond constraints that cross cell boundaries |
| Constraint coupling matrix | B_n M⁻¹ B_n^T, K×K matrix with 1/m₁+1/m₂ on the diagonal |
| Expansion order (lincs-order) | Fourth order for MD; eighth order is needed for BD with large time steps |
| Constraint triangles | Eigenvalue of ~0.7 for OH angle constraints in alcohol groups, slower convergence |
| Lagrange multiplier λ_k | Solved for the constraint forces, G_i = −Σ_k λ_k·∂σ_k/∂r_i |
| Simulated annealing (SA) | Multiple groups with different annealing schedules, supports single and periodic |
| Stochastic dynamics (SD) / Langevin | m·dv/dt = −mγv + F + noise force |
| Brownian dynamics (BD) | Over-damped limit, inertia is neglected: dr/dt = F/γ + noise |
| Steepest descent (SD) | Moves along the negative gradient (direction of the force), robust but slow to converge |
| Conjugate gradient (CG) | Performs poorly far away from the minimum, but efficient close to the minimum |
| L-BFGS (Limited-memory BFGS) | Quasi-Newton method, sliding-window corrections, fastest convergence but not parallelized |
| Normal mode analysis (NMA) | Diagonalizes the mass-weighted Hessian matrix, requires double precision |
| Hessian matrix | H_ij = ∂²V/∂x_i∂x_j, 3N×3N matrix |

**Key concepts**:
1. **Choosing a thermostat**: Berendsen (fast relaxation, does not generate a correct ensemble)→only for initial equilibration; V-rescale (velocity rescaling+stochastic term)→generates a correct NVT ensemble, recommended for production; Nosé-Hoover (extended system, oscillatory relaxation)→τ_T should be 4-5 times that of weak coupling; Andersen→slows down the kinetics, generally not used for studying transport properties
2. **Choosing a barostat**: Berendsen (fast box relaxation)→only for the initial stage; P-R (extended system, true NPT)→use only once the density is close to equilibrium, with τ_p 4-5 times larger; membrane systems must use semiisotropic; MTTK is only used with velocity Verlet+no constraints
3. **LINCS essentials**: The eigenvalues of the matrix A_n are ~0.4 (bond constraints only) or ~0.7 (with angle constraint triangles). With each additional order the deviation decreases to 0.4 of its previous value. The algorithm will never crash; even when it is impossible to reset the constraints, it generates a conformation that fulfills the constraints as well as possible
4. **Prerequisites for normal mode analysis**: Complete energy minimization (tolerance ~0.001 kJ/mol) and double precision are required. Minimize using steepest descent+conjugate gradient or L-BFGS, with constraints disabled.

**Key formulas**:
- Berendsen scaling: λ = [1 + n_TC·Δt/τ_T·(T₀/T−1)]^½ (limited to the range 0.8≤λ≤1.25)
- Nosé-Hoover equation of motion: d²r_i/dt² = F_i/m_i − (p_ξ/Q)·dr_i/dt
- SD update: α = 1−e^(−γΔt), Δv = −α·v' + √(k_B T·α(2−α)/m)·noise
- Steepest descent: r_{n+1}=r_n + F_n·h_n/max(|F_n|), V↓→h×1.2, V↑→h×0.2
- Hessian diagonalization: R^T·M^(−½)·H·M^(−½)·R = diag(λ_1,...,λ_3N), λ_i=(2πω_i)²

Sources: GROMACS 2019.6 manual, §5.4.5-5.4.10
