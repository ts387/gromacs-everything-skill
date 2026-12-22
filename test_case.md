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
                                                                                                                  
  CTCF (CCCTC-binding factor, UniProt P49711) is an important transcriptional regulator containing 11 zinc fingers (ZF1-ZF10 C₂H₂, ZF11 C₂HC), about 727
  amino acids long. Each zinc finger coordinates 1 Zn²⁺ through 2 Cys and 2 His (3 Cys and 1 His in ZF11), for a total of 11 Zn²⁺.
                                                                                                                  
  ---                                                                                                             
  Why ZAFF cannot be used directly in GROMACS
                                                                                                                  
  ZAFF (Zinc Amber Force Field) is an extended parameter set for the AMBER force field; it defines the equilibrium bond lengths and force constants of the Zn coordination bonds. It is written into AMBER's
   prep and frcmod files (ZAFF.prep, ZAFF.frcmod) and can only be read by AMBER's tleap. GROMACS's pdb2gmx does not recognize the ZAFF format.
                                      
  However, an AMBER topology built with ZAFF or MCPB.py parameters can be converted to GROMACS format with ParmEd (see Option 3).
                                                                                                                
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
  │ 4      │ CHARMM36 + automatic recognition via specbond.dat        │ Medium-high │ Low-medium │ Native                │ Few Zn sites, not recommended for CTCF    │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 5      │ Virtual atom (VSite) method                              │ High        │ High       │ Native                │ Aiming for accurate coordination geometry │
  ├────────┼──────────────────────────────────────────────────────────┼─────────────┼────────────┼───────────────────────┼───────────────────────────────────────────┤
  │ 6      │ Mixed force fields (Amber protein + CHARMM nucleic acid) │ Unreliable  │ Very high  │ Risky                 │ Not recommended for beginners             │
  └────────┴──────────────────────────────────────────────────────────┴─────────────┴────────────┴───────────────────────┴───────────────────────────────────────────┘
                                                                                                                
  ---                                                                                                             
  Option 1: Pure non-bonded model (not recommended)
                                                                                                                  
  Add the 11 Zn²⁺ to the solvent as free ions and rely on non-bonded interactions to maintain the coordination.
                                                                                                                  
  Workflow (CHARMM36 is not shipped with GROMACS: download the port from the MacKerell lab website and give -ff its directory name without .ff):
  gmx pdb2gmx -f ctcf_dna.pdb -o complex.gro -ff charmm36 -water tip3p -ignh -ter                                 
  gmx editconf -f complex.gro -o newbox.gro -bt dodecahedron -d 1.0                                               
  gmx solvate -cp newbox.gro -cs spc216.gro -p topol.top -o solv.gro                                              
  gmx grompp -f ions.mdp -c solv.gro -p topol.top -o ions.tpr                                                     
  gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname NA -nname CL -neutral                               
                                                                                                                  
  Zn²⁺ is present as an independent ion; the CHARMM36 force field ships with Zn ion parameters (ZN, charge +2).
                                                                                                                  
  Problem: Zn²⁺ is not directionally restrained, so the C₂H₂ coordination geometry cannot be maintained and the ligands will quickly drift apart during the simulation. With as many as 11
  zinc fingers in CTCF, the zinc-finger structure will collapse rapidly. Do not use this.
                                                                                                                  
  ---                                                                                                           
  Option 2: CHARMM36 + manual bonds (recommended, first choice for CTCF)
                                                                                                                  
  Core idea: pdb2gmx generates the base topology → manually merge Zn into the [atoms] of the protein chain → in [bonds]
   add harmonic potentials between Zn and the coordinating atoms.
                                      
  Complete step-by-step workflow
                                      
  Step 1: PDB preprocessing
                                                                                                                
  The CTCF PDB (from an AlphaFold3 prediction or another source) needs 3 things done:
                                                                                                                
  1a. Correct the DNA atom names (CHARMM36 naming mismatch)
  The DNA atom naming in CHARMM36 differs from the standard PDB:
                                                                                                                  
  ┌───────────────────┬───────────────────┐
  │ Name in PDB file  │ CHARMM36 rtp name │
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
                                                                                                                
  Create a .arn file in the force field directory (same base name as the .rtp file with the DNA residues, e.g. na.arn for na.rtp) that defines the atom name mapping:
  ; three columns, no section header                                                                                                       
  ; residue  pdb_name  rtp_name                                                                                            
  DNA        OP1       O1P                                                                                                 
  DNA        OP2       O2P                                                                                                 
  DNA        C7        C5M                                                                                                 
                                                                                                                  
  If some atoms (such as OP3) do not exist in the rtp, simply delete them:
  grep -v " OP3" ctcf_dna.pdb > ctcf_clean.pdb                                                                    
                                                                                                                  
  1b. Merge Zn into a single chain
  CTCF has 11 Zn²⁺, which may be labeled as different residues in the PDB. Merge all Zn into one chain (Chain B) with residue numbers
  1-11, and remove the TER records in between (if the .rtp file of the force field has the residue only as ZN2, as in the March 2019 CHARMM36 port, also add the line "ZN  ZN2" to the .r2b file with the same base name):
  ATOM      1  ZN  ZN  B   1        ...  ← Zn1                                                                    
  ATOM      2  ZN  ZN  B   2        ...  ← Zn2                                                                    
  ...                                                                                                             
  ATOM     11  ZN  ZN  B  11        ...  ← Zn11                                                                   
                                                                                                                  
  1c. Rename the coordinating residues
  In C₂H₂ zinc fingers, the coordinating Cys must be deprotonated to CYM (with a -1 charge), and the coordinating His changed to HSD (H on ND1, NE2
  used for coordination, no extra charge).
                                                                                                                  
  Determine the sequence positions of the 2xCys + 2xHis (3xCys + 1xHis in ZF11) of each of the 11 zinc fingers. Taking the canonical CTCF zinc-finger arrangement as an example (confirm against your actual PDB):
                                                                                                                
  ZF1:  CysXX  CysXX  HisXX  HisXX                                                                                
  ZF2:  CysXX  CysXX  HisXX  HisXX                                                                                
  ...                                                                                                             
  ZF11: CysXX  CysXX  HisXX  CysXX                                                                                
                                                                                                                  
  Change the names of these residues in the PDB (CYS → CYM, HIS → HSD).
                                                                                                                  
  1d. Terminus selection
  When running pdb2gmx you need to select the terminus types interactively:
  - Protein N-term: NH3+
  - Protein C-term: COO-
  - DNA 5': 5PHO                                                                                                  
  - DNA 3': 3TER                                                                                                  
                                                                                                                  
  Step 2: Generate the base topology (replace charmm36 by the directory name of your CHARMM36 port without .ff)
                                                                                                                  
  gmx pdb2gmx -f ctcf_clean.pdb -o complex.gro -p topol.top \                                                     
    -ff charmm36 -water tip3p -ignh -ter                                                                          
                                                                                                                  
  At this point the 11 Zn are in a separate Ion_chain_B and are not bonded to the protein.
                                                                                                                  
  Step 3: Add the Zn atoms to the protein topology
                                                                                                                
  Open topol_Protein_chain_A.itp and add 11 Zn atoms at the end of [ atoms ]. Assuming the protein originally has N atoms:
                                                                                                                
  ; atom numbers start from N+1
  N+1    ZN    306   ZN    ZN     1   2.0                                                                         
  N+2    ZN    307   ZN    ZN     1   2.0                                                                         
  ...                                                                                                             
  N+11   ZN    316   ZN    ZN     1   2.0                                                                         
                                                                                                                  
  Step 4: Determine the coordinating atom numbers
                                                                                                                  
  11 zinc fingers × 4 coordinating atoms = 44 coordination bonds. You need to find the number of each coordinating atom in [ atoms ]:
                                                                                                                
  grep "CYM" topol_Protein_chain_A.itp | grep "SG"   # 23 Cys SG
  grep "HSD" topol_Protein_chain_A.itp | grep "NE2"  # 21 His NE2
                                                                                                                  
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
  # list the residue numbers of the Zn ions in the PDB
  grep "ZN" ctcf.pdb | awk '{print $6}'  # residue number
  - Then measure the distances with VMD/PyMOL and take the average.
  - kb (force constant): the empirical value 50000 kJ/mol/nm² is approximately ~120 kcal/mol/Å² and is widely used in zinc-finger simulations.
  - Difference between funct 1 and 6:
    - type 1: harmonic bond V = 0.5 * kb * (r - b0)²; requires b0, kb (a chemical bond, so grompp generates exclusions from it)
    - type 6: harmonic potential V = 0.5 * kb * (r - b0)²; requires b0, kb (not a chemical bond, so no exclusions are generated; neither type adds angle terms). Type 6 is recommended.
                                                                                                                  
  ▎ Detailed explanation of bond type 1 vs 6: both are harmonic potentials V = 0.5 * kb * (r - b0)², but type 1 is a standard bond (grompp generates the exclusions from it),
  ▎ whereas type 6 is an "extra bond" or third-party bond (does not take part in the exclusion list). With type 1, the non-bonded interactions between Zn and its ligands are excluded automatically,
  ▎ while with type 6 they stay on unless you list the pairs in [ exclusions ].
                                                                                                                  
  Step 6: Modify the main topology topol.top
                                                                                                                  
  - #include "topol_Ion_chain_B.itp"                                                                              
  ...                                                                                                             
  [ molecules ]                                                                                                   
  - Ion_chain_B   1    ; delete this line
    Protein_chain_A  1  ; Zn has been merged into the protein
    DNA_chain_K      1                                                                                            
    DNA_chain_L      1                                                                                            
                                                                                                                  
  The [ atomtypes ] parameters of ZN are not in topol_Ion_chain_B.itp; they come with the force field (ffnonbonded.itp, included by forcefield.itp).
                                                                                                                  
  Step 7: Correct the coordinate file
                                                                                                                
  The atoms in complex.gro need to be reordered: move the coordinates of the 11 Zn from the end of the file to right after the protein atoms.
                                                                                                                
  # process the gro file with a script
  # order: Protein_A atoms (including the newly added Zn) → DNA_K → DNA_L
                                                                                                                  
  Step 8: Verify topology consistency
                                                                                                                  
  gmx grompp -f em.mdp -c complex.gro -p topol.top -o em.tpr                                                      
                                                                                                                  
  If there are no errors, the topology is ready.
                                                                                                                  
  Step 9: Standard MD workflow
                                                                                                                
  # solvation
  gmx editconf -f complex.gro -o newbox.gro -bt dodecahedron -d 1.0                                                    
  gmx solvate -cp newbox.gro -cs spc216.gro -p topol.top -o solv.gro                                              
  gmx grompp -f ions.mdp -c solv.gro -p topol.top -o ions.tpr
  gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname NA -nname CL -neutral                               
                                                                                                                  
  # EM                                                                                                            
  gmx grompp -f em.mdp -c solv_ions.gro -p topol.top -o em.tpr                                                    
  gmx mdrun -v -deffnm em                                                                                         
                                                                                                                  
  # index file with a merged group Protein_DNA (e.g. 1 | 13, then q; check the group numbers)
  gmx make_ndx -f em.gro -o prot_dna_index.ndx

  # NVT equilibration (with position restraints)
  gmx grompp -f nvt.mdp -c em.gro -r em.gro -p topol.top -o nvt.tpr \                                             
    -n prot_dna_index.ndx                                                                                         
  gmx mdrun -deffnm nvt                                                                                           
                                                                                                                  
  # NPT equilibration
  gmx grompp -f npt.mdp -c nvt.gro -t nvt.cpt -r nvt.gro \                                                        
    -p topol.top -o npt.tpr -n prot_dna_index.ndx                                                                 
  gmx mdrun -v -deffnm npt                                                                                        
                                                                                                                  
  # production MD
  gmx grompp -f md.mdp -c npt.gro -t npt.cpt -p topol.top -o md.tpr -n prot_dna_index.ndx                                               
  gmx mdrun -v -deffnm md -nb gpu                                                                                 
                                                                                                                  
  MDP parameter highlights
                                                                                                                  
  em.mdp:                                                                                                         
  integrator = steep                                                                                            
  nsteps     = 50000                                                                                              
                                                                                                                  
  nvt.mdp (equilibration):
  define = -DPOSRES                                                                                  
  integrator = md                                                                                                 
  dt = 0.002                                                                                                      
  nsteps = 50000  ; 100 ps                                                                                        
  tcoupl = V-rescale                                                                                              
  tc-grps = Protein_DNA Water_and_ions                                                                            
  ref_t = 310 310                                                                                                     
  pcoupl = no                                                                                                     
  constraints = h-bonds                                                                                           
                                                                                                                  
  md.mdp (production):
  integrator = md                                                                                                 
  dt = 0.002                                                                                                      
  nsteps = 100000000  ; 200 ns                                                                                    
  tcoupl = Nose-Hoover                                                                                            
  tc-grps = Protein_DNA Water_and_ions                                                                            
  ref_t = 310 310                                                                                                     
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
                                                                                                                
  # Step 1: prepare the PDB (each zinc finger + Zn must be extracted separately, with all hydrogen atoms added)
  # Step 2: write the MCPB.py input file, here ctcf_zf1.in
  original_pdb ctcf_zf1.pdb
  group_name ctcf_zf1
  # ion_ids is the atom number of Zn in ctcf_zf1.pdb
  ion_ids 450
  # made with: metalpdb2mol2.py -i ZN.pdb -o ZN.mol2 -c 2
  ion_mol2files ZN.mol2
  software_version g16
  force_field ff14SB
  water_model tip3p

  # Step 3: MCPB.py generates the Zn coordination parameters, one step per run
  MCPB.py -i ctcf_zf1.in -s 1
  # run the Gaussian inputs written by step 1 (B3LYP/6-31G*): small_opt, small_fc, large_mk
  # and make ctcf_zf1_small_opt.fchk with formchk
  MCPB.py -i ctcf_zf1.in -s 2   # Seminario method; -s 2e is the empirical method without the small-model QM runs
  MCPB.py -i ctcf_zf1.in -s 3   # RESP charges
  MCPB.py -i ctcf_zf1.in -s 4   # writes ctcf_zf1_tleap.in
  tleap -s -f ctcf_zf1_tleap.in # saves ctcf_zf1_dry.prmtop and ctcf_zf1_dry.inpcrd                                                    
                                                                                                                  
  For the 11 zinc fingers of CTCF, MCPB.py must be run separately for each one (because the coordination environment around each Zn is slightly different).
                                                                                                                  
  Phase 2: Convert to GROMACS with ParmEd
                                      
  python -c "import parmed as pmd; a = pmd.load_file('ctcf_zf1_dry.prmtop', 'ctcf_zf1_dry.inpcrd'); a.save('zf1.top'); a.save('zf1.gro')"                                          
                                                                                                                  
  Do this for the fragments generated for all 11 zinc fingers, then manually assemble them into the topology of the full protein.
                                                                                                                  
  Phase 3: Merge + standard GROMACS workflow
                                                                                                                
  Merge the topologies of the 11 zinc-finger fragments with the DNA topology, then continue as in Steps 8-9 of Option 2.
                                                                                                                
  Advantages: b0 and kb for the Zn coordination come from QM calculations, with publication-grade credibility.
  Disadvantages: 11 zinc fingers × MCPB.py = a lot of work, and AMBER + Gaussian are required.
                                                                                                                  
  ---                                                                                                           
  Option 4: CHARMM36 + automatic recognition via specbond.dat (least effort)
                                                                                                                  
  pdb2gmx can recognize links between metals and coordinating residues with specbond.dat, which is shipped with GROMACS (share/top) and has no entries for Zn; you have to add them. If the Zn in the PDB
  is named properly and the distances are suitable, pdb2gmx can then create the Zn-Cys/His bonds automatically.
                                      
  # prerequisite: every Zn-ligand distance in the PDB is within 10% of the length given in specbond.dat
  # CYS must be renamed to CYM, HIS to HSD
  # Zn keeps its own chain ID, stands right after the protein chain and is merged with it (answer y for this pair only)
                                                                                                                  
  gmx pdb2gmx -f ctcf_prepared.pdb -o complex.gro -p topol.top \                                                  
    -ff charmm36 -water tip3p -ignh -ter -merge interactive                                                                          
                                                                                                                  
  Rules for Zn to add to a copy of specbond.dat in the working directory (raise the number of entries in its first line by 2; the last two columns are .rtp names):
  CYM  SG   1  ZN  ZN  4  0.23  CYM  ZN2                                                                                      
  HSD  NE2  1  ZN  ZN  4  0.21  HSD  ZN2                                                                                      
                                                                                                                  
  But for a system with 11 Zn, a single distance that is off by more than 10% leaves a bond missing. Check that all 44 Zn-ligand bonds are in [ bonds ].
                                                                                                                  
  Why this is not recommended for CTCF: all 44 Zn-ligand distances in the starting structure must be within 10% of the lengths in specbond.dat, so with 11 Zn
  any ligand outside that range is left without its bond.
                                                                                                                  
  ---                                                                                                           
  Option 5: Virtual atom (VSite) method
                                                                                                                  
  Distribute the mass of Zn over the 4 coordinating atoms; Zn itself becomes a massless virtual site, constrained to the center of geometry of the 4
  coordinating atoms. This alone does not allow a larger time step: 5 fs also needs virtual sites for the hydrogens (pdb2gmx -vsite hydrogens).
                                                                                                                
  Disadvantages: the topology has to be edited by hand to add a [ virtual_sitesn ] entry for every Zn and to move its mass to the coordinating CYM and HSD atoms. This is a lot of work and is not suitable for
  the 11 zinc fingers of CTCF.
                                                                                                                  
  ---                                                                                                             
  Special considerations for CTCF
                                                                                                                  
  1. How to determine the coordinating residues of the 11 zinc fingers
                                                                                                                  
  ZF3-ZF7 of CTCF bind the core of its canonical DNA target sequence (e.g. CCCTC). The best way is to take from UniProt or the literature the Cys/His
  positions of each zinc finger, and to check them against the Zn distances in the PDB:
                                                                                                                  
  # analyze the distances from Zn to Cys SG / His NE2 in the PDB with MDAnalysis or BioPython
  import MDAnalysis as mda                                                                                        
  u = mda.Universe("ctcf.pdb")                                                                                    
  zn = u.select_atoms("resname ZN")                                                                               
  for z in zn:                                                                                                    
      sg = u.select_atoms(f"resname CYS CYM and name SG and around 3.0 index {z.index}")                                                
      ne2 = u.select_atoms(f"resname HIS HSD HSE and name NE2 and around 3.0 index {z.index}")                                              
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
  │ His (not coordinating)      │ HSD/HSE by H-bonding    │ 0      │ Keep the default                     │
  └─────────────────────────────┴─────────────────────────┴────────┴──────────────────────────────────────┘
                                                                                                                
  3. System size
                                                                                                                
  CTCF (727 aa) + 11 Zn + DNA (~20 bp ≈ 1300 atoms):
  - Total number of atoms ~11400 (protein) + ~1300 (DNA) + 11 (Zn) + ~80000 (water, ions)
  - ~100,000 atoms, suitable for GPU simulation
                                                                                                                
  4. Thermodynamic temperature
                                                                                                                  
  Zinc-finger proteins are usually simulated at 310 K. Note, however, that the DNA-binding specificity of CTCF is temperature-sensitive; start with 310 K and analyze the RMSF to see whether the zinc fingers are stable.
                                                                                                                  
  5. Whether to keep the regions outside the zinc fingers
                                                                                                                
  The N-terminus of CTCF has a ~265 aa non-zinc-finger region (including some dimerization function), and the C-terminus also has a ~150 aa non-zinc-finger region. Simulation recommendations:
  - Simulate only the zinc-finger array (~ZF1-11, ~265-580 aa)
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
  │ Can be tried    │ Option 4 (specbond)                │ But Zn entries must be added and all 44 distances must match │
  └─────────────────┴────────────────────────────────────┴──────────────────────────────────────────────────────────────┘

```
