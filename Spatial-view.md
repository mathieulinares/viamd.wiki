# Spatial view

The spatial view shows graphical representation(s) of the molecular structure that can be defined in the [Representations](Representations) window using filtering enabled by VIAMD [language](Language-reference). With left click button of your mouse, you can rotate your 3D model while a right click will allow translation. A double click on a atom, will recenter the view and the focus of the camera (see [Depth of Field](Rendering#visual)) on this specific atom while a double click on empty space will reinitialize the view. 
By hovering your mouse over an atom, you will find information regarding its number, type, residue, coordinate and so on...

Press <kbd>F2</kbd> to recenter the view on the atoms that are highlighted, for example by hovering a property in a plot. When nothing is highlighted, the view recenters on the selection. The key does nothing while the script editor has the focus.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226299440-de3d0427-3713-4bf8-ab4f-f20d1352275a.png"  width="600" alt="">
</p>

## Coordinate System Widget
The coordinate system widget is in the Spatial View and indicate the orientation of the box along X, Y and Z axis represented in red, green and blue. The widget present three small clickable area for each XY, XZ, and YZ; when clicked, the view will align with the coordinate-system.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/d9da2b74-a94d-49e0-9b88-4d72717eab12"  width="300" alt="">
</p>

You can right click on the widget to unlock it and change its size and position in the spatial view before locking it again in position.


## Selection and interaction
By right clicking on an atom or selection of atoms, you will activate a menu allowing you to do the following:

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879178-dd503e9d-daea-42b8-a044-ea8345a29782.png" width="600">
</p>

### Remapping
By right clicking on a atom, you can remap a wrongly assign type to a new atom type, this will be propagated to all the atom with the same atom type.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879505-a9e0b1d3-985e-497c-9007-c25c84ba6c5a.png" width="300">
</p>

### Selection
VIAMD supports different ways of selecting and interacting with the data through the different views, but all share some commonalities. In the spatial view, the user can make spatial selections of individual atoms or regions by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, <kbd>Shift</kbd> + right click. With a right click on the selected region and choosing the Selection menu, you can invert, query or grow your selection.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879783-8cac2e16-d84a-42cc-b819-abd46856af2b.png" width="200">
</p>

In the selection menu, you can choose your level of granularity (Atom, residue or chain) and grow following covalent bond or radially. The selection is going to be applied only to active representations. Finally your selection can be stored and used later in the script editor or in the representation window. Alternatively a right click on your selection in the spatial view, followed by a click on script, will allow you to save your selection in the script editor.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226302917-8121a6cf-f48d-478a-b47a-96916526bd4e.png" width="400">
</p>

### Recentering
VIAMD support dynamic re-centering of the trajectory, by selecting an atom, residue, chain or arbitrary set of atoms, the center of mass of that structure is used to recenter the full trajectory. This functionality is accessible by right clicking on any  atom of your system and choosing the Recenter Trajectory menu.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225907787-aec98a94-c3e3-4c5b-b5d0-24274cfa3e38.png" width="300">
</p>
