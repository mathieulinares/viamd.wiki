# Density volume

The Density Volume window displays one evaluated script volume, such as a spatial distribution function (SDF), around its reference structure. Open **Windows > Density Volume**.

> **Image placeholder:** the current Density Volume window with the Property menu, one SDF isosurface and the settings panel.

## Choose a volume

Define an `sdf(...)` property in the [Script editor](Script-editor) and press **Evaluate**. Select it from the window's **Property** menu, including a named [period](Periods-and-markers) when available, or drag its volume mark from the Script Editor or [Attributes](Attributes) onto the canvas. For an array of volumes, choose the member in the Property menu.

The window shows **one selected volume at a time**. Selecting another replaces it; it does not add a second simultaneous volume. A period-specific SDF may require additional computation: check its evaluation status and press **Evaluate** as needed.

## Render and inspect

Open the settings panel with the sliders button in the menu bar.

- **Rendering:** choose **Off**, **Direct volume rendering**, or **Isosurfaces**. These modes are mutually exclusive. DVR offers a color scale and opacity controls; isosurfaces support multiple isovalues, each with its own color.
- **Reference structures:** show the reference alone or superimpose structures used to accumulate the volume. Add multiple representations with their own filters, types and colors for different parts of those structures. When the ensemble is limited, the panel reports how many structures are shown.
- **Clipping:** restrict the displayed volume along the axes.
- **Overlays:** configure the bounding box, legend and coordinate widget where available.

The canvas has its own camera. Rotate, translate and zoom as in the [spatial view](Spatial-view#moving-around). The selected property, settings and reference representations are saved in the [workspace](Load-data-and-workspaces#saving-and-opening-workspaces).

## Export

Use **Script Editor > File > Export**, choose **Density Volume** as the data type, and select an evaluated volume, including a period-specific result when available, to write a `.cube` file. See [Import and export](Import-and-export). The Density Volume window has no multi-volume chip or export menu.

For an example, see [Tutorial 3](Tutorial-3-Amyloid-probes#spatial-distribution-function).
