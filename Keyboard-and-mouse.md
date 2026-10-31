# Keyboard and mouse

## Spatial view

| Action | Input |
|---|---|
| Rotate | left mouse button, drag |
| Translate | right mouse button, drag |
| Zoom | mouse wheel |
| Recenter and focus on an atom | double click the atom |
| Reset the view | double click the background |
| Select atoms | <kbd>Shift</kbd> + left click |
| Deselect atoms | <kbd>Shift</kbd> + right click |
| Context menu of a selection or an atom | right click |
| Recenter the view on the highlighted atoms, or on the selection if nothing is highlighted | <kbd>F2</kbd> (not while the script editor has the focus) |

## Playback

| Action | Input |
|---|---|
| Play and pause | <kbd>Space</kbd>. At the end of the trajectory it starts again from the beginning |
| Previous or next frame | <kbd>←</kbd> and <kbd>→</kbd> |
| Ten frames at a time | <kbd>Ctrl</kbd> + <kbd>←</kbd> or <kbd>→</kbd> |

<kbd>Space</kbd> plays and pauses in the plot windows too. On the separate `video` branch, it plays the movie while the Movie window is open; see the [Movie maker](Movie-maker).

## Plot windows

| Action | Input |
|---|---|
| Zoom | mouse wheel |
| Pan | left mouse button, drag |
| Reset the view | double click |
| Jump to a frame (Timeline) | <kbd>Ctrl</kbd> + left click |
| Select residues or structures (Ramachandran, Shape space) | <kbd>Shift</kbd> + left click or drag |
| Deselect residues or structures (Ramachandran, Shape space) | <kbd>Shift</kbd> + right click or drag |
| Edit a series | right click its legend entry |
| Show or hide a series | click its legend entry |
| Move or remove a series | drag its legend entry to another subplot or outside the plots; alternatively, use **Remove** in its legend menu |

See [Working with series](Working-with-series).

### Timeline periods

| Action | Input |
|---|---|
| Create a period | <kbd>Shift</kbd> + left drag in a Timeline plot or period lane |
| Create a marker | <kbd>Shift</kbd> + left click |
| Move or resize | drag the period bar or an end handle |
| Rename | double click the period |
| Edit note, color, frames or following mode | right click the period |
| Remove the hovered period | <kbd>Delete</kbd> |
| Cancel creation, move or resize | <kbd>Esc</kbd> |
| Add a period to a distribution comparison | pull it out of the lane and drop onto a distribution plot or script-series legend |

See [Periods and markers](Periods-and-markers).

## Script editor

| Action | Input |
|---|---|
| Evaluate the script | <kbd>Shift</kbd> + <kbd>Enter</kbd>, or the **Evaluate** button |
| Comment a line | `#` at the start of the line |
| See what an expression selects | hover it |
| Open the reference at the name under the mouse, or at the text cursor | <kbd>F1</kbd> |
| Plot a property | drag its mark beside the line numbers into a compatible window |

### Atom-filter completion

| Action | Input |
|---|---|
| Request suggestions | <kbd>Ctrl</kbd> + <kbd>Space</kbd> |
| Choose a suggestion | <kbd>↑</kbd> or <kbd>↓</kbd> |
| Accept a suggestion | <kbd>Enter</kbd> |
| Dismiss suggestions | <kbd>Esc</kbd> |

When a completion list is open, accepting a suggestion is separate from applying the query. See [Filtering](Filtering#completion-and-errors).

## Everywhere

| Action | Input |
|---|---|
| Open a file | <kbd>Ctrl</kbd>+<kbd>L</kbd> |
| Open a workspace | <kbd>Ctrl</kbd>+<kbd>O</kbd> |
| Save the workspace | <kbd>Ctrl</kbd>+<kbd>S</kbd> |
| Open the [Attributes](Attributes) window | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> |
| Open the debug window | <kbd>F11</kbd> |
| Recompile the shaders (for developers) | <kbd>F5</kbd> |

## Movie maker

The [Movie maker](Movie-maker) is on the separate `video` branch. Its main keys: <kbd>K</kbd> adds a keyframe, <kbd>Tab</kbd> switches between Scene view and Movie preview, <kbd>Space</kbd> plays the movie, <kbd>Esc</kbd> stops a recording, <kbd>Ctrl</kbd>+<kbd>Z</kbd> and <kbd>Ctrl</kbd>+<kbd>Y</kbd> undo and redo.
