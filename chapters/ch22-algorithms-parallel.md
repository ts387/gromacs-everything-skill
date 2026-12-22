# Chapter 22: Algorithms — Parallelization

## Core Idea
GROMACS achieves high performance through domain decomposition (spatial) + MPI (inter-node) + OpenMP (intra-node) + GPU offloading. The key tuning decisions are: PME rank count, GPU-resident mode, and MPI/OpenMP thread balance.

## Parallelization Schemes

### Domain Decomposition
- Simulation box divided into 3D grid of domains
- Each MPI rank owns one domain
- Atoms migrate between domains as they move
- Communication: positions and forces at domain boundaries
- Scaling limit: ~100 atoms/core or ~10000 atoms/GPU

### PME Parallelization
- Real-space: domain decomposition across PP ranks
- Reciprocal-space: 1-D (slab) or 2-D (pencil) decomposition across PME ranks
- PP and PME ranks communicate via MPI
- Optimal split: `gmx tune_pme -mdrun 'gmx_mpi mdrun' -np <ranks> -s topol.tpr`

### MPI + OpenMP Hybrid
- MPI for inter-node communication
- OpenMP for intra-node shared-memory parallelism
- Typically 1 OpenMP thread per MPI rank is optimal
- On many-core nodes: 2-4 threads per rank

## GPU Acceleration

### GPU Offloading
- Short-range non-bonded: GPU (most expensive part)
- PME: GPU or CPU (GPU faster for large systems)
- Bonded interactions: GPU
- Constraints: GPU
- Integration/update: GPU (GPU-resident mode)

### GPU-Resident Mode
- All data stays on GPU between steps
- Requires: `constraints=h-bonds`, Verlet scheme
- Command: `-nb gpu -pme gpu -bonded gpu -update gpu`
- Best single-node performance

### Multi-GPU
- Separate PP and PME GPU assignments
- `gmx mdrun -nb gpu -pme gpu -npme N`
- Each GPU handles different ranks

## Load Balancing
- Dynamic load balancing for heterogeneous systems
- Atoms redistributed when imbalance exceeds threshold
- `gmx mdrun -dlb auto` (default): enables dynamic load balancing

## Communication Optimization
- Constraints: `constraints=h-bonds` avoids constraint communication for heavy atoms
- MTS: reduces PME communication frequency
- Larger nstlist: fewer pair list communications

## Key Takeaways
1. ~100 atoms/core is the approximate scaling limit of domain decomposition
2. GPU-resident mode: `-nb gpu -pme gpu -bonded gpu -update gpu`
3. `gmx tune_pme` for optimal PME rank count
4. 1 OpenMP thread per MPI rank is typically optimal
5. Dynamic load balancing helps with heterogeneous systems

## Connects To
- **Ch 11**: Performance tuning practical guide
- **Ch 2**: Build configuration for parallelization

## Terminology

| Term | Notes |
|------|-------|
| Domain decomposition (DD) | Divides space into parallelepipeds, with one domain assigned to each MPI rank |
| Eighth shell method | The force assignment method used by GROMACS, less communication than the half-shell method |
| Midpoint method | A communication method that is more advantageous for certain systems, might be implemented in the future |
| DD cell | Smallest parallel unit of the 1D/2D/3D grid division |
| Update group | Minimum unit of partitioning, a group of atoms with dependencies (constraints/virtual sites) |
| Coordinate communication | Moves data along the negative x,y,z directions to the neighboring domains |
| Force communication | Force assignment in the opposite direction to the coordinate communication |
| Dynamic load balancing (DLB) | Adjusts the volume of each cell independently, turned on automatically when the performance loss due to imbalance is ≥2% |
| Staggered grid | The 2D/3D DD grids are staggered to achieve DLB, which requires two distance checks |
| Load imbalance | Caused by differences in particle distribution/computation time/statistical fluctuation/communication |
| Minimum scaling | ≥0.8 per dimension; in 3D the volume can shrink to a factor of 0.5 to compensate for an imbalance of 100% |
| P-LINCS (Parallel LINCS) | Handles bond constraints that cross domain boundaries, communication of the coordinates of atoms up to (lincs_order+1) bonds away+iteration |
| Interaction range | r_c=max(rlist,rvdW,rcoul), two-body max(r_mb,r_c), multi-body r_mb, constraints r_con |
| MPMD (Multiple Program Multiple Data) | Dedicated PME ranks calculate the long-range electrostatics separately |
| Particle-Particle (PP) rank | Responsible for all calculations except PME |
| PME rank | Does only the PME mesh calculation, PP:PME≈3:1 (rectangular box) or 2:1 (rhombic dodecahedron) |
| PME load | Ideally 25%-33% of the total calculation load |
| Pencil decomposition | 2D decomposition of PME at high parallelization, the shape of the domains is similar to pencils |
| GPU overlap | DLB timing does not include MPI communication, CPU/GPU work is overlapped |
| Cartesian ordering | Optimal rank assignment for 3D torus networks |

**Key concepts**:
1. **Domain decomposition essentials**: The triclinic unit cell is divided into 1D/2D/3D parallelepipeds. Coordinates are communicated in pulses along the negative direction, forces in the opposite direction. The eighth shell method always requires less communication than the half-shell method
2. **Automatic DLB adjustment**: By default, DLB is turned on automatically when the performance loss due to the force calculation imbalance is ≥2%. The measurement does not include MPI communication. As of 2016.1, DLB is disabled automatically when measurement indicates that it deteriorates performance
3. **How MPMD works**: PME requires global All-to-All communication but needs only 1/4 to 1/3 of the ranks. When the PP and PME ranks are separated, the number of communication calls is reduced to ~1/16, allowing scaling to 4 times as many ranks or more
4. **Constraint communication**: P-LINCS communicates the coordinates of atoms up to (lincs_order+1) bonds away, applies LINCS to these non-local bonds and performs iterative corrections
5. **Minimum cell size**: L_C ≥ max(r_mb, r_con); for a rhombic dodecahedron L_C along x and y is a factor √(3/2) shorter than the box component divided by the number of cells

**Key formulas**:
- Minimum DD cell size: L_C ≥ max(r_mb, r_con)
- Rhombic dodecahedron spacing in the xy directions: length/√(3/2)
- Default DLB performance threshold: 2% (
  the performance loss is reported at the end of the log file)

Sources: GROMACS 2019.6 manual, §5.4.15-5.4.16
