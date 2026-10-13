# Contributing to the docs

## Style

- Keys are written with `<kbd>`: <kbd>Shift</kbd> + left click, <kbd>Ctrl</kbd> + <kbd>S</kbd>.
- Menu paths use `>`: **File > Open File...**. UI labels are bold.
- Script code and file names are `code`.
- One instruction per sentence. Use the imperative: "Select two atoms".
- Use the names of the windows as they appear in the GUI: Timeline, Distributions, Ramachandran, Shape space, Density volume.

## Pages and links

- Page names are short and written with dashes: `Density-volume`. No numeric prefixes.
- Link to other pages relatively: `[Timeline](Timeline)`, `[Selection](Selection)`.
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

## Screenshots

Screenshots are taken with `showcase_gui.via` (aspirin and phospholipase A2) from a build of the `uinification` branch, in a 1600x900 window, one folder per page in `img/<page>/`.

Still to take, because they need the Movie maker build or the tutorial datasets:

- the five screenshots marked by `TODO screenshot` comments across the [Movie maker](Movie-maker) pages;
- four screenshots in [Tutorial 4](Tutorial-4-Sodium-through-a-membrane), marked at their intended locations;
- refreshed images in [VIAMD for VeloxChem](VeloxChem) and the [Videos](Videos) page.
