# Working with layers

[Ramachandran](Ramachandran) and [Shape space](Shape-space) each have a sidebar of independent analysis **layers**. A layer specifies what is analyzed, which frames to use, and how the result is drawn. Layers are not Timeline or Distributions legend series.

> **Image placeholder:** the current layer sidebar, showing a group, an all-frames contour layer, and a current-frame points layer.

## Create and organize

1. Open the window and use **+** in its layer sidebar. Choose a source or frame range appropriate to that window.
2. Select the layer to edit its settings, including an optional atom filter, frames, and style. An empty filter uses the available system; a selection layer can follow the active selection where offered.
3. Use the eye to show or hide a layer. Drag rows to reorder them or place a layer in a group. The row's context menu offers actions such as rename, duplicate and delete.
4. Add a **Group** to organize layers or apply a shared selection/context. Hiding a group hides its children. Analysis layer groups are top-level groups; they do not nest.

Layers may show the **current frame**, **all frames**, or a named [period](Periods-and-markers). A period specifies frame coverage, while the layer specifies the structure and style. You can drag a period from the Timeline into an analysis window to create a period layer.

## Styles and interpretation

Depending on the window, use points for individual observations, contours or a heatmap for their density. Adjust opacity, color and density settings in the selected layer. A contour or heatmap summarizes that layer's observations; changing the filter, frames or bandwidth changes what is summarized.

The windows have different sources: Ramachandran can add a reference layer and filter by residue class; Shape space evaluates shapes of selected structures and can color points by structure or time. Their selections, exports and available settings are described on their own pages.

## Distinct kinds of groups

- **Analysis layer groups** organize layers in one analysis window and may provide a shared context.
- **Representation groups** organize 3D representations and can nest; see [Representations](Representations#groups-and-context).
- A **stored or script selection** names atoms that may be used in a filter; see [Selection](Selection#stored-selections).

The layers and their settings are saved in a [workspace](Load-data-and-workspaces#saving-and-opening-workspaces). A missing or invalid filter, period, or incomplete evaluation should be resolved before interpreting a plot.
