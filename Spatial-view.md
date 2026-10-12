# Spatial view

The spatial view shows the graphical representation(s) of the molecular structure. What is drawn is defined in the [Representations](Representations) window, with filters written in the VIAMD [language](Language-reference).

<!-- TODO screenshot: the spatial view with a hovered atom and its information -->

## Moving around

| Action | Input |
|---|---|
| Rotate | left mouse button, drag |
| Translate | right mouse button, drag |
| Zoom | mouse wheel |
| Recenter the view and set the focus of the camera (see [Depth of field](Rendering#depth-of-field)) on an atom | double click the atom |
| Reset the view | double click empty space |
| Recenter on the highlighted atoms, or on the selection | <kbd>F2</kbd> |
| Play and pause the trajectory | <kbd>Space</kbd> |

By hovering your mouse over an atom, you find information about it: its number, type, residue, coordinates and so on. The first line gives the global atom number, the residue atom number, the atom type, the element and the xyz coordinates, the second line the residue name and number, the last line the chain.

## Coordinate system widget

The coordinate system widget indicates the orientation of the box along the X, Y and Z axes, in red, green and blue. It has three small clickable areas, for XY, XZ and YZ: click one and the view aligns with that plane.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/d9da2b74-a94d-49e0-9b88-4d72717eab12"  width="300" alt="">
</p>

Right click the widget to unlock it, change its size and position, and lock it again.

## Selecting

| Action | Input |
|---|---|
| Select | <kbd>Shift</kbd> + left click, or <kbd>Shift</kbd> + left drag for a region |
| Unselect | <kbd>Shift</kbd> + right click |

What a click selects is set in the **Selection** menu of the menu bar, with **Select by**: *Atom*, *Component* (for example a residue) or *Instance* (for example a chain). The same menu has:

- **Invert** the selection;
- **Query**: select the atoms that an expression in the VIAMD language gives, for example `resname("ALA") and within(5, resname("AIN"))`. The window shows a preview while you type;
- **Grow**: add atoms around the selection, following the covalent bonds or radially (*Covalent Bond* or *Radial*, with a distance);
- **Clear** the selection;
- **Stored Selections**: a selection can be stored with a name and used later in the [script](Script-editor) or in a representation filter.

The selection is applied to the representations that are active.

## The context menu

Right click an atom, or the selection, for a menu with:

<!-- TODO screenshot: the context menu on a selection of four atoms -->

- **Script**: VIAMD proposes expressions for the atoms you selected. With two atoms it proposes a distance, with three an angle, with four a dihedral angle, and any selection can be saved as a named selection. Choosing one adds the line to the script. See the [script editor](Script-editor#create-properties-from-spatial-view).
- **Remap Element for 'type'**: when an atom has the wrong element, give it the right one. This applies to all the atoms of the same atom type.
- **Selection**: the same entries as the **Selection** menu.
- **Set as Centering Target**: use the atom or selection as the target for centering. See below.

## Centering the trajectory

VIAMD can recenter the trajectory on a target: the center of mass of an atom, a residue, a chain or any set of atoms is moved to the middle of the box (or to the origin when there is no box), in every frame, so that a molecule that moves around stays still on screen.

1. Select the target and choose **Set as Centering Target** in the context menu.
2. Open the **Operations** menu. **Center Target** centers once. Tick the box next to it to keep the target centered in every frame.
3. The lock icon, **Keep orientation**, also turns everything so that the target keeps the orientation it has in the first frame.
4. The speech bubble icon, **Target by query**, centers on the atoms of a query instead of a selection. The query is evaluated at every frame when it depends on it.

Other buttons of the **Operations** menu are described on the [Animation](Animation#operations) page.
