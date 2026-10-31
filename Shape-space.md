# Shape space

The Shape space window shows how linear, planar or isotropic the shape of one or more structures is. Open **Windows > Shapespace**. A triangle corner corresponds to each limiting shape; positions between the corners combine the three weights.

> **Image placeholder:** the current Shapespace window with the layer sidebar and points colored by structure over the shape triangle.

## Create and configure layers

Use **+** in the sidebar for a **Current frame**, **All frames** or named **Period** layer, or for a **Group**. Select a layer to edit its **structures** filter, **by mass** choice, frames and style. See [Working with layers](Working-with-layers) for arranging layers and group contexts.

The filter returns one structure for each atom set it selects. For example, `residue(:)` gives one structure per residue; an empty filter uses all atoms as one structure. Named script or stored selections can also be used. Choose the current frame, all frames or a named period, or drag a period from the Timeline onto the plot.

If the filter depends on coordinates, its structures for a layer over frames are taken in the frame where the filter was evaluated, not reselected for every frame. Check for invalid filters or missing periods before interpreting a layer.

Choose **Points**, **Contours** or **Heatmap**. Point colors can identify the **layer**, **structure**, or **time**. Density settings include opacity, contour levels and a Gaussian bandwidth; the bandwidth can be chosen automatically or set manually. A large points layer can skip frames to limit the points drawn; its inspector reports the stride.

## Interact

| Action | Input |
|---|---|
| Zoom / pan | mouse wheel / left drag |
| Fit the view | double-click the plot or use the fit button |
| Select structures | <kbd>Shift</kbd> + left click a point or drag a region |
| Deselect structures | <kbd>Shift</kbd> + right drag |
| Jump to a point's frame | click the point |
| Play / pause | <kbd>Space</kbd> |

Hover a point to inspect it and highlight its structure in the 3D view. A selection made in the plot can be sent to the script from the spatial-view **Script** context menu.

## Export and script

Select an evaluated layer over frames and use the toolbar **Export > CSV** or **XVG**. The export writes linear, planar and isotropic weights for every evaluated frame of the selected layer's structures. **Even when the layer displays a period, the export is not restricted to that period.** A current-frame-only layer cannot be exported this way.

Shape space layers are not `shapespace()` script properties. For separate script values, the [language reference](Language-reference#shape_weights) describes `shape_weights(...)`, for example:

```mdscript
{lin, plan, iso} = shape_weights(all());
```

See [Tutorial 3](Tutorial-3-Amyloid-probes) for a selection-based Shape space workflow.
