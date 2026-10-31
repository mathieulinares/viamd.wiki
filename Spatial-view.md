# Spatial view

The spatial view shows the graphical representation(s) of the molecular structure. What is drawn is defined in the [Representations](Representations) window, with filters written in the VIAMD [language](Language-reference).

![The information shown while hovering a residue](img/Spatial-view/tooltip.png)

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

Hover the structure to see what is under the cursor. Depending on the loaded data, the tooltip identifies the atom or residue and can show its chain, kind, secondary structure, backbone angles, and other system information.

### Focus in free space

With **Settings > Focus in Free Space** enabled, double-click framing uses the largest part of the view not covered by interface windows. This keeps the focused structure from being centered behind a floating window. Disable it to frame in the middle of the full view.

> **Image placeholder:** the same focus action with a large floating window present, showing the structure framed in the uncovered part of the view.

### Periodic cells

Use **Visuals > View > periodic images** to show neighboring cells and the **Simulation Box** representation to show cell edges. See [Periodic images](Periodic-images). This is separate from centering or wrapping coordinates.

## Coordinate system widget

The coordinate system widget indicates the orientation of the box along the X, Y and Z axes, in red, green and blue. It has three small clickable areas, for XY, XZ and YZ: click one and the view aligns with that plane.

<p align="center">
<img src="img/Spatial-view/coordinate-widget.png" width="200" alt="The coordinate system widget">
</p>

Right click the widget to unlock it, change its size and position, and lock it again.

## Selecting

<kbd>Shift</kbd> + left click selects, <kbd>Shift</kbd> + right click unselects. What a click selects (atom, residue, part, chain or molecule), the query, grow and stored selections are described on the [Selection](Selection) page.

## The context menu

Right click an atom, or the selection.

> **Image placeholder:** the current spatial-view context menu, including Script, Selection, New Representation, and the available bond actions.

- **Script**: VIAMD proposes expressions for the atoms you selected. With two atoms it proposes a distance, with three an angle, with four a dihedral angle, and a selection can be saved under a name. Choosing one adds the line to the script. It says *No suggestions for current selection* when it has none. See the [script editor](Script-editor#create-properties-from-spatial-view).
- **Selection**: *Invert* and *Query*, as in the menu bar, plus *Grow* and *Clear* for a selection. **Set as Centering Target** is a separate action when atoms are selected.
- **New Representation**: create a representation for the pointed-at atoms, the active selection, or the whole system.
- With two atoms selected, the menu can create or inspect a bond or interaction. See [Bonds and interactions](Bonds-and-interactions).

To change an atom type's element, use [System > Atom Types](System-window#atom-types).

## Centering the trajectory

VIAMD can recenter the trajectory on a target: the center of mass of an atom, a residue, a chain or any set of atoms is moved to the middle of the box (or to the origin when there is no box), in every frame, so that a molecule that moves around stays still on screen.

1. Select the target and choose **Set as Centering Target** in the context menu.
2. Open the **Operations** menu. **Center Target** centers once. Tick the box next to it to keep the target centered in every frame.
3. The lock icon, **Keep orientation**, also turns everything so that the target keeps the orientation it has in the first frame.
4. The speech bubble icon, **Target by query**, centers on the atoms of a query instead of a selection. The query is evaluated at every frame when it depends on it.

Other buttons of the **Operations** menu are described on the [Animation](Animation#operations) page.
