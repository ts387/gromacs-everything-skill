<div align="center">

# GROMACS 2026.2 · Code-Writing Skill

> *Official manual, distilled · 40-chapter structured knowledge base · Lemkul tutorials integrated · GROMACS 2019.6 manual mapped in full*
>
> `GROMACS 2026.2` · `Molecular dynamics` · `Practice first` · `Fully traceable`

[![Manual](https://img.shields.io/badge/Reference%20Manual-953%20pages-00A86B)](https://manual.gromacs.org/2026.2/manual-2026.2.pdf)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-6C47FF)](https://claude.ai/code)
[![Chapters](https://img.shields.io/badge/Chapters-40-6495ED)](chapters/)
[![Tutorials](https://img.shields.io/badge/Lemkul%20Tutorials-8%20integrated-FF6B6B)](https://www.mdtutorials.com/gmx/)
[![Terminology](https://img.shields.io/badge/Terminology-40%20chapters-FFA500)](#knowledge-system)
[![License](https://img.shields.io/badge/License-LGPL%202.1%2B-blue)](https://www.gnu.org/licenses/lgpl-2.1.html)

| <img src="image-1.png" width="350"> | <img src="image.png" width="320"> |
| :--------------------------------: | :------------------------------: |

<br>

**GROMACS 2026.2 Reference Manual (953 pages) + 8 hands-on tutorials by Justin Lemkul + the GROMACS 2019.6 manual: a practice-centered technical reference for molecular dynamics**

The manual is the skeleton · The tutorials are the flesh · Everything is traceable

`This project does not replace the official documentation; it organizes it into structured knowledge that an AI can use directly`


>
> [Official 2026.2 Manual](./books/manual-2026.2.pdf) | [Online Version](https://manual.gromacs.org/2026.2/manual-2026.2.pdf) 
>
> [Justin Lemkul Tutorials](http://www.mdtutorials.com/gmx/) | [GROMACS 2019.6 Manual](./books/gromacs-manual-2019.6/)
> 
> [Skill](./SKILL.md) | [Cheatsheet](./cheatsheet.md) | [Glossary](./glossary.md) | [Patterns](./patterns.md)

</div>

---

## Contents

- [Overview](#overview)
- [Knowledge System](#knowledge-system)
- [Repository Structure](#repository-structure)
- [Installation and Usage](#installation-and-usage)
- [Query Routing](#query-routing)
- [Chapter Structure](#chapter-structure)
- [Three Knowledge Sources](#three-knowledge-sources)
- [Traceability](#traceability)
- [Core Frameworks](#core-frameworks)
- [Workflow Patterns](#workflow-patterns)
- [Core Capabilities](#core-capabilities)
- [Related Resources](#related-resources)
- [Recommended Route](#recommended-route)
- [Skill Changelog](#skill-changelog)
---

## Overview

This repository distills the [GROMACS 2026.2 Reference Manual (953 pages)](https://manual.gromacs.org/2026.2/manual-2026.2.pdf), [Justin Lemkul's 8 hands-on tutorials](http://www.mdtutorials.com/gmx/) and the [GROMACS 2019.6 manual](./books/gromacs-manual-2019.6/) into one **unified, structured** Claude Code Skill knowledge base. It covers the complete GROMACS workflow in **40 chapters**: PDB preparation, force field selection, system building, energy minimization, NVT/NPT equilibration, production MD, trajectory analysis, free energy calculations, enhanced sampling, ligand parametrization, membrane protein simulation and virtual sites.

**Core design idea**: this is a **code-writing and hands-on skill**. Every chapter centers on "how to do it", down to the command line and the individual .mdp parameter. The practical workflows from the Lemkul tutorials are **integrated into** the corresponding manual chapters (not appended separately), and the theory in the 2019.6 manual is **mapped chapter by chapter** onto the corresponding chapters of the 2026.2 manual.

| Source | Role | Size | Characteristics |
|--------|------|------|------|
| GROMACS 2026.2 Reference Manual | Skeleton: complete command reference, full .mdp parameter tables, algorithms and methodology | 953 pages | Organized by topic; covers all gmx tools and the theoretical background |
| Justin Lemkul's hands-on tutorials | Flesh: reusable end-to-end MD workflows | 8 tutorials (68 step files) | Step-by-step practice, complete command sequences, common pitfalls marked |
| GROMACS 2019.6 manual | Connective tissue: full terminology and theoretical derivations | Full manual | Terminology tables, formula derivations, detailed algorithm descriptions, all 40 chapters covered |

---

## Knowledge System

### Overview Map

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                          GROMACS 2026.2 · Code-Writing Skill                           │
│       40 chapters · Lemkul tutorials integrated · terminology in all 40 chapters       │
├──────────────────────────┬─────────────────────────────┬───────────────────────────────┤
│ Practical guides (7)     │ Reference (9)               │ Theory (11)                   │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ ch01 Downloads           │ ch08 Force fields           │ ch17 Introduction             │
│ ch02 Installation        │   [+tutorial]               │ ch18 Definitions & units      │
│ ch03 Known issues        │   CGenFF ligand params      │ ch19 PBC & MD                 │
│ ch04 Getting started     │ ch09 MDP parameters         │ ch20 Constraints & coupling   │
│ ch05 System prep         │ ch10 mdrun features         │ ch21 Free energy [+tutorial]  │
│   [+tutorial]            │ ch11 Performance tuning     │ ch22 Parallelization          │
│   Lysozyme, 12 steps     │ ch12 Common errors          │ ch23 Non-bonded               │
│ ch06 Long simulations    │   [+tutorial]               │ ch24 Bonded                   │
│ ch07 FAQs                │   Membrane/ligand/FE/       │ ch25 Advanced interactions    │
│                          │   umbrella fixes            │   [+tutorial]                 │
│                          │ ch13 Command reference      │ ch26 Topologies               │
│                          │ ch14 Terminology            │ ch27 File formats             │
│                          │ ch15 Validation             │                               │
│                          │ ch16 How-To [+tutorial]     │                               │
│                          │   Membrane/biphasic builds  │                               │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ Special methods (3)      │ Running & analysis (5)      │ Appendices (5)                │
├──────────────────────────┼─────────────────────────────┼───────────────────────────────┤
│ ch28 Free energy & pull  │ ch31 Run parameters         │ ch35 Bibliography             │
│   [+tutorial]            │ ch32 Analysis [+tutorial]   │ ch36 Developer guide          │
│   Umbrella, 4 steps      │ ch33 Implementation         │ ch37 Doxygen                  │
│ ch29 AWH                 │ ch34 Averages               │ ch38 Release notes            │
│ ch30 Advanced methods    │ ch39 Advanced MDP           │ ch40 Tutorials & resources    │
│   QM/MM, PLUMED, NNP     │                             │                               │
└──────────────────────────┴─────────────────────────────┴───────────────────────────────┘
```

### Core Command Coverage

| Command | Chapters | Covers |
|------|:---:|------|
| **gmx pdb2gmx** | ch05, ch08, ch13, ch26 | Topology generation, force field selection, terminus handling, hydrogen handling |
| **gmx editconf** | ch05, ch16 | Box definition, dodecahedron/cubic/octahedron, membrane system orientation |
| **gmx solvate** | ch05, ch16 | Solvation, spc216.gro, non-water solvents, water deletion in membrane systems |
| **gmx genion** | ch05, ch13 | Adding ions, -neutral, -conc, ion naming rules |
| **gmx grompp** | ch05, ch12, ch13 | Preprocessing, .mdp validation, common errors, -maxwarn warnings |
| **gmx mdrun** | ch05, ch10, ch11 | Production MD, GPU acceleration, multi-simulation, checkpoint restarts |
| **gmx energy** | ch32 | Extracting energy terms, monitoring temperature/pressure/density |
| **gmx rms / rmsf** | ch32 | RMSD/RMSF calculation, fit selection, Backbone vs Cα |
| **gmx gyrate / dssp / hbond** | ch32 | Compactness, secondary structure, hydrogen bonds (GROMACS-specific criteria) |
| **gmx trjconv** | ch32 | Periodicity correction, -pbc mol -center |
| **gmx bar** | ch21, ch13 | BAR free energy analysis |
| **gmx wham** | ch28 | WHAM reconstruction of umbrella sampling PMFs |
| **gmx order / density / msd** | ch16 | Membrane analysis (deuterium order parameters/density profiles/lateral diffusion) |
| **gmx make_ndx** | ch16, ch32 | Custom index groups |
| **gmx genrestr** | ch13 | Generating ligand position restraints |
| **gmx insert-molecules** | ch16, ch13 | Biphasic systems/insertion of non-water solvents |

---

## Repository Structure

```
.
├── SKILL.md                           # Main index: Core Frameworks · 40-chapter index · topic index · tracing guide
├── README.md                          # This file
│
├── chapters/                          # Core output: 40 self-contained chapters
│   ├── ch05-system-preparation.md     # System preparation [+tutorial] complete 12-step lysozyme workflow
│   ├── ch08-force-fields-overview.md  # Force fields [+tutorial] CGenFF ligand parametrization + force field modification
│   ├── ch09-mdp-options.md            # MDP parameters [+terminology] integrators/coupling/constraints/electrostatics
│   ├── ch12-common-errors.md          # Common errors [+tutorial] membrane/ligand/FE/umbrella troubleshooting
│   ├── ch16-how-to-guides.md          # How-To [+tutorial] membrane proteins with InflateGRO + biphasic systems
│   ├── ch21-algorithms-free-energy.md # Free energy [+tutorial +terminology] TI/FEP/BAR + practical workflows
│   ├── ch25-interactions-advanced.md  # Advanced interactions [+tutorial +terminology] virtual sites + soft-core theory
│   ├── ch28-special-free-energy.md    # Free energy and pulling [+tutorial] 4-step umbrella sampling workflow
│   ├── ch32-analysis.md               # Analysis [+tutorial +terminology] analysis workflow + terminology
│   └── ... (40 files total, ~4,700 lines)
│
├── patterns.md                        # 20+ standard MD workflow patterns (including the Lemkul tutorial patterns)
├── cheatsheet.md                      # Quick reference: decision rules · thermostat/barostat matrix · tutorial commands · membrane parameters · parameter lookup
├── glossary.md                        # ~150 core GROMACS terms (including the 2019.6 manual additions), with chapter references
│
└── books/                             # Source material
    ├── manual-2026.2.pdf              # GROMACS 2026.2 Reference Manual (953 pages)
    ├── gromacs-manual-2019.6/         # GROMACS 2019.6 manual (full manual, see the note below)
    ├── gromacs-manual-5.0.2-chinese.pdf  # GROMACS 5.0.2 manual, Chinese edition (PDF, not translated)
    └── mdtutorials/                   # Justin Lemkul's 8 hands-on tutorials (Markdown)
        ├── 02_Lysozyme_in_Water/      # Basic lysozyme tutorial (12 steps)
        ├── 03_Membrane_Protein:DKALP15_Din_DPPC/  # Membrane protein, KALP15 in DPPC (11 steps)
        ├── 04_Protein-Ligand_Complex/  # Protein-ligand complex (11 steps)
        ├── 05_Free_Energy_Calculations:Methane_in_Water/  # Methane vdW free energy (10 steps)
        ├── 06_Free_Energy_Calculations:Hydration_Free_Energy_of_Ethanol/  # Ethanol hydration free energy (6 steps)
        ├── 08_Umbrella_Sampling/      # Umbrella sampling (9 steps)
        ├── 09_Building_Biphasic_Systems/  # Biphasic systems (4 steps)
        └── 10_Virtual_Sites/          # Virtual sites (5 steps)
```

> **Note on `books/gromacs-manual-2019.6/`**: this text was converted by OCR from a Chinese edition of the GROMACS 2019.6 manual and then translated back into English, with the wording aligned to the official 2019.6 documentation and the errors found against that documentation, the man pages and the source code corrected. Most of §5.10.10-5.10.13 and a few short examples are missing. The section (§) and page (↪) numbers are those of the Chinese edition. Where it matters, check the official documentation.

---

## Installation and Usage

### Installation

```bash
# Option 1: clone manually (recommended)
# "gromacs" is the skill name
git clone https://github.com/MaybeBio/Gromacs-Everything-Skill ~/.claude/skills/gromacs

# Option 2: use npx
# The folder name is again the skill name, gromacs, but you only get SKILL.md; all other reference files are missing
npx skills add MaybeBio/Gromacs-Everything-Skill -a claude-code

```

### Calling the Skill in Claude Code

Once the skill is loaded, ask questions directly in the conversation or trigger it manually with `/gromacs`:

```
▸ How do I choose a force field and water model for my protein system?
▸ Write a complete explicit-water MD workflow (pdb2gmx → editconf → ... → mdrun → analysis)
▸ How do I use CGenFF to parametrize a non-standard small molecule for the CHARMM force field?
▸ How should I set the .mdp parameters for a membrane protein simulation? What does semi-isotropic mean?
▸ How do I space the lambda windows in a free energy calculation? Which comes first, discharging or vdW decoupling?
▸ What is a suitable pull-coord1-k for umbrella sampling?
▸ How do I construct virtual sites by hand? Which is more practical, HMR or vsites?
▸ How do I fix LINCS warnings? What if the system temperature keeps drifting?
▸ What is the difference between the leap-frog and velocity Verlet algorithms? (theory)
▸ What are the three parts of the potential function for non-bonded interactions? (terminology)
```

For examples, see the [test case](./test_case.md)

### Query Routing

| Query type | Target file | Response characteristics |
|----------|----------|----------|
| Command lookup | `cheatsheet.md` | Thermostat/barostat matrix / integrator selection / tutorial command templates |
| Command & flag syntax | `chapters/ch*-*.md` | Exact commands + complete .mdp parameters |
| .mdp parameter lookup | `chapters/ch09-mdp-options.md` | Main MDP parameters + default values (advanced ones in ch39) |
| MD workflow templates | `patterns.md` | Standard 13-step workflow / FE / umbrella / vsites patterns |
| Hands-on tutorial guides | `ch05, ch08, ch16, ch21, ch25, ch28` | Complete command sequences + key decision points + common errors |
| Membrane protein simulation | `chapters/ch16-how-to-guides.md` | InflateGRO / membrane analysis / lipid Tm table |
| Free energy methodology | `chapters/ch21-algorithms-free-energy.md` | TI/BAR theory + two-step decoupling workflow |
| Troubleshooting | `chapters/ch12-common-errors.md` | 3-4 membrane/ligand/FE/umbrella failures + fixes |
| Term definitions | `glossary.md` | Precise definition + home chapter |
| Theory | All 40 chapters | Every chapter has a "Terminology" table |
| Systematic study | `SKILL.md` → `chapters/*.md` | Core Frameworks → Chapter Index → Topic Index |

---

## Chapter Structure

Every chapter has Core Idea, Key Takeaways, Connects To and Terminology; the other sections appear only in some chapters:

| Section | Content |
|------|------|
| **Core Idea** | The key point in 1-2 sentences |
| **Frameworks Introduced** | Named frameworks/workflows, with "when to use" and "how to" |
| **Key Concepts** | Precise definitions of 5-10 key terms |
| **Mental Models** (in `SKILL.md`) | Ways of thinking such as "use X as Y" and "think of X as Y" |
| **Code Examples** | Exact command sequences + .mdp parameter settings |
| **Practical Workflow** (tutorial chapters) | Complete end-to-end procedure (commands + decision points + validation criteria) |
| **Common Mistakes / Common Pitfalls** (ch05, ch28) | Common mistakes and their causes |
| **Terminology** (all chapters) | Terminology table, with sources for the formulas |
| **Key Takeaways** | 3-7 points you must remember |
| **Connects To** | Cross-references to other chapters |

---

## Three Knowledge Sources

| Dimension | GROMACS 2026.2 Manual | Lemkul tutorials | GROMACS 2019.6 manual |
|------|:---:|:---:|:---:|
| **Position** | Complete command reference and algorithm theory | Step-by-step practical guide  | Full manual text and terminology |
| **Size** | 953-page PDF | 8 tutorials (68 step files) | ~19,000 lines, full manual |
| **Content** | All gmx tools, .mdp parameters, detailed algorithms, mathematical formulas | Complete command sequences, reasons for parameter choices, pitfalls marked, executable workflows | Formula derivations, algorithm explanations, terminology tables, all 40 chapters covered |
| **Coverage** | All topics across 40 chapters | 8 key scenarios (basics → membrane protein → ligand → free energy → umbrella → virtual sites) | Terms and concepts for all 40 chapters |
| **Best for** | Looking up the exact meaning of command flags and .mdp variables | Working through a complete MD simulation once | Quickly looking up terms and definitions |
| **How it is integrated** | One self-contained unit per chapter | **Integrated into** the corresponding manual chapters (ch05/08/12/16/21/25/28/32) | **Covered in full** by the terminology tables of all 40 chapters |

### Section-by-Section Mapping of the GROMACS 2019.6 Manual

| 2019.6 manual section | → Chapter | Integrated content |
|---|---|---|
| §5.1-5.2 Preface and Introduction | → ch17 | Computational chemistry/MD/energy minimization terms |
| §5.3 Definitions and Units | → ch18 | Notation, MD unit system, reduced units |
| §5.4 Algorithms (16 subsections) | → ch19-22 | Leap-frog/Verlet/Trotter, thermostats/barostats, TI/slow growth, domain decomposition |
| §5.5 Interaction Functions (10 subsections) | → ch23-25, ch08 | LJ/Buckingham/Coulomb, bonded potentials, virtual site theory, force field families |
| §5.6 Topologies (7 subsections) and §5.7 File Formats | → ch26-27 | Topology file structure, .itp/.rtp/.hdb/.tdb, full table of file types |
| §5.8 Special Topics (17 subsections) | → ch28-30 | PMF/pulling/AWH/QM-MM/MiMiC/IMD/membrane embedding |
| §3.8 .mdp Options, §5.9 Run Parameters and Programs | → ch09, ch31, ch39 | MDP parameter categories, file types, advanced parameters |
| §1-2 Download and Installation, §3.1-3.2, §3.4, §3.7 User Guide | → ch01-16 | Download, installation, getting started, system preparation, FAQ, command reference |
| §3.3, §3.11 Continuation and Error Handling | → ch06, ch12 | Continuing long simulations, diagnosing common errors |

### Traceability

Every command and .mdp parameter can be traced back to the original manual, the tutorials or the 2019.6 manual:

```
Query: "sc-alpha soft-core free energy"
  → ch21 Free Energy [+tutorial +terminology] (Manual §5.4.11 + Lemkul FE tutorials)
  → ch25 Advanced Interactions [+tutorial +terminology] (§5.5.5 soft-core interactions / §5.5.7 virtual interaction sites)
  → cheatsheet.md Free Energy Quick Reference
  → Original tutorial: books/mdtutorials/05_Free_Energy_Calculations:Methane_in_Water/
  → Theory: §5.4.11 Free energy calculations (slow-growth method + thermodynamic integration + λ vectors)
```

Three ways to trace something:
1. **`SKILL.md` topic index** → topic → corresponding chapter
2. **`Connects To` in each chapter** → cross-references to other related chapters
3. **Source material in books/** → PDF manual + original tutorial files in mdtutorials/ + the 2019.6 manual


---

## Chapter Coverage

| Source | Total size | Distilled | Coverage |
|------|:---:|:---:|:---:|
| GROMACS 2026.2 Reference Manual | 953 pages | 40 chapters (full API + MDP parameters) | **~95%** |
| Lemkul tutorials | 8 tutorials | All integrated into the corresponding manual chapters | **100%** |
| GROMACS 2019.6 manual | Full manual | Terms/concepts cover all 40 chapters | **100%** |

### Enrichment Tags

| Tag | Chapters | Chapter list |
|----------|:---:|------|
| **[+tutorial]** | 8 | ch05, ch08, ch12, ch16, ch21, ch25, ch28, ch32 |
| **[+terminology]** | 40 | All 40 chapters (each has a "Terminology" table) |

---

## Core Frameworks

The skill has 13 built-in decision frameworks that cover the key decision points of a GROMACS simulation; ten of them are:

| # | Framework | Core content |
|------|------|----------|
| 1 | 6-phase Simulation Pipeline | The complete path of every simulation: system preparation → EM → NVT → NPT → MD → analysis |
| 2 | Force Field Selection Heuristic | Protein? Membrane? Small molecule? Different choices for different scenarios (AMBER/CHARMM/GROMOS/OPLS) |
| 3 | Thermostat/Barostat Decision Matrix | Different coupling for different phases: Berendsen (fast relaxation), V-rescale/Nose-Hoover (production), C-rescale/PR barostats |
| 4 | Timestep Selection | When 1 fs/2 fs/4 fs/5 fs is appropriate, together with the choice of constraint algorithm |
| 5 | PME Tuning Rule | rcoulomb = rvdw, fourierspacing = 0.12, optimization for GPU-resident mode |
| 6 | Box Selection Principle | Rhombic dodecahedron for spherical solutes, saves 29% of the solvent atoms |
| 7 | Performance Optimization Priority | 8 optimizations in order of priority: GPU acceleration, MTS, PME rank tuning, etc. |
| 8 | Free Energy Calculation Strategy | Comparison of when to use each of 5 methods (TI/FEP/BAR/AWH/Umbrella) |
| 9 | Constraint Algorithm Selection | When to use LINCS/SHAKE/SETTLE, together with the choice of time step |
| 10 | Error Diagnosis Heuristic | Quick diagnosis of 8 common errors (LINCS warnings, non-zero charge, PME load, etc.) |

---

## Workflow Patterns

| Pattern | When to use |
|------|----------|
| **Standard MD Workflow** | Any MD simulation started from scratch (complete 13-step workflow) |
| **Force Field Selection** | Choosing interaction parameters for a new system |
| **Box Type Selection** | Defining the simulation box type (cubic/rhombic dodecahedron/truncated octahedron) |
| **Temperature Coupling** | Choosing a thermostat for the different simulation phases |
| **Pressure Coupling** | Choosing a barostat for the NPT phase |
| **Constraint Algorithms** | Constraining bond lengths to allow a larger time step |
| **PME Parameter Tuning** | Setting the electrostatics parameters |
| **Performance Optimization** | What to optimize when a simulation runs slowly |
| **Free Energy Calculation** | Calculating binding and solvation free energies |
| **Enhanced Sampling Decision Tree** | Choosing an enhanced sampling method (Umbrella/AWH/Replica exchange, etc.) |
| **System Preparation Checklist** | Checks before starting any new simulation |
| **Common Error Diagnosis** | Quickly diagnosing and fixing errors from their symptoms |

---

## Core Capabilities

| Area | Covers |
|------|----------|
| **MD Pipeline** | pdb2gmx → editconf → solvate → genion → grompp → mdrun (EM → NVT → NPT → MD) |
| **Force Fields** | AMBER99SB-ILDN, CHARMM36, GROMOS54A7, OPLS-AA/L |
| **Thermostats & Barostats** | Berendsen, V-rescale, Nose-Hoover, Parrinello-Rahman |
| **Constraints** | LINCS, SHAKE, SETTLE |
| **Long-range Electrostatics** | PME, Ewald, PPPM, Reaction Field, FMM |
| **Free Energy** | TI, FEP, BAR, MBAR, soft-core potentials |
| **Enhanced Sampling** | Replica exchange, expanded ensemble, AWH, umbrella sampling, metadynamics |
| **GPU Acceleration** | CUDA, OpenCL, SYCL, HIP, GPU-resident mode |
| **Parallelization** | Domain decomposition, MPI, OpenMP |
| **File Formats** | .gro, .top, .itp, .mdp, .tpr, .xtc, .trr, .edr, .cpt, .ndx, .xvg |
| **Advanced Methods** | QM/MM (CP2K, MiMiC), Neural Network Potentials, MTS, HMR |

---

## Related Resources

### Official

| Resource | Link |
|------|------|
| GROMACS homepage | [gromacs.org](https://www.gromacs.org) |
| Online Manual | [manual.gromacs.org](https://manual.gromacs.org/current/index.html) |
| User Guide | [manual.gromacs.org/user-guide](https://manual.gromacs.org/current/user-guide/index.html) |
| Official Tutorials | [tutorials.gromacs.org](https://tutorials.gromacs.org) |
| Source Code | [gitlab.com/gromacs/gromacs](https://gitlab.com/gromacs/gromacs) · [github.com/gromacs/gromacs](https://github.com/gromacs/gromacs) |
| Official Forum | [gromacs.bioexcel.eu](https://gromacs.bioexcel.eu) |
| Python API (gmxapi) | [manual.gromacs.org/gmxapi](https://manual.gromacs.org/current/gmxapi/index.html) |

### Third-Party

| Resource | Link |
|------|------|
| Justin Lemkul's MD Tutorials | [mdtutorials.com/gmx](http://www.mdtutorials.com/gmx) |
| GROMACS tutorials in Chinese (older version) | https://jerkwin.github.io/9999/10/31/GROMACS%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B/ | 

---

## Recommended Route

```
Official GROMACS user guide -> simulations from third-party tutorials (Justin Lemkul) -> hands-on work: (RAG lookup with this skill -> forum Q&A + checking against the official documentation) -> Loop
```

> **Core Principle**: learn by doing. For any argument from first principles, the official documentation is authoritative; this skill only speeds up convergence within the traditional RAG learning mode.



---

## Skill Changelog

- The original skill (v0.1.0) distilled only the official manual, with a focus on API lookup and on locating things in the technical manual
- The updated skill (since v0.2.0) adds some third-party tutorials, with a focus on practice, as well as material from the Chinese edition of the manual (⚠️ that edition lags behind the official English documentation; it will be updated when a newer open-source Chinese edition becomes available) 
- v0.3.0 added the GROMACS 2019.6 manual (Chinese translation of the full manual), with terminology tables covering all 40 chapters
---

<div align="center">

*Based on the GROMACS 2026.2 Reference Manual + Justin Lemkul's 8 hands-on tutorials + the GROMACS 2019.6 manual.*
*Practice first, precise down to the command and .mdp flag, fully traceable.*

[GROMACS website](https://www.gromacs.org) ·
[Online manual](https://manual.gromacs.org) ·
[Lemkul tutorials](http://www.mdtutorials.com/gmx/) ·
[User forum](https://gromacs.bioexcel.eu)

</div>
