# Load data and workspaces

## Loading structures
VIAMD does not have restrictions for atom type and can visualize any residue (protein, DNA, organic molecule, solvent,…). However, for very large system, we recommend to visualize only the essential part of your system and accordingly to remove solvent molecules and ions. The following format are supported by VIAMD: xyz, xmol, pdb, arc (tinker), LAMMPS trajectory as well as Gromacs files (gro, xtc, trr, tpr, edr). See [File formats](File-formats) for the complete list and what each file adds.
To load a PDB, xyz, or xmol file, click on File > Open File... and choose your file.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226299099-edadd57d-3928-4fd5-b399-cab3baf7d795.png"  width="600" alt="" >
</p>

To load a Gromacs geometry file click on File > Open File... and choose your .gro gromacs file.
To load a trajectory file on top of the gromacs file, click on File > Open File... and choose your .xtc gromacs file. Important: your xtc file must contain the same number of atom as the gro file. 

Alternatively, you can now drag and drop a file in VIAMD to load it.

Load the system first (`.gro`, `.pdb` or a `.tpr`, which also brings the full topology), then the trajectory, then the files that add data next to it, such as a `.edr` energy file. These become [attributes](Attributes) that you can drag into the plots. Open the [System window](System-window) (**Windows > System**) to check what was loaded: the files in their order, the components found, the frames of the trajectory and the series of the loaded files.

Note that upon loading, VIAMD is going to create predefined representation and hide water for clarity.


## Saving/Opening workspace
A workspace file (.via) can be saved and will include information regarding your trajectory input file(s) (relative path with respect to via file), the camera position and focus, the different representations used, the content of your VIAMD script editor as well as some rendering information (SSAO,...).
This .via file can then be loaded directly in VIAMD. Alternatively, you can drag and drop a via file in VIAMD for automatic loading.
