# About

VIAMD is developed in the Department for Media and Information Technology (LIU, Norrköping). It allows a visual exploration of large-scale spatio-temporal molecular dynamics simulation data. 

![Environment](https://github.com/scanberg/viamd/wiki/img/viamd_environment.png)

After loading a trajectory, you can navigate through it using the [animation window](https://github.com/scanberg/viamd/wiki/Windows#animation). Using the [script editor](https://github.com/scanberg/viamd/wiki/Windows#script-editor) and VIAMD [language](https://github.com/scanberg/viamd/wiki/Language), one can derive a series of geometrical parameters for a molecule or an ensemble of molecules. This parameters can then be followed in the timeline and distribution window.
 
representations

Density


VIAMD offers tool for recentering of your trajectory and selections


To illustrate the functionalities of VIAMD, this manual will used as examples two dataset: (A) a multiple PDB file of a poly-alanine chain; (B) a gromacs trajectory of luminescent probes in interaction with AB-amyloid. (More details in the dataset sections)

# Loading structures
VIAMD does not have restrictions for atom type and can visualize any residue (protein, DNA, organic molecule, solvent,…). However, we recommend to visualize only the essential part of your system and accordingly to remove solvent molecules and ions. VIAMD can read single or multiple PDB files as well as Gromacs files (gro + xtc). 
To load a PDB file, click on File>Load Data and choose your pdb file.
To load a Gromacs geometry file click on File>Load Data and choose your .gro gromacs file.
To load a trajectory file on top of the gromacs trajectory, click on File>Load Data and choose your .xtc gromacs file. Important: your xtc file must contain the same number of atom as the gro file.


# Representations

By clicking on Windows>Representations, you open the representation window where You can create/remove, enabled/disabled, clone and edit different representations for your system.

# Timeline

# Distributions


# Citations

Robin Skånberg, Martin Falk, Mathieu Linares, Anders Ynnerman, Ingrid Hotz, Tracking Internal Frames of Reference for Consistent Molecular Distribution Functions, IEEE Transactions on Visualization and Computer Graphics

Robin Skånberg, Mathieu Linares, Martin Falk, Ingrid Hotz, Anders Ynnerman, MolFind-Integrated Multi-Selection Schemes for Complex Molecular Structures, 2019, The Eurographics Association

R Skånberg, C König, P Norman, M Linares, D Jönsson, I Hotz, A Ynnerman, VIA-MD: Visual Interactive Analysis of Molecular Dynamics, 2018,
Eurographics Proceedings