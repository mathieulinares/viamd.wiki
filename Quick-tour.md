# Quick tour

> **Image placeholder:** the current VIAMD interface with the spatial view, grouped Representations, Animation with Stride, Script Editor with property marks, and Timeline with periods.

This page names the main parts of VIAMD. The text describes the current upstream development version; an older downloaded binary may have different controls.

## The window

- **Spatial view**: the 3D system, selection and focus. See [Spatial view](Spatial-view).
- **Representations**: what is shown, with types, filters, colors and groups. See [Representations](Representations).
- **Animation**: time, playback, interpolation and stride. See [Animation](Animation).
- **System**: loaded files, composition, atom types, trajectory and supplemental series. See [System window](System-window).
- **Attributes**: data paths and values that can be dragged into compatible plots. See [Attributes](Attributes).
- **Script Editor**: expressions, explicit evaluation and per-property status marks. See [Script editor](Script-editor).
- **Timelines**: properties over time, plus named periods and markers. See [Timeline](Timeline).
- **Distributions**: histograms and computed distributions, including comparisons over periods. See [Distributions](Distributions).

Specialized analysis windows include [Ramachandran](Ramachandran), [Shape space](Shape-space), [Density volume](Density-volume) and [Contacts](Contacts). Some of their wiki pages describe planned unified-series features and retain their version notices.

## The menu bar

| Menu | Purpose |
|---|---|
| **File** | open data, open or save a workspace |
| **Visuals** | camera, shading and rendering quality |
| **Windows** | show or hide application windows, including Script Reference, Attributes, System, Structure Export and Profiler |
| **Selection** | selection granularity, query, grow and stored selections |
| **Screenshot** | save an image of the view or interface |
| **Operations** | center, wrap, make whole or recompute bonds |
| **Settings** | units, font size, representation retention and focus behavior |

## A first session

1. [Load a structure and trajectory](Load-data-and-workspaces), then check **System**.
2. Rotate and zoom the [spatial view](Spatial-view). Show or hide [representations](Representations) to reduce clutter.
3. Select atoms with <kbd>Shift</kbd> + left click, then use **Script** in the right-click context menu to create a property.
4. Press **Evaluate** in the Script Editor. Drag the property's status mark into a Timeline subplot.
5. Mark an interval with <kbd>Shift</kbd> + drag in the Timeline, then name it. Add the property to Distributions and choose periods in its legend editor to compare them.
6. Save the workspace.

Use <kbd>F1</kbd> over a script procedure for its reference. Use <kbd>F2</kbd> in the spatial view to frame highlighted or selected atoms.

## Two different kinds of period

[Periods and markers](Periods-and-markers) are spans of **time** used to annotate and analyze a run. [Periodic images](Periodic-images) repeat the drawing in neighboring **spatial cells**. Neither changes the input files.
