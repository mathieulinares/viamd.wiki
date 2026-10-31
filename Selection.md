# Selection

A selection is a set of atoms you pick in the [3D view](Spatial-view) or describe with an expression. It is highlighted in the view and can be used by other parts of VIAMD.

| Action | Input |
|---|---|
| Select | <kbd>Shift</kbd> + left click, or <kbd>Shift</kbd> + left drag for a region |
| Unselect | <kbd>Shift</kbd> + right click |

## What a click selects

The **Selection** menu sets **Select by** to **Atom**, **Residue**, **Part**, **Chain** or **Molecule**. These units are not interchangeable:

| Unit | Meaning |
|---|---|
| Atom | One atom or coarse-grained particle. |
| Residue | A residue, such as an amino acid, nucleotide, lipid or water. |
| Part | A covalent piece, such as a polymer strand, a ligand or a glycan. |
| Chain | A chain identifier supplied by the structure file. |
| Molecule | A topology/bond-based molecule, keeping residues and polymer strands whole. |

Chain identifiers are not present in every format or file: for example, a GRO structure may have no chain IDs. Choose **Part** or **Molecule** when those better describe the structure. In scripts, `chain(...)` likewise requires chain data; `protein()` or `polymer()` may be more appropriate.

> **Image placeholder:** the current Selection menu showing Atom, Residue, Part, Chain and Molecule.

The same menu has **Invert**, **Query**, **Grow**, **Clear** and the **Stored Selections**.

The selection is applied to the representations that are active.

## Query

**Selection > Query** selects the atoms that an expression of the VIAMD [language](Language-reference) gives, for example `resname("ALA") and within(5, resname("AIN"))`. The atoms are highlighted while you type, press <kbd>Enter</kbd> or **Apply** to select them. See [Filtering](Filtering#atom-filter) for the expressions.

The query has completion suggestions. If the suggestions are open, <kbd>Enter</kbd> accepts a suggestion first; apply the completed expression afterward. The preview follows changing coordinates for a dynamic query, but the active selection is set only when you apply it. **Select by** also affects the query result: a choice larger than Atom expands matching atoms to whole units.

> **Image placeholder:** Selection Query with a completion list and the matching atoms highlighted, alongside the current Select by choice.

## Grow

**Selection > Grow** adds atoms around the selection. **Covalent Bond** follows the bonds for a number of bonds, **Radial** takes the atoms within a distance. The atoms that would be added are highlighted while you move the slider, **Apply** adds them.

![The Selection Grow window in radial mode: the atoms that would be added are highlighted](img/Spatial-view/selection-grow.png)

## Stored selections

A selection can be stored with a name and used later in the [script](Script-editor) or a representation filter.

Under **Selection > Stored Selections**, **Create New** stores the active selection. Rename its row with a valid identifier, use **Load** to restore it, **Store** to replace it with the current selection, or **Remove** to delete it. This keeps a fixed set of atoms rather than a coordinate-dependent query.

Alternatively, right click the selection and choose an entry under **Script**. VIAMD adds an expression such as `ads = residue({10629,10633});` to the script. A named script selection and a stored selection can both be reused, but are created and edited in different places.

## The context menu

Right click an atom or the selection for the menu, see [Spatial view](Spatial-view#the-context-menu). Its **Selection** entry has the same actions as the menu bar. With atoms selected, the menu can also **Set as Centering Target** (see [Centering the trajectory](Spatial-view#centering-the-trajectory)). With exactly two atoms selected it can create or inspect [bonds and interactions](Bonds-and-interactions).

## What a selection is used for

* **Representations**: a selection stored in the script can be the filter of a representation.
* **Script**: the properties proposed by **Script** in the context menu, [Script editor](Script-editor#create-properties-from-spatial-view).
* **[Structure export](Structure-export)**: *Active Selection* writes the selected atoms.
* **Centering**: the selection can be the centering target.
* **Analysis layers**: Ramachandran layers can follow the active selection; layer filters can also use named selections.
