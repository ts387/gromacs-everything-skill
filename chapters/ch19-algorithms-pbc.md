# Chapter 19: Algorithms — PBC & MD

## Core Idea
GROMACS uses periodic boundary conditions (PBC) with minimum image convention and triclinic boxes. The MD engine integrates Newton's equations using the leap-frog algorithm with buffered Verlet pair lists for neighbor searching.

## Periodic Boundary Conditions

### Box Types
| Type | Volume ratio | Best for |
|---|---|---|
| Cubic | 1.0 (d³) | Crystals, simple systems |
| Rhombic dodecahedron | 0.707 d³ (71% of cubic) | Spherical solutes — saves 29% solvent |
| Truncated octahedron | 0.770 d³ (77% of cubic) | Spherical solutes (alternative) |

Box vectors (a, b, c) must satisfy: a_y = a_z = b_z = 0, a_x > 0, b_y > 0, c_z > 0, and |b_x| ≤ ½a_x, |c_x| ≤ ½a_x, |c_y| ≤ ½b_y.

### Minimum Image Convention
Only the nearest image of each particle is considered for short-range interactions. Combined with PBC, this eliminates surface artifacts.

## Neighbor Searching

### Verlet Scheme
- **Pair list**: All atom pairs within rlist, which is the interaction cutoff + buffer
- **Update frequency**: Every nstlist steps (default 10)
- **Buffer**: Accounts for atom movement between updates
- **Grid search**: Atoms binned into cells; only neighboring cells searched
- `verlet-buffer-tolerance`: Controls buffer size (default 0.005 kJ/mol/ps)

## MD Algorithm

### Leap-frog Integrator (Default: `integrator=md`)
- Positions at integer steps: r(t + Δt) = r(t) + v(t + ½Δt)·Δt
- Velocities at half-integer steps: v(t + ½Δt) = v(t − ½Δt) + F(t)/m · Δt
- Symplectic, time-reversible, numerically stable
- Kinetic energy from half-step velocities (average of the two half steps, more accurate than from full-step velocities)

### Velocity Verlet (`integrator=md-vv`)
- Positions: r(t + Δt) = r(t) + v(t)·Δt + F(t)/(2m)·Δt²
- Velocities: v(t + Δt) = v(t) + [F(t) + F(t + Δt)]/(2m)·Δt
- Full-step velocity output, better for Nose-Hoover/PR coupling
- More expensive with constraints (extra computation and communication)

### Temperature Calculation
- Instantaneous temperature: T = 2·E_kin / (N_df · k_B)
- N_df = 3N − N_c − N_com (degrees of freedom, minus constraints and COM)

## The Group Concept
Atoms are organized into groups for:
- Temperature coupling (tc-grps)
- Freezing (freezegrps)
- Acceleration (acc-grps)
- Energy monitoring (energygrps)

## Key Takeaways
1. Rhombic dodecahedron saves 29% solvent vs cubic for spherical solutes
2. Leap-frog is the default and recommended integrator for production
3. Verlet scheme with buffered pair lists is the only supported cutoff scheme
4. Grid search enables O(N) neighbor list construction
5. Use velocity Verlet only when you specifically need full-step velocities

## Connects To
- **Ch 9**: MDP parameters for integrator selection
- **Ch 20**: Temperature/pressure coupling algorithms
- **Ch 22**: Parallelization of neighbor search

## Terminology

