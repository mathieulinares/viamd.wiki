# Loading structures
VIAMD does not have restrictions for atom type and can visualize any residue (protein, DNA, organic molecule, solvent,…). However, we recommend to visualize only the essential part of your system and accordingly to remove solvent molecules and ions. The following format are supported by VIAMD: xyz, xmol, pdb, arc (tinker) as well as Gromacs files (gro + xtc). 
To load a PDB, xyz, or xmol file, click on File>Load Data and choose your file.
To load a Gromacs geometry file click on File>Load Data and choose your .gro gromacs file.
To load a trajectory file on top of the gromacs file, click on File>Load Data and choose your .xtc gromacs file. Important: your xtc file must contain the same number of atom as the gro file. Alternatively, you can now drag and drop a file in VIAMD to activate the loading window.

# Spatial View
The spatial view shows graphical representation(s) of the molecular structure that can be defined in the [Representations](https://github.com/scanberg/viamd/wiki/Features#Representations) window using filtering enabled by VIAMD [language](https://github.com/scanberg/viamd/wiki/Language). With left-click button of your mouse, you can rotate your 3D model while a right-click will allow translation. A double click on a atom, will recenter the view on this specific atom while a double click on empty will reinitialize the view. By hovering your mouse over an atom, you will find information regarding its number, type, residue, coordinate and so on...

# Animation
In the animation windows, you can start and pause the animation of your trajectory and use the time slider to navigate through it. Alternatively, in the spatial view, you can use the space bar to start and stop the animation. The speed slider can be used to tune the speed of the animation. Three sort of interpolation methods are provided: nearest, linear and cubic. The interpolation takes into account any periodic boundary conditions (PBC), we recommend the user to deperiodize the interpolated frame by ticking the Apply PBC box.  

# Representations
By clicking on Windows>Representations, you open the representation window where You can create/remove, enabled/disabled, clone and edit different representations for your system: A representation is comprised of a text-based filter using VIAMD [language](https://github.com/scanberg/viamd/wiki/Language), which evaluates into an atom visibility mask, a visualization type and a color scheme.

## Visualization Types
• Spacefill - Atoms are visualized as spheres with a radius defined by the VDW-radius
of the atomic element.

• Licorice - Covalent bonds are visualized as capsules connecting atoms.

• Ribbons - The Protein Backbone splines are visualized using a rectangular profile pro-
ducing flat ribbons.

• Cartoon - The Protein Backbone splines are visualized using a profile based on its
secondary structure, small circular (coil), elliptical (helix) and rectangular (sheet)

## Color Mapping
• Custom Color - Assign a user defined color.

• CPK - Assign colors by element type, using a predefined palette: Oxygen: Red, Car-
bon: Black/Gray, Nitrogen: Blue, Hydrogen: White, etc.

• Atom Type/Label - Assign colors by the atoms label, the color is determined by hashing
the atom label yielding a pseudo-random color.

• Atom Index - Assign colors by atom index, the color is determined by hashing the
unique atom index yielding a pseudo-random color.

• Element Type - Assign colors by element type, the color is determined by hashing the
element type yielding a pseudo-random color.

• Residue Index - Assign colors by residue index, the color is determined by hashing the
unique residue index yielding a pseudo-random color.

• Residue Id - Assign colors by residue id, notice that the id is different than the index
and is not guaranteed to be unique. The color is determined by hashing the id yielding
a pseudo-random color.

• Property - Assign color in function of a property evaluated by the script. Note that for the moment, only a single representation can be colored by property

# Selection and interaction
By right-clicking on an atom or selection of atoms, you will activate a menu allowing you to do the following:
![context_menu](https://user-images.githubusercontent.com/38646069/225879178-dd503e9d-daea-42b8-a044-ea8345a29782.png)

## Remapping
By right clicking on a atom, you can remap a wrongly assign type to a new atom type, this will be propagated to all the atom with the same atom type.

![remap_menu](https://user-images.githubusercontent.com/38646069/225879505-a9e0b1d3-985e-497c-9007-c25c84ba6c5a.png)

## Selection
VIAMD supports different ways of selecting and interacting with the data through the different views, but all share some commonalities. In the spatial view, the user can make spatial selections of individual atoms or regions by using a left-click of the mouse in combination with the SHIFT key. To unselect, SHIFT + right-click. With a right-click on the selected region and choosing the Selection menu, you can invert, query or grow your selection.

![selection_menu](https://user-images.githubusercontent.com/38646069/225879783-8cac2e16-d84a-42cc-b819-abd46856af2b.png)

In the selection menu, you can choose your level of granularity (Atom, residue or chain) and grow following covalent bond or radially. Finally your selection can be stored and used later in the script editor or in the representation window.

## Recentering
VIAMD support dynamic re-centering of the trajectory, by selecting an atom, residue, chain or arbitrary set of atoms, the center of mass of that structure is used to recenter the full trajectory. This functionality is accesible by right-clicking on any  atom of your system and choosing the Recenter Trajectory menu.

![recenter_menu](https://user-images.githubusercontent.com/38646069/225907787-aec98a94-c3e3-4c5b-b5d0-24274cfa3e38.png)




# Script Editor
The scripting editor, can be seen as a workspace where the user can write expressions and assign them to identifiers. These identifiers are then exposed throughout the application where they can be visualized.

![script_editor](https://user-images.githubusercontent.com/38646069/225880268-2ddec919-f632-41a0-875d-7da3a5b74afd.png)

In the example above, d1 is evaluated as the distance between atom 10 and 30. a1 is evaluated as the dihedral angle between atom 1, 2 and 3 of every alanine residue in my system. r is the radial distribution function between C and H in a radius of 10 Å. and v is the spatial distribution function of the hydrogen with respect to the alanine 2 to 8.

## Script Visualization
By overlaying over expressions in the script editor window, you can get visual feedback of the expression you are trying to evaluate, the following three examples are given:
![script_helpview_distance_on](https://user-images.githubusercontent.com/38646069/225915255-6a288f51-fac3-4dc7-9fef-9ddfc924399e.png)
![script_helpview_angle_on](https://user-images.githubusercontent.com/38646069/225916006-311f125a-73f3-42f8-b797-c6abebd5b78d.png)
![script_helpview_dihedral_on](https://user-images.githubusercontent.com/38646069/225915225-aa791fe4-7ad1-433d-aff4-a7b8787ed7c3.png)


## Property export

# Timeline and Filtering
![temporal](https://user-images.githubusercontent.com/38646069/225879927-223994d3-5f5b-44a8-ae5d-270db9f2367a.png)

# Distribution and Filtering
![distribution](https://user-images.githubusercontent.com/38646069/225880069-a90c4863-1057-427f-a7ac-94142fd3ea3a.png)

# Volume
![volume](https://user-images.githubusercontent.com/38646069/225915400-1224eade-f864-495d-a2c2-ab62b9831829.png)

# Ramachadran
![rama](https://user-images.githubusercontent.com/38646069/225915352-1683d264-863b-45f4-93a7-ef2e38d1ee28.png)

# Shape Space
![shapespace](https://user-images.githubusercontent.com/38646069/225879859-9d7cb6ed-f83e-4d41-b00f-d320fcf0b6be.png)

# Property Export

# Saving/Opening workspace
A workspace file (.via) can be saved and will include information regarding your trajectory input file(s) (relative path with respect to via file), the camera position and focus, the different representations used, the content of your VIAMD script editor as well as some rendering information (SSAO,...).
This .via file can then be loaded directly in VIAMD. Alternatively, you can drag and drop a via file in VIAMD for automatic loading.