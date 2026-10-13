# Ramachandran

> The series chips, the **Create Property** row and the **Export** entry need the VIAMD version with the unified series model, not yet released.

The Ramachandran window shows the backbone angles $\phi$ and $\psi$ of the residues you choose, as a density, as isolines or as points. Open it with **Windows > Ramachandran**.

![The Ramachandran window with three series](img/Ramachandran/ramachandran.png)

## Series

A series is a property written in the [script](Script-editor):

```
r = ramachandran(sel);
```

where `sel` is a selection. Without an argument it covers the whole system. See the [Language reference](Language-reference). Each series is a **chip** under the menu bar: click it to show or hide it, right click it to edit its style, duplicate it or remove it, or drag it out of the window to remove it. A right click on its legend entry gives the same editor. The general rules are on [Working with series](Working-with-series).

To create a series from a selection without typing, use the **Create Property** row: type a name and click the button. The property is added to the script, and the series appears.

## Style of a series

![The editor of a series](img/Ramachandran/chip-editor.png)

Right click a chip: the editor has **Remove**, **Duplicate** and **Visible**, then two sections.

- **Points**: *Points* on or off, the *Marker* shape, its size (*Marker Size*) and its *Color*. The points are the residues of the displayed frame.
- **Density**: *Isolines*, *Filled levels* and *Colormap* on or off, the number of *Levels*, the *Opacity* and the *Smoothing*.

The same property can be shown twice with different styles (**Duplicate**). A filtered evaluation ([Filtering](Filtering)) is a series of its own. The densities are computed in the background, so the window stays responsive while you move the filter.

## Menus

| Menu | Contents |
|---|---|
| **Properties** | the properties of the script that the window can show. The colour of a series already in the window is shown |
| **Layers** | the style settings, for every series, and the **Reference** distribution built from a large set of structures |
| **View** | the **Display** choice: general, glycine, proline and pre-proline plots, side by side or one at a time |
| **Export** | opens [Import and export](Import-and-export) on the Ramachandran kind: one column per angle of each member, angles in degrees, XVG or CSV |

## Interacting

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Select points | right mouse button, drag |
| Play and pause | <kbd>Space</kbd> |

Selecting a residue in the 3D view highlights it in the plot, and selecting points in the plot highlights the residues in the 3D view.

## Try it

Open the [showcase workspace](Example-workspaces): `rama = ramachandran(protein);` and `rama_loop = ramachandran(residue(100:140));` give two series that can be compared.
