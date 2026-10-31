# Script editor

The Script Editor is where you define expressions and assign them to identifiers. Evaluated properties are then available to the views that can display them.

> **Image placeholder:** the current Script Editor with status marks to the left of the line numbers, an Evaluate button showing pending frames, and an evaluated property dragged toward a Timeline subplot.

For example, `d1 = distance(10, 30);` defines the distance between atoms 10 and 30. Other expressions can return one value for each residue, a distribution such as an RDF, or a spatial distribution volume. Compute properties with **Evaluate** or <kbd>Shift</kbd> + <kbd>Enter</kbd>. Start a comment with `#`.

Press <kbd>F1</kbd> over a name to look it up; see [Help while writing](#help-while-writing).

## Help while writing

![The Script Reference window at the Geometry page](img/Script-reference/script-reference.png)

**Windows > Script Reference** shows the [Language reference](Language-reference) inside the application, so you can look a procedure up while you write.

* Press <kbd>F1</kbd> with the mouse over a name in the script, or with the text cursor in it. The window opens at that procedure and the text cursor stays in the editor. If the name is not a procedure, the reference is searched for it.
* Press <kbd>F1</kbd> over no name to put the cursor in the window's search box.
* The sidebar lists the pages and, under each, the procedures. The arrows go back and forward through visited pages; **Contents** returns to the first page.
* The search box finds procedures, aliases and words in the text. <kbd>Enter</kbd> opens the best match, <kbd>Esc</kbd> clears it, and <kbd>Ctrl</kbd>+<kbd>F</kbd> puts the cursor in it.
* Every example has **Copy**, which puts it on the clipboard, and, for script code, **Insert**, which adds it to the editor at the text cursor as whole lines.

## Evaluation and status

Editing the script checks its expressions, but does not automatically evaluate the whole trajectory. Previously computed results remain available while you edit. A changed expression can therefore leave an old result visible until you explicitly evaluate again.

The button tells you what will happen:

| Label | Meaning |
|---|---|
| **Evaluate N frames** | frames still need computation |
| **Evaluating, N frames left** | the requested computation is running |
| **Evaluate** | an update is needed, such as changed or renamed properties |
| **Up to date** | no computation or property update is pending |

Properties whose computation has not changed can keep their evaluated values. An updated evaluation does not necessarily start every property from scratch.

In plots, a result can be current, partial, outdated, or left over from a property removed from the script. Outdated results are faded; labels and hover text describe their status and frame coverage. Do not interpret an old or partial curve as a fully updated result.

Changing a [period](Periods-and-markers) updates which frames a view requests, but does not start a new evaluation by itself. Histograms can reuse existing per-frame values; results requiring more computation need **Evaluate**.

## Property marks

The marks to the left of the line numbers summarize each property's state. Hover a mark to read its status:

- an empty gray circle: not evaluated yet;
- amber: changed since evaluation;
- green: values have been retained, with a partially filled mark while coverage is incomplete.

Drag a mark into the matching window: a temporal property into Timeline or Distributions, a distribution into Distributions, or a volume into Density Volume.

> **Image placeholder:** close-up of new, changed, partial and up-to-date property marks with one status tooltip.

## Script Visualization
By hovering over expressions in the script editor window, you can get visual feedback of the expression you are trying to evaluate, for example:

![Hovering over an expression highlights the atoms it uses and shows its value in the 3D view](img/Tutorial-1-Alanine-chain/hover-expression.png)

For more details about the semantic and functions available, please read the [language](Language-reference) page.

## Create properties from spatial view
In the spatial view, you can [select atom(s)](Selection) by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, <kbd>Shift</kbd> + right click. By performing a right clicking on the selection and then Script :
  * when two atoms are selected, VIAMD is going to propose you to calculate a distance or save a selection
  * when three atoms are selected, VIAMD is going to propose you to calculate an angle or save a selection
  * when four atoms are selected, VIAMD is going to propose you to calculate a dihedral angle or save a selection
  * when more than four atoms are selected, VIAMD is going to propose you to save it as a selection.

VIAMD is going to propose you several ways to calculate your property or store your selection as can be seen in the example below.
<p align="center">
<img src="img/Script-editor/script-suggestions.png" width="600" alt="Script suggestions in the context menu">
</p>
Each of the following forms computes one angle, provided the selected indices identify the same atoms. They are alternatives, not three assignments to keep together in a script:

```
ang1 = angle(43, 45, 47);
ang1 = angle(1, 3, 5) in residue(5);
ang1 = angle(1, 3, 5) in resid(1);
```

The following expression will evaluate the angle for each of the 15 alanine residue of my system and the output will be of the form ([dynamic] float[15] rad)

```
ang1 = angle(1, 3, 5) in resname("ALA");
```

## See what exists

The [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) lists every attribute VIAMD holds: the results of the script as `script/<name>`, the columns of the system and the files you loaded. Drag a property from it into the Timeline or the Distributions.

## Export results

**File > Export** in the Script Editor opens Property Export. Choose temporal data, a distribution or a density volume, including available results over named periods. See [Import and export](Import-and-export).
