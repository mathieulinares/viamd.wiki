# Working with series

> Requires a VIAMD version with the unified series model, not yet released.

The Timeline, Distributions, Ramachandran, Shape space and Density volume windows all show **series**: a property from the [script](Script-editor) with a style. They work the same way in every window.

## The model

1. Evaluate the script so that the properties exist.
2. Open the **Properties** menu of the window. It lists what the window can show.
3. Add a property to the window, either by clicking it or by dragging it into the window. You can also drag it from the [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>), which lists everything that can be shown, including loaded files, or from **Series** in the [System window](System-window#series).
4. Each series appears as a **chip** under the menu bar (Ramachandran, Shape space, Density volume) or as an entry of the legend (Timeline, Distributions). Both give the same style editor.
5. Style it: colour, plot type, opacity and so on, depending on the window.

## Common actions

| Action | How |
|---|---|
| Add a series | click it in **Properties**, or drag it into the window |
| Remove a series | drag its chip out of the window |
| Show or hide | click its chip or its legend entry |
| Edit the style | right click the chip or the legend entry |
| Show the same property twice with different styles | **Duplicate** in the style editor |
| Show a filtered part of a trajectory | enable the [time filter](Filtering), then add the *(filtered)* entry from **Properties** |
| Play and pause | <kbd>Space</kbd> in any plot window |
| Export the data | **Export** menu, which opens [Import and export](Import-and-export) on that kind of data |

## In the workspace

The series, their style and the layout of each window are saved in the [workspace](Load-data-and-workspaces) (`.via`).

## Showing a selection in Ramachandran or Shape space

A property can be written directly in the script:

```
r = ramachandran(sel);
s = shapespace(sel);
```

Both can also be called without an argument for the whole system. See the [Language reference](Language-reference).

## Try it

`showcase_gui.via` opens every window with series: see [Example workspaces](Example-workspaces).
