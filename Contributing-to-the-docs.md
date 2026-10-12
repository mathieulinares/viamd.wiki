# Contributing to the docs

## Style

- Keys are written with `<kbd>`: <kbd>Shift</kbd> + left click, <kbd>Ctrl</kbd> + <kbd>S</kbd>.
- Menu paths use `>`: **File > Open File...**. UI labels are bold.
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

## Language reference

[Language reference](Language-reference) is a copy of `docs/script_reference.md` of mdlib, which is also the in-application help. Do not edit it in the wiki. To update it, copy the file and keep the header lines of the page:

```
{ head -n 4 Language-reference.md; tail -n +2 /path/to/mdlib/docs/script_reference.md; } > new.md && mv new.md Language-reference.md
```

## Features that are not released yet

Put a note at the top of the page: "Requires VIAMD version X or newer".

## Example workspaces

Workspaces live in `examples/` and are linked from [Example workspaces](Example-workspaces) with raw links of the form `https://raw.githubusercontent.com/wiki/<owner>/viamd/examples/<file>`. When the wiki moves to another owner, replace the owner in that page.

## Screenshots to take

Each is a `TODO screenshot` comment in the page source. Use `showcase_gui.via` unless noted, with the window at a fixed size.

| Page | Screenshot |
|---|---|
| [Quick tour](Quick-tour) | the whole window with the main parts numbered |
| [Timeline](Timeline) | two subplots and the legend |
| [Distributions](Distributions) | full and filtered series |
| [Ramachandran](Ramachandran) | two chips and the **Create Property** row |
| [Shape space](Shape-space) | the triangle with two chips |
| [Density volume](Density-volume) | two layers and the chips |
| [Attributes](Attributes) | the table, filtered, with a drag in progress |
| [Output and timing](Movie-output-and-timing) | the Output tab; the Timing tab with the keyframe table |
| [Camera and keyframes](Movie-camera-and-keyframes) | the keyframe table with a key waiting for an atom to be picked |
| [Looks and representations](Movie-looks-and-representations) | the Looks tab with a look-parameter lane |
| [The timeline](Movie-timeline) | the movie timeline with its lanes |

The older pages still carry screenshots of the 2023 GUI: Spatial view, Representations, Script editor, Animation, Rendering, Install and the four tutorials (about 50 images). Replace them when the GUI is stable.
