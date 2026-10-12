# Contributing to the docs

## Style

- Keys are written with `<kbd>`: <kbd>Shift</kbd> + left click, <kbd>Ctrl</kbd> + <kbd>S</kbd>.
- Menu paths use `>`: **File > Load Data**. UI labels are bold.
- Script code and file names are `code`.
- One instruction per sentence. Use the imperative: "Select two atoms".
- Use the names of the windows as they appear in the GUI: Timeline, Distributions, Ramachandran, Shape space, Density volume.

## Pages and links

- Page names are short and written with dashes: `Density-volume`. No numeric prefixes.
- Link to other pages relatively: `[Timeline](Timeline)`, `[Selection](Spatial-view#selection)`.
- A page starts with one `#` title and has no other `#` heading.

## Images

- Store them in `img/<page>/` and link them relatively. Do not upload them through the GitHub web editor.
- Name them `<page>-<what>.png`.
- Take screenshots with the same dataset, window size and theme. The example workspaces in the VIAMD repository (`docs/examples/`) are the reference.

## Features that are not released yet

Put a note at the top of the page: "Requires VIAMD version X or newer".
