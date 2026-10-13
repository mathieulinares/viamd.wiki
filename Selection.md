# Selection

A selection is a set of atoms you pick in the [3D view](Spatial-view) or describe with an expression. It is highlighted in the view and can be used by other parts of VIAMD.

| Action | Input |
|---|---|
| Select | <kbd>Shift</kbd> + left click, or <kbd>Shift</kbd> + left drag for a region |
| Unselect | <kbd>Shift</kbd> + right click |

## What a click selects

The **Selection** menu of the menu bar sets **Select by**: *Atom*, *Component* (for example a residue) or *Instance* (for example a chain).

![The Selection menu](img/Spatial-view/selection-menu.png)

The same menu has **Invert**, **Query**, **Grow**, **Clear** and the **Stored Selections**.

The selection is applied to the representations that are active.

## Query

**Selection > Query** selects the atoms that an expression of the VIAMD [language](Language-reference) gives, for example `resname("ALA") and within(5, resname("AIN"))`. The atoms are highlighted while you type, press <kbd>Enter</kbd> or **Apply** to select them. See [Filtering](Filtering#atom-filter) for the expressions.

![The Selection Query window: the atoms the query gives are highlighted in the 3D view](img/Spatial-view/selection-query.png)

## Grow

**Selection > Grow** adds atoms around the selection. **Covalent Bond** follows the bonds for a number of bonds, **Radial** takes the atoms within a distance. The atoms that would be added are highlighted while you move the slider, **Apply** adds them.

![The Selection Grow window in radial mode: the atoms that would be added are highlighted](img/Spatial-view/selection-grow.png)

## Stored selections

A selection can be stored with a name and used later in the [script](Script-editor) or in the filter of a [representation](Representations). Right click the selection, choose **Script**, and save it: VIAMD adds a line such as `ads = residue({10629,10633});` to the script, and you can rename it there.

## The context menu

Right click an atom or the selection for the menu, see [Spatial view](Spatial-view#the-context-menu). Its **Selection** entry has the same actions as the menu bar, and with atoms selected also **Set as Centering Target** (see [Centering the trajectory](Spatial-view#centering-the-trajectory)).

## What a selection is used for

* **Representations**: a selection stored in the script can be the filter of a representation.
* **Script**: the properties proposed by **Script** in the context menu, [Script editor](Script-editor#create-properties-from-spatial-view).
* **[Structure export](Structure-export)**: *Active Selection* writes the selected atoms.
* **Centering**: the selection can be the centering target.
