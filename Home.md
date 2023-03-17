# About

VIAMD is developed in the Department for Media and Information Technology (LIU, Norrköping). It allows a visual exploration of large-scale spatio-temporal molecular dynamics simulation data. 

![overview_2](https://user-images.githubusercontent.com/38646069/225882518-85309730-47bf-4b3a-9237-cdacbd0f3ecf.png)

After loading a trajectory, you can navigate through it using the [animation window](https://github.com/scanberg/viamd/wiki/Features#animation). Using the [script editor](https://github.com/scanberg/viamd/wiki/Features#script-editor) and VIAMD [language](https://github.com/scanberg/viamd/wiki/Language), one can derive a series of geometrical parameters for a molecule or an ensemble of molecules. This parameters can then be followed in the [timeline](https://github.com/scanberg/viamd/wiki/Features#timeline) and [distribution](https://github.com/scanberg/viamd/wiki/Features#distribution) window.
 
By using the [filtering](https://github.com/scanberg/viamd/wiki/Features#timeline) in the timeline, you can compare your distribution for the full trajectory and for the filtered part of your trajectory. Alternatively, filtering in the distribution will be highlighted in the timeline. 

To illustrate the functionalities of VIAMD, this manual will used as examples three datasets: (A) a multiple PDB file of a poly-alanine chain; (B) A Gromacs trajectory of an aspirin molecule being pulled out of its specific binding to Phospholipase A2. The dynamic was performed from the crystal structure (1OXR) of the complex (C) a gromacs trajectory of luminescent probes in interaction with AB-amyloid. (More details in the dataset sections)

# Loading structures
VIAMD does not have restrictions for atom type and can visualize any residue (protein, DNA, organic molecule, solvent,…). However, we recommend to visualize only the essential part of your system and accordingly to remove solvent molecules and ions. The following format are supported by VIAMD: xyz, xmol, pdb, arc (tinker) as well as Gromacs files (gro + xtc). 
To load a PDB, xyz, or xmol file, click on File>Load Data and choose your file.
To load a Gromacs geometry file click on File>Load Data and choose your .gro gromacs file.
To load a trajectory file on top of the gromacs file, click on File>Load Data and choose your .xtc gromacs file. Important: your xtc file must contain the same number of atom as the gro file. Alternatively, you can now drag and drop a file in VIAMD to activate the loading window.

# Citations

If you are using VIAMD for your research, please cite the following article:

Robin Skånberg, Martin Falk, Mathieu Linares, Anders Ynnerman, Ingrid Hotz, Tracking Internal Frames of Reference for Consistent Molecular Distribution Functions, IEEE Transactions on Visualization and Computer Graphics

Robin Skånberg, Mathieu Linares, Martin Falk, Ingrid Hotz, Anders Ynnerman, MolFind-Integrated Multi-Selection Schemes for Complex Molecular Structures, 2019, The Eurographics Association

R Skånberg, C König, P Norman, M Linares, D Jönsson, I Hotz, A Ynnerman, VIA-MD: Visual Interactive Analysis of Molecular Dynamics, 2018, Eurographics Proceedings


