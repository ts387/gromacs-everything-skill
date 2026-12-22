# Chapter 26: Topologies

## Core Idea
The GROMACS topology (.top) file defines the complete system: atom types, molecular structure, bonded/non-bonded parameters, and system composition. Include files (.itp) modularize force field parameters. The C-preprocessor-style `#include` mechanism enables conditional topology building.

## Topology File Structure
```
; System topology
#include "amber99sb-ildn.ff/forcefield.itp"
#include "amber99sb-ildn.ff/tip3p.itp"
#include "amber99sb-ildn.ff/ions.itp"

[ system ]
Protein in water

[ molecules ]
Protein_A     1
SOL         12000
NA            45
CL            50
```

## Directive Order (the levels are strict; within a molecule `[ atoms ]` must come first)
1. `[ defaults ]` — combination rule, non-bonded function types
2. `[ atomtypes ]` — atom type definitions
3. `[ moleculetype ]` — molecule name and exclusions
4. `[ atoms ]` — atom listing: nr, type, resnr, residue, atom, cgnr, charge, mass
5. `[ bonds ]` — bond interactions
6. `[ pairs ]` — 1-4 interaction parameters
7. `[ angles ]` — angle parameters
8. `[ dihedrals ]` — proper dihedral parameters
9. `[ dihedrals ]` — improper dihedral parameters (function type 2 or 4)
10. `[ exclusions ]` — explicit atom exclusions
11. `[ constraints ]` — bond constraints (alternative to [bonds])
12. `[ virtual_sitesN ]` — virtual site constructions
13. `[ position_restraints ]` — position restraint parameters

## Include File (.itp)
```itp
[ moleculetype ]
SOL   3

[ atoms ]
1  OW  1  SOL  OW  1  -0.820
2  HW  1  SOL  HW2 1   0.410
3  HW  1  SOL  HW3 1   0.410

[ constraints ]
1  2  1  0.1000
1  3  1  0.1000
2  3  1  0.1633

[ exclusions ]
2 3
```

## Preprocessor Features
- `#include "file.itp"` — inline include (searches current dir, GMXLIB, -I paths)
- `#ifdef POSRES_WATER` / `#endif` — conditional block
- `#define POSRES_WATER` — activate conditionals
- mdp `define = -DPOSRES` — set defines from .mdp

## Force Field .ff Directory
```
forcefield.itp    → [ defaults ] + [ atomtypes ] + non-bonded parameters
ffbonded.itp      → Bonded parameters
ffnonbonded.itp   → Non-bonded parameters per atom type
aminoacids.rtp    → Residue building blocks
*.tdb             → Terminal patches (N-term, C-term)
*.hdb             → Hydrogen database
ions.itp          → Ion parameters
watermodel.itp    → Water model parameters
```

## System Assembly
```bash
# pdb2gmx generates topology + structure
gmx pdb2gmx -f protein.pdb -o processed.gro -p topol.top

# After gmx solvate -p and gmx genion -p, topol.top ends with:
[ molecules ]
Protein_chain_A     1
SOL              12345
NA                   45
```

## Key Takeaways
1. Directive order is strict — wrong order causes grompp errors
2. .itp files are modular building blocks
3. Preprocessor defines enable conditional topology building
4. #include mechanism prevents duplication and typos
5. GMXLIB env var controls force field search path

## Connects To
- **Ch 8**: Force field overview
- **Ch 12**: Common topology errors
- **Ch 27**: File format specifications

## Terminology

| Term | Notes |
|------|-------|
| Topology file (.top) | Complete topology description of the system, three levels: parameters→molecules→system |
| Fixed/static properties | Atom types, charges, bonded parameters |
| Dynamic properties | Positions, velocities, forces (stored in .gro/.trr) |
| Particle type | A (atom), S (shell), V/D (virtual site) |
| Atom type | Basic units of force field parameterization, far more numerous than the chemical elements |
| Virtual interaction sites | Interaction sites constructed from the positions of other particles |
| Combination rule | Mixing rule for non-bonded parameters, cr=1 geometric average, cr=2 Lorentz-Berthelot |
| gen-pairs | If yes, 1-4 interaction parameters are generated automatically from fudgeLJ |
| fudgeLJ / fudgeQQ | Correction factors for LJ and Coulomb 1-4 interactions |
| Moleculetype | Molecule name and number of exclusions nrexcl |
| Exclusions | Excludes non-bonded interactions between atoms no more than nrexcl bonds apart |
| Charge group | The total charge of a charge group should be close to zero |
| Pair interactions | 1-4 interactions, function type 1 (normal), 2 (free energy) |
| Include topology (.itp) | Modular molecule fragment, reusable |
| Residue database (.rtp) | Building blocks for pdb2gmx, containing atoms, bonds, charges |
| Hydrogen database (.hdb) | 9 methods for adding hydrogen atoms (planar, tetrahedral, water, etc.) |
| Terminal database (.tdb) | Modifications of the N-terminus (.n.tdb) and C-terminus (.c.tdb) |
| r2b file (residue to building block mapping) | Converts standard residue names to force field building block names |
| Atomic renaming (.arn) | Database for converting coordinate file atom names→force field atom names |
| Virtual site database (.vsd) | CH3/NH3 center-of-mass types, aromatic side chain parameters |
| Special bonds (specbond.dat) | Non-backbone chemical bonds such as disulfide bonds and heme |
| SETTLE algorithm | Analytical solution for water molecule constraints |
| Constraints | LINCS or SHAKE algorithm, function type 1 generates exclusions |
| Free energy topology | B-state parameters are added after the A-state parameters |
| Force field directory (.ff) | forcefield.itp + ffbonded.itp + ffnonbonded.itp |
| #ifdef preprocessor | Conditional compilation, used together with define = -DXXX |

**Key concepts**:
- Three-level structure of the topology file: parameter level (force field settings)→molecule level (moleculetype definitions)→system level ([system] and [molecules])
- nbfunc (1=LJ, 2=Buckingham) and comb-rule in [defaults] determine how the non-bonded parameters are calculated
- pdb2gmx builds the topology from .rtp (residues), .hdb (hydrogen addition), .tdb (termini), .arn (renaming), r2b (conversion)
- Free energy calculations require typeB, chargeB, massB to be added on the [atoms] lines; B-state parameters can be specified for bonded interactions
- Virtual site types: 2-body (type 1), 3-body (type 1/2/3/4), 4-body (type 2), N-body (COG/COM/COW)
- In dihedraltypes (not in bondtypes or angletypes) the wildcard X can be used to match atom types; exact matches take precedence

Sources: GROMACS 2019.6 manual
