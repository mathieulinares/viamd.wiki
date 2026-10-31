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
- Take screenshots with the same dataset, window size and theme. The wiki's `examples/` workspaces provide reference setups.

## Language reference

[Language reference](Language-reference) is based on `docs/script_reference.md` from the mdlib commit pinned by VIAMD, which is also the source of the in-application help. Change procedures in mdlib, not in the wiki copy. To refresh the wiki, copy the source below the wiki title and version notice, then update that notice with the VIAMD and mdlib commits used:

```sh
{ head -n 3 Language-reference.md; tail -n +2 /path/to/viamd/ext/mdlib/docs/script_reference.md; } > Language-reference.new
mv Language-reference.new Language-reference.md
```

The pinned source misdescribes `protein()` as grouping by residue in a few examples. Until that is corrected in mdlib, preserve the wiki's corrections: `protein()` groups by peptide strand, and `residue(protein())` groups by residue.

## Branch-only features

Put a prominent note at the top of every affected page naming the branch and stating whether it is merged into the documented baseline. Update the note when availability changes; do not describe an unmerged feature as part of the baseline.

## Example workspaces

Workspaces live in `examples/` and are linked from [Example workspaces](Example-workspaces) with raw links of the form `https://raw.githubusercontent.com/wiki/<owner>/viamd/examples/<file>`. When the wiki moves to another owner, replace the owner in that page.

## Screenshots

Use an appropriate dataset and a build matching the page's documented branch, with a consistent window size and theme. Existing images may illustrate older interfaces; replace inaccurate ones with a placeholder until a current screenshot is available. See [Example workspaces](Example-workspaces) for data and workspace requirements.

Still to take, because they need the Movie maker build or the tutorial datasets:

- the placeholders on the refreshed MD pages;
- the screenshots marked by `TODO screenshot` comments across the [Movie maker](Movie-maker) pages.
