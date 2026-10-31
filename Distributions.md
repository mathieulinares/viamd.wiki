# Distributions

The Distributions window shows histograms of values over trajectory frames and distributions computed by the [script](Script-editor), such as `rdf`. Open it with **Windows > Distributions**.

> **Image placeholder:** the current Distributions window with two subplots and one script property compared over named periods.

## Add and arrange series

Use **Properties**, drag a property mark from the Script editor, or drag a row from [Attributes](Attributes) or [System > Series](System-window#series). A temporal series dragged from the Timeline can also be dropped here to show the distribution of its values.

The **Properties** menu separates **Script**, **Script, over a period**, and **Loaded along the run**. The period section appears when you have marked periods in the Timeline. A property with several members can also offer an aggregate distribution over all members.

Use **Subplots** to add plots or clear them. Drag a legend entry to move a series between subplots. Drop it outside the plots, or use **Remove** in its legend editor, to remove it.

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Reset the view | double click |
| Play and pause | <kbd>Space</kbd> |
| Show or hide a series | click its legend entry |
| Edit a series | right click its legend entry |

## Compare periods

Mark and name the parts of the run in the [Timeline](Timeline). See [Periods and markers](Periods-and-markers) for creation and editing.

There are two ways to compare a script property:

- **One series with several curves:** right click its legend entry and choose **All frames** and named periods under **Periods**. Each period uses its own color. Pulling a period out of the Timeline lane onto the legend adds it to that series; dropping it onto the plot adds it to every script series there.
- **Separate series:** use **Properties > Script, over a period > [period name]**, then choose the property. This gives a named entry such as `d1 (Bound)` that you can style or move separately.

Hovering a Timeline period previews its distribution as a dashed curve. Hovering a period curve highlights the matching Timeline period and shows its frame coverage in the tooltip.

> **Image placeholder:** the legend editor's Periods list and a tooltip comparing the values and frame counts for All frames and two named periods.

Period comparisons are available for script properties. For loaded energy or table values, first read them with `attr(...)` in the script and evaluate that property.

A temporal property's histogram can be rebuilt from values already evaluated. If a result needs additional frames or period-specific computation, press **Evaluate** in the Script editor. Moving a period does not start computation automatically. Check partial/outdated labels and tooltips before interpreting the result.

## Style and bins

The legend editor offers **Line**, **Area** or **Bars**, color and population settings, and **Num Bins**. Bars also have **Bar Width**.

Bin counts range from 32 to 1024 in powers of two. A script-computed distribution can be coarsened only to a compatible divisor of its evaluated resolution; changing the plot's bins does not reevaluate the script at a finer resolution.

For histograms built from temporal values, **Smooth** applies a Gaussian kernel; adjust its bandwidth in the legend editor. Periodic values, such as dihedrals, wrap around the period, including when smoothed. On a periodic axis, drag to turn the view or right-click to choose where to cut it. The cut changes the display, not the data.

## Export

Open **Script Editor > File > Export**, choose **Distribution**, then the property over all frames or over a named period. Set **Num Bins** and write XVG or CSV. Export selects a result, not a picture of the subplot or all its comparison curves at once. See [Import and export](Import-and-export).