| Term | Notes |
|------|-------|
| Periodic Boundary Conditions (PBC) | Eliminate surface effects; the system is surrounded by translated copies of itself |
| Minimum image convention | Only the nearest image of each particle is considered |
| Triclinic box / unit cell | The most general space-filling shape; all boxes are special cases of the triclinic unit cell |
| Rhombic dodecahedron | Volume of 0.707d³, saves 29% of the solvent compared with a cube |
| Truncated octahedron | Volume of 0.770d³, saves 23% of the solvent compared with a cube |
| Box vectors (a, b, c) | Define the triclinic box; must satisfy a_y=a_z=b_z=0 and the inequality conditions |
| Cutoff radius R_c | < ½ min(‖a‖,‖b‖,‖c‖), required by the minimum image convention |
| Lattice sum methods | Long-range electrostatics methods such as Ewald, PME, PPPM |
| Group / Atom group | At most 256 groups; each atom belongs to at most 6 different kinds of groups |
| Temperature coupling group | Temperature coupling parameters can be defined separately for each group |
| Freeze group | Atoms are kept stationary in the simulation; can be partially frozen (1 or 2 directions) |
| Accelerate group | An acceleration a^g is imposed, used for non-equilibrium MD |
| Energy monitoring group | The mutual LJ and Coulomb interactions between the groups are computed separately |
| COM group | Removes the center of mass motion of specific groups |
| Compressed position output group | Only the trajectory of the specified groups is saved to the compressed file (xtc/tng) |
| Leap-frog algorithm | Default integrator, v(t+½Δt)=v(t−½Δt)+(Δt/m)·F(t); r(t+Δt)=r(t)+Δt·v(t+½Δt) |
| Velocity Verlet | v(t+Δt)=v(t+½Δt)+(Δt/2m)·F(t+Δt), full-step velocity output |
| Verlet algorithm | r(t+Δt)=2r(t)−r(t−Δt)+F(t)Δt²/m + O(Δt⁴) |
| Trotter decomposition | Theoretical framework for reversible integration methods, decomposition of the Liouville operator |
| Neighbor search (NS) / Pair search | Finds all particle pairs within the cut-off range, O(N) grid search |
| Pair list / Neighbor list | Contains all particle pairs for which non-bonded forces must be calculated, updated every nstlist steps |
| Verlet cutoff scheme | Uses a buffered pair list and determines the buffer size automatically |
| Group cutoff scheme | Deprecated; the original scheme based on charge groups |
| Charge group | Group of atoms with zero net charge, used for the group cut-off scheme |
| Grid search | Number of neighboring cells searched ≤125 (5³), O(N) linear scaling |
| Kinetic energy tensor | E_kin = ½ Σ_i m_i v_i⊗v_i, used for triclinic or sheared systems |
| Virial Ξ | Ξ = −½ Σ_{i<j} r_ij⊗F_ij, pressure=2(E_kin−Ξ)/V |
| Multiple Time Stepping (MTS) | Not implemented in GROMACS; constraints and virtual sites are used instead |
| Maxwell-Boltzmann distribution | Initial velocity generation, 12 random numbers are used to generate a normal distribution |
| Center of mass (COM) motion removal | The center of mass velocity is set to zero every step to prevent overall drift |

**Key concepts**:
1. **Triclinic box conditions**: a_y=a_z=b_z=0, a_x>0,b_y>0,c_z>0, |b_x|≤½a_x, |c_x|≤½a_x, |c_y|≤½b_y. Even when a triclinic box is used, the particles are always put in a brick-shaped volume for efficiency
2. **Grid search efficiency**: Equally fast for a rhombic dodecahedron box, which is therefore the preferred box shape for protein/peptide simulations. Already at roughly a few hundred particles, grid search is far better than O(N²)
3. **Verlet scheme buffer**: Default verlet-buffer-tolerance=0.005 kJ/mol/ps. The total energy drift is usually smaller than the tolerance by an order of magnitude or more. The contribution from the constraint algorithms often dominates
4. **Leap-frog vs velocity Verlet**: Leap-frog is of third order in the positions and time-reversible; the different ways of calculating the kinetic energy (half-step averaged vs full-step) lead to a temperature difference, which is not noticeable in NVE simulations but may affect NVT simulations
5. **Six group types**: temperature coupling group, freeze group, accelerate group, energy monitoring group, COM group, compressed position output group; each atom can belong to at most one group of each of the six types

**Key formulas**:
- Leap-frog: v(t+½Δt)=v(t−½Δt)+(Δt/m)·F(t); r(t+Δt)=r(t)+Δt·v(t+½Δt)
- Velocity Verlet: v(t+Δt)=v(t+½Δt)+(Δt/2m)·F(t+Δt)
- Temperature (instantaneous): ½N_df·kT = E_kin = ½Σ_i m_i v_i²
- Degrees of freedom: N_df = 3N − N_c − N_com (number of constraints+COM)
- Pressure tensor: P = (2/V)(E_kin − Ξ), virial Ξ = −½ Σ_{i<j} r_ij⊗F_ij
- Velocity distribution: p(v_i) = √(m_i/2πkT)·exp(−m_i v_i²/2kT)

Sources: GROMACS 2019.6 manual, §5.4.1-5.4.3
