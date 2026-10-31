# Visual feedback and linked views

Visual feedback helps you see what an interaction refers to, for example by highlighting atoms in the 3D view. VIAMD also links views of the same simulation: an interaction in one view can highlight or select corresponding data in another.

## Examples

- **Selection preview:** [Selection Query](Selection#query) highlights matching atoms as you type; apply the query to set the active selection.
- **Selection and structure:** Selections in the [Ramachandran](Ramachandran) plot correspond to residues in the 3D view. In [Shape Space](Shape-space), hovering over a point highlights its structure in 3D.
- **Properties and structure:** Hover over a script series in the [Timeline](Timeline) to see its associated atoms or geometry in the 3D view.
- **Rings:** Hover a ring in the [Ring Pucker](Ring-pucker) table or maps to highlight its atoms in the 3D view.
- **Excited states:** Select a peak in the [Response](Spectra) window to select that state in [Transition Analysis](Transition-analysis) and Charge Transfer Analysis, and the other way round.
- **Core holes:** Hover an XPS peak to highlight its atom in the 3D view and its core orbital in the Orbital Grid.
- **Critical points:** Hover over or select a row in the [Critical Points](Critical-points) window to highlight or select that point in the 3D view.
- **Periods and distributions:** Mark a period in the Timeline and use it in [Distributions](Distributions) or a period-based analysis layer. Hovering over a Timeline period previews a script property's distribution; hovering over a period curve highlights the matching period in the Timeline.
- **Current frame:** Changing the current frame updates the 3D view and analysis layers configured to show that frame. Layers displaying all frames or a named period instead summarize those frames.

## Try a simple workflow

1. Select atoms in the 3D view and use the right-click **Script** menu to create a property, such as a distance between two atoms.
2. Evaluate the property in the Script Editor and add it to the Timeline.
3. Hover over the series to see its associated atoms or geometry in the 3D view.
4. Mark a period in the Timeline, then compare the property's distribution over that period.

These connections are view-specific; selecting atoms or marking a period does not automatically filter every view. Some results also require explicit evaluation. See [Selection](Selection), [Filtering](Filtering), [Periods and markers](Periods-and-markers), and [Working with layers](Working-with-layers) for details.
