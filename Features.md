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

## Remapping
By right clicking on a atom 

## Selection
VIAMD supports different ways of selecting and interacting with the data through the different views, but all share some commonalities. In the spatial view, the user can make spatial selections of individual atoms or regions by using a left-click of the mouse in combination with the SHIFT key. To unselect, SHIFT + right-click. With a right-click on the selected region and choosing the Selection menu, you can invert, query or grow your selection. In the selection menu, you can choose your level of granularity (Atom, residue or chain) and grow following covalent bond or radially. Finally your selection can be stored and used later in the script editor or in the representation window.

## Recentering
VIAMD support dynamic re-centering of the trajectory, by selecting an atom, residue, chain or arbitrary set of atoms, the center of mass of that structure is used to recenter the full trajectory. This functionality is accesible by right-clicking on any  atom of your system and choosing the Recenter Trajectory menu.




# Script Editor
## Property Export


# Timeline

# Filtering

# Distribution

# Volume

# Ramachadran

# Shape Space
