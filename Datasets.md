# Datasets

## Dataset #1
The default dataset is a small 500-frame trajectory of a single chain of 15 alanine residues. It normally loads at startup; builds configured with `VIAMD_ENABLE_DEFAULT_DATASET=OFF` omit it. In that case, download and open [1ALA-500.pdb](https://raw.githubusercontent.com/mathieulinares/viamd/docu/datasets/1ALA-500.pdb).

## Dataset #2
This dataset consists of an aspirin ligand being pulled out of its specific binding to Phospholipase A2. The dynamic was performed from the crystal structure (1OXR) of the complex.[1] In this dynamic a biased potential was applied to pull the molecule out of pocket. This trajectory has been obtain with GROMACS[2] using the Amber force-field[3]. This trajectory was produced for pedagogical purpose. It is available to download from the provided [link](https://drive.google.com/drive/folders/1UkJ0Aeu8Z91gFymqKp_cZ9j004n7lWgC?usp=sharing). A edr file is also provided.

## Dataset #3
This non-biased molecular dynamic simulation illustrates the binding of a pentameric oligothiophene used for the detection of amyloid-β(1–42), responsible for Alzheimer’s disease.[4] It is available to download from the provided [link](https://drive.google.com/drive/folders/10Jx_90a15QQfIE0AMzxE3mj_lUQtTp0z?usp=sharing).

## Dataset #4
This simulation shows sodium ions passing though a membrane under an electric field. The dataset is available following the [link](https://drive.google.com/drive/folders/16dKDKavxZLwZM5zOKuShInsriSrTvUxZ?usp=sharing). This dataset has been provided by Koushik Choudhury and Lucie Delemotte and is extracted from their work "Modulation of Pore Opening of Eukaryotic Sodium Channels by π‑Helices in S6".[5]

## Amber NMA branch example

The fork's separate [`amber` branch dataset](https://github.com/mathieulinares/viamd/tree/amber/datasets/amber) contains one small, nonperiodic NMA system: 12 atoms, two residues and a 20-frame NetCDF trajectory. It includes matching `nma.pdb`, `nma.prmtop`, `nma.inpcrd`, `nma.nc`, `nma.mdout`, `nma.out`, `nma.mden` and the input file. Use an Amber-enabled branch build as described in [Amber support](Amber-support).

The original topology, restart, input, legacy trajectory and energy output come from the [AmberClassic NMA test](https://github.com/Amber-MD/AmberClassic/tree/76b00b2e9d7dc41ab1ce7c7aa2fe52b3608ec002/test/paramfit/write_qminput_nma/mdcrd_calc), with its license included in the dataset. The PDB and NetCDF trajectory were derived from the source coordinates and trajectory. `nma.out` is a copy of `nma.mdout`; `nma.mden` was reconstructed from matching `mdout` samples and was **not** emitted by the original run. See the dataset README for details and preserve the source credit and license.


## References
[1] Singh, R. K.; Ethayathulla, A.; Jabeen, T.; Sharma, S.; Kaur, P.; Singh, T. P. "Aspirin induces its anti-inflammatory effects through its specific binding to phospholipase A2: Crystal structure of the complex formed between phospholipase A2 and aspirin at 1.9 Å resolution." Journal of Drug Targeting 2005, 13, 113–119, PMID: 15823962.

[2] M.J. Abraham, T. Murtola, R. Schulz, S. Páll, J.C. Smith, B. Hess, and E. Lindahl, “GROMACS: High performance molecular simulations through multi-level parallelism from laptops to supercomputers,” SoftwareX, 1–2 19–25 (2015

[3] C.Tian, K. Kasavajhala, K. A. A. Belfon, L. Raguette, H. Huang, A. N. Migues J. Bickel, Y. Wang, J. Pincay, Q. Wu and C. Simmerling. (2019) "ff19SB: Amino-Acid-Specific Protein Backbone Paramters Trained against Quantum Mechanics Energy Surfaces in Solution." J. Chem. Theory Comput.16, 528-552.

[4] König, C.; Skånberg, R.; Hotz, I.; Ynnerman, A.; Norman, P.; Linares, "M. Binding sites for luminescent amyloid biomarkers from non-biased molecular dynamics simulations." Chem. Commun. 2018, 54, 3030–3033.

[5] K. Choudhury and L. Delemotte, "Modulation of Pore Opening of Eukaryotic Sodium Channels by π‑Helices in S6". J. Phys. Chem. Lett. 2023, 14, 5876−5881.





link to VLX:
https://liuonline-my.sharepoint.com/:u:/g/personal/matli20_liu_se/EQ7acVxIo6NOhqtkn0w-lbUBBrHEhQCJY_KYdDtera6IpA?e=L8fRZ1
