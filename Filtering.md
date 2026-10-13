# Filtering

"Filter" means two different things in VIAMD. Both keep a part of the data and leave the rest out.

| | What it keeps | Where you use it |
|---|---|---|
| **Atom filter** | some atoms | [Representations](Representations), the Selection Query, [Structure export](Structure-export), stored selections, the [script](Script-editor) |
| **Time filter** | some frames | the [Timeline](Timeline) and the [Distributions](Distributions) |

## Atom filter

An atom filter is a text expression of the [language](Language-reference) that gives a set of atoms. The same expression works everywhere an atom filter is asked for.

| Expression | Atoms |
|---|---|
| `protein`, `water`, `ion` | what the system knows to be a protein, water or an ion |
| `resname("AIN")` | the residues called AIN |
| `protein and within(5.0, resname("AIN"))` | the protein atoms within 5 Å of the aspirin |
| `residue(protein and within(5.0, resname("AIN")))` | the whole residues that have an atom within 5 Å |
| `not water`, `a or b` | the other atoms, and the union |
| `pocket` | a stored selection or a script identifier called `pocket` |

A filter that depends on the frame, such as `within`, gives a different set at each frame. A representation keeps the set of the frame it was made at unless its **auto-update** box is ticked (see [Representations](Representations)). The field is marked as invalid when the expression cannot be evaluated.

Where an atom filter is used:

* a **representation** shows the atoms of its filter;
* **Selection > Query** selects the atoms of the expression and previews them while you type (see [Spatial view](Spatial-view#selecting));
* **Structure Export > Query** writes them to a file;
* a script identifier or a stored selection gives a name to a set, to reuse in any of the above.

## Time filter

The time filter keeps a range of frames. Open the **Filter** menu of the [Timeline](Timeline) and tick **Enabled**.

![The Filter menu of the Timeline](img/Filtering/timeline-filter-menu.png)

* Drag the two handles of the range in the Timeline to choose the frames.
* **Temporal Window** replaces the range by a window around the current frame, **Extent (frames)** wide, so the filter follows the animation. The handles are then disabled.

Enabling the filter does not draw anything by itself. The script is also evaluated over the frames of the filter, and the result is offered as **(filtered)** entries in the **Properties** menu of the Timeline and of the Distributions, under *Script, over the timeline filter*.

![The Properties menu of the Distributions with the filtered entries](img/Filtering/distributions-properties.png)

Add the entry next to the one for the full trajectory to compare them. In the example the distance to the pocket (`d1`) is short while the aspirin is bound, which the filtered distribution (orange) shows, and spread over the whole range for the full trajectory (the other colour).

![The distributions of dih1 and d1 over the whole run and over the filtered frames](img/Filtering/filtered-distributions.png)

A filtered evaluation is a series of its own: it can be dragged, styled and exported like any other (see [Working with series](Working-with-series)).

### Filtering from the Distributions

You can also filter from the other side. Drag the range at the edge of a distribution plot to keep, for example, only short distances. The frames that match are shaded in the Timeline, so you see when the property was in that range.

### Other uses of the frame range

* **Structure Export > Frames to Export > Active Frame Range** writes the frames of the filter.
