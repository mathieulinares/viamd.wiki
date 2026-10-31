# Ramachandran

The Ramachandran window shows the protein-backbone angles φ and ψ of recognized residues. Open **Windows > Ramachandran**. Its plot is built from [analysis layers](Working-with-layers), not from `ramachandran()` script properties.

> **Image placeholder:** the current Ramachandran window with its layer sidebar, reference contours and points for the current frame.

## Create layers

Use **+** in the layer sidebar:

| Choice | What it shows |
|---|---|
| **Current frame** | The chosen residues in the displayed frame, initially as points. |
| **All frames** | Their distribution over the trajectory, initially as contours. |
| **Period** | Their distribution over one named [period](Periods-and-markers). |
| **Selection** | The active selection, following it as it changes. |
| **Reference** | Favored and allowed regions from the reference distribution. |
| **Group** | An organizing group with an optional shared subset. |

Select a layer to edit it. A system layer's **residues** filter picks the residues whose Cα atoms it matches; an empty filter uses all available residues, or the group's subset. The pointer button switches between the filter and following the active selection. Set **frames** to the current frame, all frames or a named period. You can also drag a period from the Timeline onto the plot.

If a filter depends on coordinates, its subset for a layer over frames is taken in the frame where it was evaluated; it is not recomputed separately for every trajectory frame. Invalid filters, missing periods or absent backbone angles can leave a layer empty.

## Compare and style

The toolbar offers a four-panel view and individual **All**, **General**, **Gly**, **Pro** and **Pre-Pro** views. The four-panel view separates the residue classes; **All** combines residues in one plot with the general reference.

Choose **Points**, **Contours** or **Heatmap** for a system layer. Point settings include color, point size and, for observations across frames, coloring by time. Contour levels enclose chosen fractions of samples; density layers offer a Gaussian bandwidth and opacity. Reference contours show favored and allowed regions. You can overlay a current-frame points layer on an all-frames or period density and a reference layer, each with its own visibility and style.

The sidebar reports residue and observation counts and their distribution among reference regions. Large point layers can skip frames to limit the number drawn; the layer indicates the stride. This does not mean that each drawn point represents a distinct residue.

## Interact

| Action | Input |
|---|---|
| Zoom / pan | mouse wheel / left drag |
| Fit the view | double-click a plot or use the fit button |
| Select residues | <kbd>Shift</kbd> + left drag |
| Deselect residues | <kbd>Shift</kbd> + right drag |
| Play / pause | <kbd>Space</kbd> |

Plot selection and the 3D selection refer to the same residues. See [Selection](Selection) for storing or using a selection and [Working with layers](Working-with-layers) for groups and workspace persistence. The window does not provide the old script-property chip or Ramachandran export menus.
