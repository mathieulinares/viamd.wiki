# Loading structures
VIAMD does not have restrictions for atom type and can visualize any residue (protein, DNA, organic molecule, solvent,…). However, we recommend to visualize only the essential part of your system and accordingly to remove solvent molecules and ions. The following format are supported by VIAMD: xyz, xmol, pdb, arc (tinker) as well as Gromacs files (gro + xtc). 
To load a PDB, xyz, or xmol file, click on File>Load Data and choose your file.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226299099-edadd57d-3928-4fd5-b399-cab3baf7d795.png"  width="600" alt="" >
</p>

To load a Gromacs geometry file click on File>Load Data and choose your .gro gromacs file.
To load a trajectory file on top of the gromacs file, click on File>Load Data and choose your .xtc gromacs file. Important: your xtc file must contain the same number of atom as the gro file. 

Alternatively, you can now drag and drop a file in VIAMD to activate the loading window.

# Spatial View
The spatial view shows graphical representation(s) of the molecular structure that can be defined in the [Representations](https://github.com/scanberg/viamd/wiki/Features#Representations) window using filtering enabled by VIAMD [language](https://github.com/scanberg/viamd/wiki/Language). With left-click button of your mouse, you can rotate your 3D model while a right-click will allow translation. A double click on a atom, will recenter the view and the focus of the camera (see [Depth of Field](https://github.com/scanberg/viamd/wiki/Features#Visual)) on this specific atom while a double click on empty space will reinitialize the view. 
By hovering your mouse over an atom, you will find information regarding its number, type, residue, coordinate and so on...

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226299440-de3d0427-3713-4bf8-ab4f-f20d1352275a.png"  width="600" alt="">
</p>

# Animation
In the animation windows, you can start and pause the animation of your trajectory and use the time slider to navigate through it. Alternatively, in the spatial view, you can use the space bar to start and stop the animation. The speed slider can be used to tune the speed of the animation. Three sort of interpolation methods are provided: nearest, linear and cubic. The interpolation takes into account any periodic boundary conditions (PBC), we recommend the user to deperiodize the interpolated frame by ticking the Apply PBC box.  

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226300140-1d08ac9e-840e-4c62-a658-e2712cca1d56.png" width="600" alt="">
</p>

# Representations
By clicking on Windows>Representations, you open the representation window where You can create/remove, enabled/disabled, clone and edit different representations for your system: A representation is comprised of a text-based filter using VIAMD [language](https://github.com/scanberg/viamd/wiki/Language), which evaluates into an atom visibility mask, a visualization type and a color scheme.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226342270-7621f22a-64fc-462e-8008-1d54e37cff8e.png" width="600">
</p>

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

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879178-dd503e9d-daea-42b8-a044-ea8345a29782.png" width="600">
</p>

## Remapping
By right clicking on a atom, you can remap a wrongly assign type to a new atom type, this will be propagated to all the atom with the same atom type.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879505-a9e0b1d3-985e-497c-9007-c25c84ba6c5a.png" width="300">
</p>

## Selection
VIAMD supports different ways of selecting and interacting with the data through the different views, but all share some commonalities. In the spatial view, the user can make spatial selections of individual atoms or regions by using a left-click of the mouse in combination with the SHIFT key. To unselect, SHIFT + right-click. With a right-click on the selected region and choosing the Selection menu, you can invert, query or grow your selection.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879783-8cac2e16-d84a-42cc-b819-abd46856af2b.png" width="200">
</p>

In the selection menu, you can choose your level of granularity (Atom, residue or chain) and grow following covalent bond or radially. Finally your selection can be stored and used later in the script editor or in the representation window.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226302917-8121a6cf-f48d-478a-b47a-96916526bd4e.png" width="400">
</p>

## Recentering
VIAMD support dynamic re-centering of the trajectory, by selecting an atom, residue, chain or arbitrary set of atoms, the center of mass of that structure is used to recenter the full trajectory. This functionality is accesible by right-clicking on any  atom of your system and choosing the Recenter Trajectory menu.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225907787-aec98a94-c3e3-4c5b-b5d0-24274cfa3e38.png" width="300">
</p>

# Script Editor
The scripting editor, can be seen as a workspace where the user can write expressions and assign them to identifiers. These identifiers are then exposed throughout the application where they can be visualized.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225880268-2ddec919-f632-41a0-875d-7da3a5b74afd.png" width="600">
</p>

In the example above, d1 is evaluated as the distance between atom 10 and 30. a1 is evaluated as the dihedral angle between atom 1, 2 and 3 of every alanine residue in my system. r is the radial distribution function between C and H in a radius of 10 Å. and v is the spatial distribution function of the hydrogen with respect to the alanine 2 to 8.

## Script Visualization
By overlaying over expressions in the script editor window, you can get visual feedback of the expression you are trying to evaluate, the following three examples are given:

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225915255-6a288f51-fac3-4dc7-9fef-9ddfc924399e.png" width="600">
<img src="https://user-images.githubusercontent.com/38646069/225916006-311f125a-73f3-42f8-b797-c6abebd5b78d.png" width="600">
<img src="https://user-images.githubusercontent.com/38646069/225915225-aa791fe4-7ad1-433d-aff4-a7b8787ed7c3.png" width="600">
</p>

For more details about the semantic and functions available, please read the [language](https://github.com/scanberg/viamd/wiki/Language) page.


# Timeline and Filtering
Once a temporal parameter is evaluated, it is displayed in the Temporal window. You can hide or show properties by clicking on Properties and a specific parameters. In the Settings, you can adjust the height of the plot. Note that clicking on a point of the temporal window will jump to this specific point of the trajectory. You can also zoom in and out with the scroll button of your mouse and navigate by right click and drag. 

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226543621-7f52688d-5a65-4627-9db5-99af86ef2f9e.png" width="900">
</p>

In the Filter menu of the Temporal window, you can enabled filtering and decide the extent of your temporal. This will create in the   [Distribution](https://github.com/scanberg/viamd/wiki/Features#distribution-and-filtering) window and for each parameters evaluated a second distribution (filt) in addition to the distribution for the full trajectory (full). 

# Distribution and Filtering
The distribution of properties evaluated in the script editor are plotted in the distribution window. You can hide or show properties by clicking on Properties and a specific parameters. In the Settings, you can adjust the height of the plot. You can also zoom in and out with the scroll button of your mouse and zoom on a specific are by a right click and drag. 

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226543241-0c0e9552-bb7b-4823-abdc-4b40b4ab244a.png" width="400">
</p>

In the Filter menu of the Distribution window, you can activate filtering and click and drag with your left-mouse button a window for each distribution. The time matching your filtered distribution will appear in grey in the timelime. 

# Density Volume
In the Density volume window, you can visualize spatial distribution function evaluated in the script editor.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226574727-9255013c-988e-4ffe-a092-f2946826d83f.png" width="900">
</p>

You can interact (zoom and translate) with your molecular representation in the Density Volume in the same that you do in the spatial view. You can hide or show properties by clicking on Properties and a specific volume. We propose two options for rendering. The first one is a Direct Volume Rendering (DVR) where you can scale the Density as well the Alpha for a specific color scale (We recommend the use of Viridis or Plasma). Another option is to plot isosurfaces with specific isovalue. You can adjust the color and alpha for the different isovalues. Note that it is possible to combine DVR and IsoSurfaces.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226570789-f8975510-66af-4c32-a0b5-4fc2b11b2c6e.png" width="400">
</p>

You have the possibility to clip the plane in the three directions. This is useful when your distribution occur along an axis.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226582672-fbcf244b-d5f3-4b98-8576-c69502dc258a.png" width="400">
<img src="https://user-images.githubusercontent.com/38646069/226582850-9d405198-c449-4b06-826c-f8179bc116fb.png" width="400">
</p>

In the show menu, you can change the color of the bounding box. For the reference structure, you can show only the frame of reference or superimpose all the similar structure as well as change the type and color of the representations. You can also display the legend 
and have several options for the colormap (opaque, transparent, and split) with or without checkerboard.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226597270-4048d3ac-0c12-4d94-bb02-be59a27fd8b9.png" width="400">
</p>

# Ramachadran
The Ramachadran window present by default a side-by-side view of the general, glycine, proline and prepoline Ramachandra plot. You can change for of the specific plot in the view menu. You can navigate in the Ramachadran plot by left-click and drag and zoom in and out with the scroll wheel.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225915352-1683d264-863b-45f4-93a7-ef2e38d1ee28.png" width="400">
</p>

In the layers menu, you can choose to display up to four layers:
• the reference Ramachandran distribution based on the most 500 popular pdb files.
• the Ramachandran distribution for the full trajectory
• the Ramachandran distribution for the filtered trajectory
• the Ramachandran distribution for the current frame.
For the first three layers, one can choose three different representations: Isolevels, Isolines or colormap; while the current frame is represented as point which size can be adjusted.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226607867-e5771225-2f4f-4864-ad11-627162fcf586.png" width="400">
<img src="https://user-images.githubusercontent.com/38646069/226607169-118c189a-0238-4115-9922-acf01c71d286.png" width="400">
</p>

You can interactively select between the spatial view and the Ramachandran plot by selecting a residue in the space view to highlight in the Ramachadran plot, and vice versa. You can also right-click and drag to select a set of points in the Ramachadran plot to highlight them in the spatial view.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226609083-53684415-29fe-40e4-a200-c11b501fae1d.png" width="700">
</p>

# Shape Space
The Shape Space window allow to determine the dimensionality (linear, planar, isotropic) for a selection. You can zoom in and out with the scroll wheel, move on the graph with a left-click and drag, and you can select a subset of point with right-click and drag.
  
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226611341-86a88976-9011-4eb3-ac37-b768cb66d782.png" width="400">
</p>

Hovering over points will give you information about the frame number and highlight the specific residue in the spatial view. Clicking on a point will jump to the specific frame.
The export menu allow to export the percentage of linear, Planar and Isotropiv in function of time for your selection.

# Property Export
In the Script Editor, File > Export, you have the possibility to export temporal, and distribution data that you have evaluated in the script editor as xvg or csv format.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226317981-96eb2d59-7a43-45b8-8d05-f45ebce93f72.png" width="600" >
</p>

The density evaluated in the density volume window can also be saved as cube file:

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226318605-0f44ea8d-3206-424e-923a-49d654234bb4.png" width="600" >
</p> 

# Saving/Opening workspace
A workspace file (.via) can be saved and will include information regarding your trajectory input file(s) (relative path with respect to via file), the camera position and focus, the different representations used, the content of your VIAMD script editor as well as some rendering information (SSAO,...).
This .via file can then be loaded directly in VIAMD. Alternatively, you can drag and drop a via file in VIAMD for automatic loading.

# Visual
In the Visual window, you can tune several parameters to improve your visualization.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226549498-69c7555c-dbe0-404e-ae1e-d3a5590e3460.png" width="400">
</p>

Vsync is short for Vertical Sync which is a boolean to control if it should wait to render next frame until the current one has been fully drawn to screen. It is activated by default and can be disable if you want to control the performance in FPS.

You can choose Camera mode between Orthographic and Perspective and change the field of view for the latter and change the background color and saturation.

Temporal effects is a package feature which includes temporal anti-aliasing and optional motion blur. 

You can tune the following Screen Space Ambient Occlusion (SSAO) parameters: Intensity, Radius, Bias. These parameters are important to play with to properly describe shadow in cavity for example.

You can also change the Depth of Field to create some blur effect. Note that the focus of your camera can be changed by double clicking on a specific atom.

Tonemapping: VIAMD internally uses an ad-hoc physically based lighting model with photometric units as floating point numbers that needs to be mapped to the display range (0-255). The tonemapper controls performs this operations and can be configured using parameters such as exposure and gamma to control the curve.

Ticking the box will display the simulation box in the spatial view. you can adjust the width and line color.

# Screenshot
The screenshot button will allow you to take a jpg, png or bmp of your 3d view.

# Settings
Settings allow you to adjust the font size.


