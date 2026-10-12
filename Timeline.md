# Timeline

The Timeline shows properties as a function of time. Open it with **Windows > Timelines**. Properties come from the [script](Script-editor): evaluate it, then add the properties you want to look at.

<!-- TODO screenshot: the Timeline with two subplots and the legend -->

## Adding series

- Click a property in the **Properties** menu of the window, or drag it into a subplot.
- Drag it from the [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>), which also lists loaded files such as energies.

Each entry is a [series](Working-with-series). You can add subplots to separate quantities with different units.

## Moving around

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Jump to a frame | <kbd>Ctrl</kbd> + left click |
| Reset the view | double click |
| Play and pause | <kbd>Space</kbd> |

Hovering the plot shows the property in the 3D view at that frame.

## Styling a series

Right click the legend entry. The editor sets the plot type, the colour or a colormap, and the marker and its size. A property with one value per residue or atom can be shown as a scatter coloured by a colormap. **Duplicate** shows the same property a second time with another style.

> Showing the same series twice needs the VIAMD version with the unified series model.

## Filtering

The **Filter** menu enables filtering and sets the temporal window. A filtered evaluation is shown as a series of its own next to the full one, and the [Distributions](Distributions) get a filtered series too. Play the movie and watch how the filtered distribution changes.

## Export

The **Export** entry opens [Import and export](Import-and-export) with the first series selected.

## Try it

Open the [showcase workspace](Example-workspaces). Its Timeline shows a distance, the Coulomb energy (read with `attr`), a count, a dihedral and a drift in separate series.
