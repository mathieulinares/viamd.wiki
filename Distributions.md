# Distributions

The Distributions window plots the distribution of properties evaluated in the [script](Script-editor): a histogram of the values over the trajectory, or a distribution computed by the script itself, such as `rdf`. Open it with **Windows > Distributions**.

![The Distributions window with two subplots](img/Distributions/distributions.png)

It works like the [Timeline](Timeline): add series by clicking in **Properties** or by dragging from the window or from the [Attributes](Attributes) window or the **Series** of the [System window](System-window#series), use several subplots, and style series from their legend with a right click. Several distributions can share a plot.

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Reset the view | double click |
| Play and pause | <kbd>Space</kbd> |

The window is linked to the Timeline and the 3D view: hovering a distribution shows where in the Timeline and in the structure those values occur.

## Filtering

Enable the time filter in the [Timeline](Timeline), then add the **(filtered)** entry of a property from the **Properties** menu to compare it with the full trajectory. You can also drag the range at the edge of a plot to keep only some values, and the matching frames are shaded in the Timeline. See [Filtering](Filtering).

## Bins

The number of bins is set per series in the legend editor. A distribution computed by the script, such as an RDF, can only be coarsened to a divisor of the resolution it was evaluated at.

## Export

The **Export** entry opens [Import and export](Import-and-export) with the first series selected.

## Try it

Open the [showcase workspace](Example-workspaces) and look at the two series of its Distributions window.
