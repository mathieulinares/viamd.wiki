# Filtering

An **atom filter** chooses atoms. A **period** chooses trajectory frames. They are independent: you can measure a filtered set of atoms and compare the result over several periods.

| What you want | Use |
|---|---|
| Show, select or export some atoms | an atom filter |
| Annotate an event or compare parts of a trajectory | [Periods and markers](Periods-and-markers) |
| Narrow the rows of a table | that table's search/filter box |

## Atom filter

An atom filter is an expression of the [language](Language-reference) that returns atoms.

| Expression | Atoms |
|---|---|
| `protein`, `water`, `ion`, `lipid`, `nucleic` | the corresponding kinds recognized in the system |
| `resname("AIN")` | residues called AIN |
| `protein and within(5.0, resname("AIN"))` | protein atoms within 5 Å of the aspirin |
| `residue(protein and within(5.0, resname("AIN")))` | whole residues with an atom within that distance |
| `not water`, `a or b` | the complement, or union, of atom sets |
| `pocket` | a stored selection or script identifier called `pocket` |

Use filters in [Representations](Representations), **Selection > Query**, [Structure Export](Structure-export), or the [Script editor](Script-editor).

### Completion and errors

Filter fields suggest names and arguments as you type. <kbd>Ctrl</kbd> + <kbd>Space</kbd> requests suggestions, the arrow keys select one, and <kbd>Enter</kbd> accepts it. <kbd>Esc</kbd> dismisses the suggestions. When a list is open, accepting a suggestion is separate from applying the completed query.

Invalid expressions are marked in the field. Hover to read the error rather than assuming an empty result means that no atoms match.

> **Image placeholder:** a representation filter with completion suggestions, and an invalid expression with its error tooltip.

### Context and changing frames

A filter normally sees the whole system. A [representation group](Representations#groups-and-context) can give its children a smaller **context**. For example, `residue(1)` then means the first residue of that context, not the first residue of the full system.

Expressions such as `within(...)` can depend on the current coordinates. In a representation, **auto-update** reevaluates the filter and colors as frames change. With it off, use **update** to refresh manually. A Selection Query previews the current frame; applying it stores that selection, not a rule that continually changes the active selection.

## Time filter

The older single Timeline **Filter** menu, **Temporal Window**, and **(filtered)** entries are replaced by named [periods](Periods-and-markers). Create a fixed span or a period that follows the current frame, then choose it in the view that should use it.

- [Distributions](Distributions#compare-periods): compare script properties over several periods.
- [Structure Export](Structure-export): select a period in **Frames to Export**.
- Period-aware analysis views: choose the named period with that window's controls.

Opening an older workspace converts its time filter to a period. Atom filter expressions do not need to change.
