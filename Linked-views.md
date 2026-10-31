# Linked views

VIAMD presents the same simulation in several views: the 3D structure, properties over time, distributions, and specialized analysis plots. Some interactions connect those views by highlighting or selecting corresponding data.

## Examples of cross-view feedback

- **Selection and structure:** Selections in the Ramachandran plot correspond to residues in the 3D view. In Shape Space, hovering over a point highlights its structure in 3D.
- **Properties and structure:** Hover over a script series in the [Timeline](Timeline) to see its associated atoms or geometry in the 3D view.
- **Periods and distributions:** Mark a period in the Timeline and use it in [Distributions](Distributions) or a period-based analysis layer. Hovering over a period previews its distribution; hovering over a period curve highlights the matching period in the Timeline.
- **Current frame:** Changing the current frame updates the 3D view and analysis layers configured to show that frame. Layers displaying all frames or a named period instead summarize those frames.

## Try a simple workflow

1. Select atoms in the 3D view and use the right-click **Script** menu to create a property, such as a distance between two atoms.
2. Evaluate the property in the Script Editor and add it to the Timeline.
3. Hover over the series to see its associated atoms or geometry in the 3D view.
4. Mark a period in the Timeline, then compare the property's distribution over that period.

These connections are view-specific; selecting atoms or marking a period does not automatically filter every view. Some results also require explicit evaluation. See [Selection](Selection), [Filtering](Filtering), [Periods and markers](Periods-and-markers), and [Working with layers](Working-with-layers) for details.
