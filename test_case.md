# Test case
> ⚠️ For reference only. To reiterate, this skill is only meant to speed up RAG convergence and offer ideas (breadth); its output needs to be checked against official authoritative sources and corrected

User      ❯ 

```python 
/gromacs I have 1 CTCF protein + coordinated zn metal ions + a DNA sequence on hand, how do I simulate it? It seems ZAFF can't be used in gromacs?
```

Skill     ❯
```python
 ---                                                                                                           
  Complete simulation plan for CTCF + Zn²⁺ + DNA in GROMACS
                                                                                                                  
  Background
                                                                                                                  
  CTCF (CCCTC-binding factor, UniProt P49711) is an important transcriptional regulator containing 11 C₂H₂ zinc fingers, about 727
  amino acids long. Each zinc finger coordinates 1 Zn²⁺ through 2 Cys and 2 His, for a total of 11 Zn²⁺.
                                                                                                                  
  ---                                                                                                             
  Why ZAFF cannot be used directly in GROMACS
                                                                                                                  
  ZAFF (Zinc Amber Force Field) is an extended parameter set for the AMBER force field; it defines the equilibrium bond lengths and force constants of the Zn coordination bonds. It is written into AMBER's
   leaprc and frcmod files and can only be read by AMBER's tleap. GROMACS's pdb2gmx does not recognize the ZAFF format.
                                      
  However, the ZAFF parameters can get into GROMACS by an indirect route (Option 3).
                                                                                                                
  ---                                                                                                             
  Overview of the options
                                                                                                                  
  ┌────────┬──────────────────────────────────────────────────────────┬─────────────┬────────────┬───────────────────────┬───────────────────────────────────────────┐
  │ Option │                           Name                           │   Accuracy  │   Effort   │ GROMACS compatibility │              Best suited for              │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 1      │ Pure non-bonded model                                    │ Low         │ Low        │ Native                │ Quick tests                               │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 2      │ CHARMM36 + manual bonds                                  │ Medium-high │ Medium     │ Native                │ Routine simulations, recommended          │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 3      │ MCPB.py → ParmEd conversion                              │ High        │ High       │ Needs conversion      │ Publication-grade accuracy                │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 4      │ CHARMM36 + automatic recognition via specbond.dat        │ Medium-high │ Low-medium │ Native                │ CTCF 11 ZFs, recommended                  │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 5      │ Virtual atom (VSite) method                              │ High        │ High       │ Native                │ Aiming for accurate coordination geometry │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 6      │ Mixed force fields (Amber protein + CHARMM nucleic acid) │ High        │ Very high  │ Risky                 │ Not recommended for beginners             │
  └────────┴──────────────────────────────────────────────────────────┴─────────────┴────────────┴───────────────────────┴───────────────────────────────────────────┘
                                                                                                                
  ---                                                                                                             
  Option 1: Pure non-bonded model (not recommended)
                                                                                                                  
  Add the 11 Zn²⁺ to the solvent as free ions and rely on non-bonded interactions to maintain the coordination.
                                                                                                                  
  Workflow:
  gmx pdb2gmx -f ctcf_dna.pdb -o complex.gro -ff charmm36 -water tip3p -ignh -ter                                 
  gmx editconf -f complex.gro -o newbox.gro -bt dodecahedron -d 1.0                                               
  gmx solvate -cp newbox.gro -cs spc216.gro -p topol.top -o solv.gro                                              
  gmx grompp -f ions.mdp -c solv.gro -p topol.top -o ions.tpr                                                     
  gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname NA -nname CL -neutral                               
                                                                                                                  
  Zn²⁺ is present as an independent ion; the CHARMM36 force field ships with Zn ion parameters (ZN, charge +2).
                                                                                                                  
  Problem: Zn²⁺ is not directionally restrained, so the C₂H₂ coordination geometry cannot be maintained and the ligands will quickly drift apart during the simulation. With as many as 11
  zinc fingers in CTCF, the zinc-finger structure will collapse rapidly. Do not use this.
                                                                                                                  
  ---                                                                                                           
  Option 2: CHARMM36 + manual bonds (recommended, first choice for CTCFe)
                                                                                                                  
  Core idea: pdb2gmx generates the base topology → manually merge Zn into the [atoms] of the protein chain → in [bonds]
   add harmonic potentials between Zn and the coordinating atoms.
                                      
  Complete step-by-step workflow
                                      
  Step 1: PDB preprocessing
                                                                                                                
  The CTCF PDB (from an AlphaFold3 prediction or another source) needs 3 things done:
                                                                                                                
  1a. Correct the DNA atom names (CHARMM36 naming mismatch)
  The DNA residue naming in CHARMM36 differs from the standard PDB:
                                                                                                                  
  ┌───────────────────┬───────────────────┐
  │ Standard PDB name │ CHARMM36 rtp name │
  ├───────────────────┼───────────────────┤
  │ OP1               │ O1P               │
  ├───────────────────┼───────────────────┤
  │ OP2               │ O2P               │
  ├───────────────────┼───────────────────┤
  │ C7 (DT)           │ C5M               │
  ├───────────────────┼───────────────────┤
  │ O3* / O3'         │ O3'               │
  ├───────────────────┼───────────────────┤
  │ H2'1              │ H2'               │
  ├───────────────────┼───────────────────┤
  │ H2'2              │ H2''              │
  ├───────────────────┼───────────────────┤
  │ H5'1              │ H5'               │
  ├───────────────────┼───────────────────┤
  │ H5'2              │ H5''              │
  └───────────────────┴───────────────────┘
                                                                                                                
  Create a na.arn file in the force field directory that defines the atom name mapping:
  [ ARN ]                                                                                                       
  ; pdb_name  rtp_name                                                                                            
  OP1         O1P                                                                                                 
  OP2         O2P                                                                                                 
  C7          C5M                                                                                                 
                                                                                                                  
  If some atoms (such as OP3) do not exist in the rtp, simply delete them:
  grep -v " OP3" ctcf_dna.pdb > ctcf_clean.pdb                                                                    
                                                                                                                  
  1b. Merge Zn into a single chain
  CTCF has 11 Zn²⁺, which may be labeled as different residues in the PDB. Merge all Zn into one chain (Chain B) with residue numbers
  1-11, and remove the TER records in between:
  ATOM      1  ZN  ZN  B   1        ...  ← Zn1                                                                    
  ATOM      2  ZN  ZN  B   2        ...  ← Zn2                                                                    
  ...                                                                                                             
  ATOM     11  ZN  ZN  B  11        ...  ← Zn11                                                                   
                                                                                                                  
  1c. Rename the coordinating residues
  In C₂H₂ zinc fingers, the coordinating Cys must be deprotonated to CYM (with a -1 charge), and the coordinating His changed to HSD (H on ND1, NE2
  used for coordination, no extra charge).
                                                                                                                  
  Determine the sequence positions of the 2xCys + 2xHis of each of the 11 zinc fingers. Taking the canonical CTCF zinc-finger arrangement as an example (confirm against your actual PDB):
                                                                                                                
  ZF1:  CysXX  CysXX  HisXX  HisXX                                                                                
  ZF2:  CysXX  CysXX  HisXX  HisXX                                                                                
  ...                                                                                                             
  ZF11: CysXX  CysXX  HisXX  HisXX                                                                                
                                                                                                                  
  Change the names of these residues in the PDB (CYS → CYM, HIS → HSD).
                                                                                                                  
  1d. Terminus selection
  When running pdb2gmx you need to select the terminus types interactively:
  - Protein N-term: NH3+
  - Protein C-term: COO-
  - DNA 5': 5PHO                                                                                                  
  - DNA 3': 3TER                                                                                                  
                                                                                                                  
  Step 2: Generate the base topology
                                                                                                                  
  gmx pdb2gmx -f ctcf_clean.pdb -o complex.gro -p topol.top \                                                     
    -ff charmm36 -water tip3p -ignh -ter                                                                          
                                                                                                                  
  At this point the 11 Zn are in a separate Ion_chain_B and are not bonded to the protein.
                                                                                                                  
  Step 3: Add the Zn atoms to the protein topology
                                                                                                                
  Open topol_Protein_chain_A.itp and add 11 Zn atoms at the end of [ atoms ]. Assuming the protein originally has N atoms:
                                                                                                                
  ; atom numbers start from N+1
  N+1    ZN    306   ZN    ZN1    1   2.0                                                                         
  N+2    ZN    307   ZN    ZN2    1   2.0                                                                         
  ...                                                                                                             
  N+11   ZN    316   ZN    ZN11   1   2.0                                                                         
                                                                                                                  
  Step 4: Determine the coordinating atom numbers
                                                                                                                  
  11 zinc fingers × 4 coordinating atoms = 44 coordination bonds. You need to find the number of each coordinating atom in [ atoms ]:
                                                                                                                
  grep "CYM" topol_Protein_chain_A.itp | grep "SG"   # 22 Cys SG
  grep "HSD" topol_Protein_chain_A.itp | grep "NE2"  # 22 His NE2
                                                                                                                  
  Step 5: Add the coordination bonds in [ bonds ]
                                                                                                                  
  At the end (or beginning) of the [ bonds ] section, add the 44 coordination bonds. Use bond type 6 (harmonic potential):
                                      
  [ bonds ]                                                                                                       
  ; using bond type 6: funct=6, parameters are b0(nm) and kb(kJ/mol/nm^2)
  ; Zn_idx  Ligand_idx  funct  b0       kb                                                                        
  N+1       SG1_idx     6      0.235   50000  ; ZF1 Zn - Cys SG                                                   
  N+1       SG2_idx     6      0.235   50000  ; ZF1 Zn - Cys SG                                                   
  N+1       NE2_1_idx   6      0.210   50000  ; ZF1 Zn - His NE2                                                  
  N+1       NE2_2_idx   6      0.210   50000  ; ZF1 Zn - His NE2                                                  
  N+2       ...         ...    ...     ...    ; ZF2                                                               
  ...       ...         ...    ...     ...                                                                        
                                                                                                                  
  Notes on the parameter sources:
  - b0 (equilibrium bond length): empirical values Zn-SG ≈ 0.235 nm, Zn-NE2 ≈ 0.210 nm. For more accurate values, measure the actual distances in the initial PDB structure and take the average:
  # measure the distances from Zn to the coordinating atoms in the PDB
  grep "ZN" ctcf.pdb | awk '{print $6}'  # residue number
  - Or measure with VMD/PyMOL and take the average.
  - kb (force constant): the empirical value 50000 kJ/mol/nm² is approximately ~120 kcal/mol/Å² and is widely used in zinc-finger simulations.
  - Difference between funct 1 and 6:
    - type 1: harmonic bond V = 0.5 * kb * (r - b0)²; requires b0, kb (but also needs angle parameters)
    - type 6: restraint potential + harmonic bond V = 0.5 * kb * (r - b0)²; requires only b0, kb, with no need for angle parameters. Type 6 is recommended.
                                                                                                                  
  ▎ Detailed explanation of bond type 1 vs 6: both are harmonic potentials V = 0.5 * kb * (r - b0)², but type 1 is a standard bond (takes part in 1-3 exclusions),
  ▎ whereas type 6 is an "extra bond" or third-party bond (does not take part in the exclusion list). For Zn coordination across residues, type 1 requires manual handling of the [exclusions],
  ▎ while type 6 handles this automatically and is therefore safer and simpler.
                                                                                                                  
  Step 6: Modify the main topology topol.top
                                                                                                                  
  - #include "topol_Ion_chain_B.itp"                                                                              
  ...                                                                                                             
  [ molecules ]                                                                                                   
  - Ion_chain_B   1    ; delete this line
    Protein_chain_A  1  ; Zn has been merged into the protein
    DNA_chain_K      1                                                                                            
    DNA_chain_L      1                                                                                            
                                                                                                                  
  You also need to keep the [ atomtypes ] parameters of ZN that were originally referenced in topol_Ion_chain_B.itp.
                                                                                                                  
  Step 7: Correct the coordinate file
                                                                                                                
  The atoms in complex.gro need to be reordered: move the coordinates of the 11 Zn from the end of the file to right after the protein atoms.
                                                                                                                
  # process the gro file with a script
  # order: Protein_A atoms (including the newly added Zn) → DNA_K → DNA_L
                                                                                                                  
  Step 8: Verify topology consistency
                                                                                                                  
  gmx grompp -f em.mdp -c complex.gro -p topol.top -o em.tpr                                                      
                                                                                                                  
  If there are no errors, the topology is ready.
                                                                                                                  
  Step 9: Standard MD workflow
                                                                                                                
  # solvation
  gmx editconf -f em.gro -o newbox.gro -bt dodecahedron -d 1.0                                                    
  gmx solvate -cp newbox.gro -cs spc216.gro -p topol.top -o solv.gro                                              
  gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname NA -nname CL -neutral                               
                                                                                                                  
  # EM                                                                                                            
  gmx grompp -f em.mdp -c solv_ions.gro -p topol.top -o em.tpr                                                    
  gmx mdrun -v -deffnm em                                                                                         
                                                                                                                  
  # NVT equilibration (with position restraints)
  gmx grompp -f nvt.mdp -c em.gro -r em.gro -p topol.top -o nvt.tpr \                                             
    -n prot_dna_index.ndx                                                                                         
  gmx mdrun -deffnm nvt                                                                                           
                                                                                                                  
  # NPT equilibration
  gmx grompp -f npt.mdp -c nvt.gro -t nvt.cpt -r nvt.gro \                                                        
    -p topol.top -o npt.tpr -n prot_dna_index.ndx                                                                 
  gmx mdrun -v -deffnm npt                                                                                        
                                                                                                                  
  # production MD
  gmx grompp -f md.mdp -c npt.gro -t npt.cpt -p topol.top -o md.tpr                                               
  gmx mdrun -v -deffnm md -nb gpu                                                                                 
                                                                                                                  
  MDP parameter highlights
                                                                                                                  
  em.mdp:                                                                                                         
  integrator = steep                                                                                            
  nsteps     = 50000                                                                                              
                                                                                                                  
  nvt.mdp (equilibration):
  define = -DPOSRES -DPOSRES_DNA                                                                                  
  integrator = md                                                                                                 
  dt = 0.002                                                                                                      
  nsteps = 50000  ; 100 ps                                                                                        
  tcoupl = V-rescale                                                                                              
  tc-grps = Protein_DNA Water_and_ions                                                                            
  ref_t = 310                                                                                                     
  pcoupl = no                                                                                                     
  constraints = h-bonds                                                                                           
                                                                                                                  
  md.mdp (production):
  integrator = md                                                                                                 
  dt = 0.002                                                                                                      
  nsteps = 100000000  ; 200 ns                                                                                    
  tcoupl = Nose-Hoover                                                                                            
  tc-grps = Protein_DNA Water_and_ions                                                                            
  ref_t = 310                                                                                                     
  pcoupl = Parrinello-Rahman                                                                                      
  pcoupltype = isotropic                                                                                          
  ref_p = 1.0                                                                                                     
  tau_p = 5.0                                                                                                     
  constraints = h-bonds                                                                                           
                                                                                                                  
  ---                                                                                                             
  Option 3: MCPB.py + ParmEd conversion (most rigorous)
                                                                                                                  
  Take this route if you want the Zn coordination parameters to come from quantum chemical calculations rather than manual estimates.
                                                                                                                  
  Full workflow
                                                                                                                  
  Phase 1: Generate the parameters with MCPB.py in AMBER
                                                                                                                
  # Step 1: prepare the PDB (each zinc finger + Zn must be extracted separately)
  # Step 2: load the AMBER force field + ZAFF with tleap
  tleap -f ZAFF/leaprc.zaff                                                                                       
  source leaprc.protein.ff14SB                                                                                    
  source leaprc.DNA.OL15                                                                                          
  mol = loadpdb ctcf_zf1.pdb                                                                                      
  # ... process each zinc finger separately
  saveamberparm mol ctcf_zf1.prmtop ctcf_zf1.inpcrd                                                               
  quit                                                                                                            
                                                                                                                  
  # Step 3: MCPB.py generates the Zn coordination parameters
  MCPB.py -i ctcf_zf1.pdb -s 1 -s 2  # semi-empirical method
  # or use Gaussian for QM optimization:
  MCPB.py -i ctcf_zf1.pdb --qm_method B3LYP --basis_set 6-31G*                                                    
                                                                                                                  
  For the 11 zinc fingers of CTCF, MCPB.py must be run separately for each one (because the coordination environment around each Zn is slightly different).
                                                                                                                  
  Phase 2: Convert to GROMACS with ParmEd
                                      
  parmed -p ctcf_zf1.prmtop -c ctcf_zf1.inpcrd --gromacs zf1.top zf1.gro                                          
                                                                                                                  
  Do this for the fragments generated for all 11 zinc fingers, then manually assemble them into the topology of the full protein.
                                                                                                                  
  Phase 3: Merge + standard GROMACS workflow
                                                                                                                
  Merge the topologies of the 11 zinc-finger fragments with the DNA topology, then continue as in Steps 8-9 of Option 2.
                                                                                                                
  Advantages: b0 and kb for the Zn coordination come from QM calculations, with publication-grade credibility.
  Disadvantages: 11 zinc fingers × MCPB.py = a lot of work, and AMBER + Gaussian are required.
                                                                                                                  
  ---                                                                                                           
  Option 4: CHARMM36 + automatic recognition via specbond.dat (least effort)
                                                                                                                  
  The specbond.dat shipped with the CHARMM36 force field can automatically recognize links between metals and coordinating residues. If the Zn in the PDB
  is named properly and the distances are suitable, pdb2gmx can create the Zn-Cys/His bonds automatically.
                                      
  # prerequisite: Zn is within a reasonable distance in the PDB (< 2.5 Å)
  # CYS must be renamed to CYM, HIS to HSD
  # Zn is placed in the protein chain (not in a separate chain)
                                                                                                                  
  gmx pdb2gmx -f ctcf_prepared.pdb -o complex.gro -p topol.top \                                                  
    -ff charmm36 -water tip3p -ignh -ter                                                                          
                                                                                                                  
  specbond.dat contains default recognition rules for Zn:
  ZN    SG  CYS   0.26  0.23                                                                                      
  ZN    NE2 HIS   0.26  0.21                                                                                      
                                                                                                                  
  But for a system with 11 Zn, the automatic recognition in pdb2gmx often fails or produces duplicates. You need to modify specbond.dat manually and test it.
                                                                                                                  
  Why this is not recommended for CTCF: the pdb2gmx deduplication logic for multiple identical metal ions is triggered when there is >1 Zn, so with 11 Zn
  problems are almost certain.
                                                                                                                  
  ---                                                                                                           
  Option 5: Virtual atom (VSite) method
                                                                                                                  
  Distribute the mass of Zn over the 4 coordinating atoms; Zn itself becomes a massless virtual site, constrained to the center of geometry of the 4
  coordinating atoms. This method allows a large time step of 5 fs.
                                                                                                                
  Disadvantages: aminoacids.rtp of CHARMM36 has to be modified to add virtual sites for every coordinating CYM and HSD. This is a lot of work and is not suitable for
  the 11 zinc fingers of CTCF.
                                                                                                                  
  ---                                                                                                             
  Special considerations for CTCF
                                                                                                                  
  1. How to determine the coordinating residues of the 11 zinc fingers
                                                                                                                  
  The 11 zinc fingers of CTCF bind to its canonical DNA target sequence (e.g. CCCTC). This is the best way to determine, from UniProt or the literature, the Cys/His
  positions of each zinc finger:
                                                                                                                  
  # analyze the distances from Zn to Cys SG / His NE2 in the PDB with MDAnalysis or BioPython
  import MDAnalysis as mda                                                                                        
  u = mda.Universe("ctcf.pdb")                                                                                    
  zn = u.select_atoms("resname ZN")                                                                               
  for z in zn:                                                                                                    
      sg = u.select_atoms(f"around 3.0 (resname CYM and name SG)")                                                
      ne2 = u.select_atoms(f"around 3.0 (resname HSD and name NE2)")                                              
      print(f"{z} → SG: {sg.resids}, NE2: {ne2.resids}")                                                          
                                                                                                                  
  2. Protonation states of the coordinating residues
                                                                                                                  
  ┌─────────────────────────────┬─────────────────────────┬────────┬──────────────────────────────────────┐
  │           Residue           │          State          │ Charge │                Notes                 │
  ├─────────────────────────────┼─────────────────────────┼────────┼──────────────────────────────────────┤
  │ Cys (coordinating)          │ CYM (deprotonated)      │ -1     │ SH → S⁻ is needed to coordinate Zn²⁺ │
  ├─────────────────────────────┼─────────────────────────┼────────┼──────────────────────────────────────┤
  │ Cys (non-coordinating)      │ CYS                     │ 0      │ Keep as is                           │
  ├─────────────────────────────┼─────────────────────────┼────────┼──────────────────────────────────────┤
  │ His (coordinating, via NE2) │ HSD (H on ND1)          │ 0      │ NE2 is free to coordinate Zn²⁺       │
  ├─────────────────────────────┼─────────────────────────┼────────┼──────────────────────────────────────┤
  │ His (coordinating, via ND1) │ HSE (H on NE2)          │ 0      │ ND1 is free to coordinate Zn²⁺       │
  ├─────────────────────────────┼─────────────────────────┼────────┼──────────────────────────────────────┤
  │ His (not coordinating)      │ HSD/HSE depending on pH │ 0      │ Keep the default                     │
  └─────────────────────────────┴─────────────────────────┴────────┴──────────────────────────────────────┘
                                                                                                                
  3. System size
                                                                                                                
  CTCF (727 aa) + 11 Zn + DNA (~20 bp ≈ 1300 atoms):
  - Total number of atoms ~15000 (protein) + ~1300 (DNA) + 11 (Zn) + ~80000 (water, ions)
  - ~100,000 atoms, suitable for GPU simulation
                                                                                                                
  4. Thermodynamic temperature
                                                                                                                  
  Zinc-finger proteins are usually simulated at 310 K. Note, however, that the DNA-binding specificity of CTCF is temperature-sensitive; start with 310 K and analyze the RMSF to see whether the zinc fingers are stable.
                                                                                                                  
  5. Whether to keep the SCAN/KRAB domains
                                                                                                                
  The N-terminus of CTCF has a ~220 aa non-zinc-finger region (including some dimerization function), and the C-terminus also has a ~90 aa non-zinc-finger region. Simulation recommendations:
  - Simulate only the zinc-finger array (~ZF1-11, ~250-680 aa)
  - Remove the intrinsically disordered regions at both ends to reduce the system size
                                                                                                                
  ---                                                                                                             
  Summary of recommended options
                                                                                                                  
  ┌─────────────────┬────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
  │     Priority    │               Option               │                            Reason                            │
  ├─────────────────┼────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ First choice    │ Option 2 (CHARMM36 + manual bonds) │ For CTCF only the coordination list needs to be changed      │
  ├─────────────────┼────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Second choice   │ Option 3 (MCPB.py conversion)      │ Worth the effort when publication-grade accuracy is needed   │
  ├─────────────────┼────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Not recommended │ Option 1 (non-bonded)              │ The coordination of the 11 Zn will definitely fall apart     │
  ├─────────────────┼────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
  │ Can be tried    │ Option 4 (specbond)                │ But the pdb2gmx multi-Zn deduplication bug cannot be avoided │
  └─────────────────┴────────────────────────────────────┴──────────────────────────────────────────────────────────────┘

```
