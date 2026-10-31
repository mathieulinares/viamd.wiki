# Working with series

A **series** is data displayed in a plot, together with the choices of how to draw it. The [Timeline](Timeline) and [Distributions](Distributions) use the same series sources and legend controls, but show different views of the values.

## Sources

- **Script:** define properties in the [Script editor](Script-editor) and press **Evaluate**. The resulting values and distributions can be plotted or exported.
- **Loaded along the run:** import an energy, XVG or CSV file. Its quantities appear in [System > Series](System-window#series) and [Attributes](Attributes), and retain their own sampling times.

The **Properties** menu lists the series available to each window. You can also drag a property mark from the Script Editor, a plottable row from Attributes or System, or an existing temporal series from Timeline to Distributions.

For a temporal script property with several members, Timeline can offer the individual **Values** and population summaries such as **Mean**, **Mean ± Std. Dev.**, and **Extent**. These summarize the members at each frame; they are not averages over time. Distributions can also show an aggregate of the members over frames.

## Arrange and style

Use **Subplots** to add plots and separate quantities with different units. Click a legend entry to show or hide it; right-click it to change its style or remove it. Drag a legend entry to another subplot to move it, or outside the plots to remove it. Styles and plotted series are saved in the [workspace](Load-data-and-workspaces#saving-and-opening-workspaces).

The Timeline time axes are linked. The plot's own zoom and pan do not change the underlying data. Hover a script series to highlight its associated atoms or geometry.

## Periods, statistics and evaluation

Named [periods](Periods-and-markers) identify frames for comparison without hiding the rest of the Timeline. Distributions can compare an evaluated script property over several periods. To compare a loaded quantity over periods, first read it into a script property with `attr(...)` and evaluate it.

Periodic script quantities, such as dihedral angles, use circular statistics and periodic plot handling where their periodicity is known. See [Timeline](Timeline#periodic-values) and [Distributions](Distributions#style-and-bins).

Script results can be partial or outdated after edits. Check the marks and tooltips in the [Script editor](Script-editor#evaluation-and-status), and press **Evaluate** when additional computation is needed.

## Other analysis windows

The [Ramachandran](Ramachandran) and [Shape space](Shape-space) windows use configurable **layers**, not Timeline series or script procedures named `ramachandran()` and `shapespace()`. See [Working with layers](Working-with-layers).

[Density Volume](Density-volume) shows one selected script volume at a time, with its own rendering settings. The Script Editor exports evaluated properties; it does not export the plot's visual styling. See [Import and export](Import-and-export).
