# Timeline

The Timeline shows properties as a function of time. Open it with **Windows > Timelines**. Evaluate properties in the [Script editor](Script-editor), or load a file containing values such as energies, then add the series you want to inspect.

> **Image placeholder:** the current Timelines window with named periods above three subplots, a current-frame cursor, and the Properties, Periods and Subplots menus.

## Adding series

- Click a property in **Properties**, or drag it into a subplot.
- Drag the status mark beside a property in the [Script editor](Script-editor#property-marks).
- Drag a plottable row from [Attributes](Attributes), or a series from the [System window](System-window#series).

**Properties** separates **Script** from **Loaded along the run**. A script property with several members can also offer its mean, mean with a standard-deviation band, or extent. These summarize the members at each frame, not different periods of time.

Loaded series keep their own sampling times: an energy file sampled more often than the coordinates is not reduced to one value per trajectory frame.

Use **Subplots > Add Subplot** or **Num Subplots** to separate quantities. Their time axes stay linked. **Clear All** removes the plotted series, not the loaded data or the script.

## Moving around

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Jump to a frame | <kbd>Ctrl</kbd> + left click or drag |
| Reset the plot view | double click |
| Play and pause | <kbd>Space</kbd> |

Hover a script series to see its associated atoms or geometry in the 3D view.

## Periods and markers

Use <kbd>Shift</kbd> + drag to mark a period, or <kbd>Shift</kbd> + click for a single-frame marker. The lane above the plots holds their names and handles. Right click a period to annotate it, change its color, or make it follow the current frame.

The **Periods** menu controls the lane layout and shading. See [Periods and markers](Periods-and-markers) for the full controls and how to compare distributions over those frames.

Periods do not hide the rest of the Timeline. They identify parts of the trajectory for annotation and for views that explicitly use them. The older **Filter** menu and **(filtered)** property entries have been replaced by named periods.

## Styling and moving a series

Right click a legend entry to edit its **Plot Type**, **Color**, and the marker or population settings available for that series. Use separate subplots when units differ.

> **Image placeholder:** the current Timeline legend editor, showing Remove, Plot Type and color/population controls.

Click a legend entry to show or hide the series. Drag it to another subplot to move it, or outside the plots to remove it. **Remove** in the legend editor also removes it.

## Periodic values

Periodic script values such as dihedrals wrap around their period rather than having unrelated ends. When a subplot uses a periodic axis, drag the axis to turn it or right-click it to choose where to cut the displayed period, including a cut in a sparsely populated region. This changes the view, not the underlying values. Population summaries use circular statistics for periodic quantities.

## Evaluation status

Script edits do not silently recompute the trajectory. Previously evaluated results remain visible; outdated results are faded and their labels or tooltips indicate their status. Partial results report their available frame count. Return to the [Script editor](Script-editor#evaluation-and-status) and press **Evaluate** to bring them up to date.

## Export

Open **Script Editor > File > Export**, choose **Temporal**, and select the property to write as XVG or CSV. See [Import and export](Import-and-export). The Timeline itself has no Export menu.
