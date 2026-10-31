# Periods and markers

A **period** is a named span of trajectory frames. A **marker** is a period whose first and last frame are the same. Use periods to annotate events and compare parts of a trajectory without changing the atoms or the source files.

Open **Windows > Timelines**. The period lane sits above the plots and shares their time axis.

> **Image placeholder:** the Timeline with two named periods and a single-frame marker above the plots, with one period highlighted in the plots below.

## Create and edit

| Action | Input |
|---|---|
| Mark a period | <kbd>Shift</kbd> + left drag in a Timeline plot or its period lane |
| Mark one frame | <kbd>Shift</kbd> + left click |
| Move a period | drag its bar |
| Change its first or last frame | drag an end handle |
| Rename | double click the period |
| Edit its name, note, color and frame limits | right click the period |
| Delete | **Delete** in the editor, or <kbd>Delete</kbd> with the pointer over the period |
| Cancel a move, resize or creation | <kbd>Esc</kbd> |

After creating a period, enter a name such as `Bound`, `Unbound` or `Production`. Hover it to read its frame limits, time interval and note. Both endpoint frames are included. Frame numbers start at zero: frames 100 to 199 contain 100 frames.

The **Periods** menu offers **One lane**, **Lane per period**, and **Shade every period in the plots**. Without the last option, hovering a period highlights its span. A marker is drawn as a line rather than a shaded interval.

## Fixed and following periods

Right click a period and choose:

- **Fixed**: **Frames** are absolute frame numbers.
- **Follows the current frame**: **Offsets** are relative to the current frame. For example, `-25` to `25` covers up to 51 frames around it; `-59` to `0` covers up to 60 frames ending at it.

Turning following on centers the period on the current frame while preserving its extent. Turning it off fixes the frames it covers now. Only frames inside the trajectory are used, so a following period can contain fewer frames near either end.

> **Image placeholder:** the period editor with Name, Note, Color, Fixed / Follows the current frame, and the two Offsets fields.

## Compare distributions

1. Define and evaluate a property in the [Script editor](Script-editor).
2. Add it to a [Distributions](Distributions) subplot.
3. Right click its legend entry. Under **Periods**, keep **All frames** and tick the named periods to compare.

Each selected period adds a curve in the period's color. Alternatively, pull a period well out of the Timeline lane and drop it onto a distribution legend entry to add it to that series, or onto the plot to add it to every script series in the subplot.

Hovering a period in the Timeline previews its distribution with a dashed curve. Dropping it, or ticking it in the legend editor, keeps the comparison.

The **Properties > Script, over a period** menus also let you add a property over a named period as a separate series. See [Distributions](Distributions#compare-periods).

> **Image placeholder:** a distance distribution over All frames, Bound and Unbound, beside the Timeline periods; the legend editor shows the selected periods.

## Evaluation and frame coverage

A histogram of an already evaluated temporal property can use the values of the period immediately. Changing a period does not automatically start a new script evaluation.

Some results, notably an SDF volume over a period, need additional computation. Use the [Script editor](Script-editor#evaluation-and-status) to see what is pending and press **Evaluate** when needed. A partially evaluated curve is not a complete result: hover it to check how many frames are available.

Period comparisons in the Distributions legend apply to **script properties**, not directly to series loaded from energy or table files. To compare loaded values over periods, read the attribute in the script, for example:

```
potential = attr("edr/potential");
```

Then evaluate and plot `potential`.

## Other uses

- **Structure Export > Frames to Export** lists named periods so you can export their frames.
- The **Density Volume > Property** menu offers script volumes over periods.
- [Ramachandran](Ramachandran) and [Shape space](Shape-space) can create a layer for a named period or use a period in a layer's **Frames** settings. A period can also be dragged from the Timeline into either window.

These windows do not all use the same controls. A period names the frames; each window chooses how to display them.

## Workspaces and older files

Names, notes, colors, frame limits, following mode and lane settings are saved in the [workspace](Load-data-and-workspaces#saving-and-opening-workspaces). The series that refer to a period keep that reference when the workspace is reopened.

Periods replace the older single Timeline time filter. When a workspace with that filter is read, it is converted to a period and the older filtered views are associated with it. For atom selections, use [Filtering](Filtering#atom-filter): atom filters and trajectory periods are different things.
