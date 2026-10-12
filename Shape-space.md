# Shape space

> The series chips, the **Create Property** row and the **Export** entry need the VIAMD version with the unified series model, not yet released.

The Shape space window shows how linear, planar or isotropic the shape of a selection is, frame by frame. Open it with **Windows > Shape Space**. A point is at a corner of the triangle when the selection is linear, planar or isotropic.

<!-- TODO screenshot: the Shape space triangle with two chips -->

## Series

A series is a property written in the [script](Script-editor):

```
s = shapespace(sel);
```

where `sel` is a selection with one or several members, such as the molecules of a group. Without an argument it covers the whole system. `shapespace_weights` gives the three weights separately. See the [Language reference](Language-reference#shapespace). Each series is a **chip** under the menu bar: click it to show or hide it, right click it to edit, duplicate or remove it, or drag it out of the window to remove it. The general rules are on [Working with series](Working-with-series).

To create a series from the current selection without typing, use the **Create Property** row.

## Style of a series

The same options as the [Ramachandran](Ramachandran) window: points for the displayed frame or for every frame, isolines, filled levels or a density colormap, with the number of levels, opacity and smoothing, and one colour per series or per member.

## Interacting

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Select points | right mouse button, drag |
| Jump to the frame of a point | click it |
| Show or hide a member | click its legend entry |
| Play and pause | <kbd>Space</kbd> |

Hovering a point gives its frame number and highlights the molecule in the 3D view. A set of points selected with the right mouse button can be saved as a new group in the script.

## Export

The **Export** entry opens [Import and export](Import-and-export) on the Shape Space kind: one column per component of each member, in XVG or CSV. It replaces the export menu that this window had before.

## Try it

Open the [showcase workspace](Example-workspaces): `shapespace(resname("AIN"))` follows the aspirin and `shapespace(residue(100:130))` a stretch of the protein.
