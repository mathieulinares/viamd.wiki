# Attributes

The Attributes window lists **everything VIAMD holds as data** in one table: the columns of the system, the quantities of the trajectory, the files loaded next to it, and the results of your [script](Script-editor). It is the place to see what exists, what it is called, and to drag it into a plot.

Open it with **Windows > Attributes** or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> from anywhere.

![The Attributes window](img/Attributes/attributes.png)

## The table

| Column | Meaning |
|---|---|
| line chart icon | can be shown in the [Timeline](Timeline) |
| column chart icon | can be shown in the [Distributions](Distributions) |
| cube icon | is a scalar volume that can be shown in the [Density volume](Density-volume) |
| **Path** | the name of the attribute. Script results are `script/<name>`; loaded files land under `run/...`. [`attr`](Language-reference#attr) can also use an unambiguous shorter path such as `edr/...` |
| **Label** | what it is |
| **Format**, **Unit**, **Storage** | how it is stored and in which unit |
| **Source** | where it comes from: the system, a loaded file or the script |

Use the filter box to narrow the table: every word you type must match the path, the label or the source. **Plottable only** hides what no window can show.

## Drag and drop

Drag a row onto a window:

- into a subplot of the **Timeline** or **Distributions**, when its icon says so;
- a scalar volume into the **Density volume**.

Hovering a row says where it can go. The result is a [series](Working-with-series) like any other, with the same style editor.

Right click a row for **Show in timeline**, **Show distribution** and **Copy path**.

## Files you loaded

Energy files (`.edr`), xmgrace files (`.xvg`) and tables (`.csv`) loaded with **File > Open File...** appear here with their terms and columns. Drag the one you want into the Timeline, or read it in the script with `attr`. The [System window](System-window#series) shows the same series grouped by file. See [Import and export](Import-and-export#importing-data-from-files).

## Try it

Open the [showcase workspace](Example-workspaces): it loads an energy file, so the Attributes window lists the `edr` terms next to the script results.
