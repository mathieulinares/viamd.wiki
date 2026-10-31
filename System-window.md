# System window

The System window shows **what VIAMD has loaded**: the files, what the system is made of, the trajectory, and the quantities loaded along it. Open it with **Windows > System**.

> **Image placeholder:** the current System window, showing its Overview, Atom Types and Residue Types tabs.

It has three tabs: **Overview**, **Atom Types** and **Residue Types**.

## Overview

### Files

The files the system was built from, in the order they compose it.

| Column | Meaning |
|---|---|
| **Role** | *Structure*, *Trajectory* or *Energies* (the series of `.xvg` and `.csv` files appear as *Series*) |
| **File** | the file. Right click a row and choose **Copy path** to copy its path |
| **Holds** | what the file contributes: the number of atoms, the frames and the time span, or the number of series |

When nothing is loaded the window says so: open files with **File > Open File...** or drop them on the window. See [File formats](File-formats) for what each format adds.

### Composition

What the system is made of, grouped by kind. One row per group, with the **Kind** (*Protein*, *Ion*, *Water*, *Other*...), the **Name**, and the numbers of **Molecules**, **Residues** and **Atoms** and the **Mass**.

- Hover a row to highlight its atoms in the [spatial view](Spatial-view).
- <kbd>Shift</kbd> + click a row to select them.
- Click a row to inspect its molecules.

Below the table: the totals (atoms, residues and molecules), the mass and density, the number of bonds and whether they come from the file or were guessed from the distances, and the box with its periodicity. This is the quickest way to check that the protein, the ligand and the solvent were all found.

When the structure is a `.tpr` file, a last line describes its **force field**: the number of non-bonded types, the Lennard-Jones cut-off, and the electrostatics with its cut-off. The [Contacts](Contacts) window uses it to compute energies.

The following composition examples were captured in an older interface; tab labels may differ.

![The Overview tab for a system loaded from a .tpr file: a peptide (hMff tail anchor) with SDS and water](img/System-window/tpr-overview.png)

A coarse grained system lists its kinds as *Protein (CG)*, *Coarse grained* and *Water*, and the force field line gives its own cut-offs and treatments, here a reaction field. See [Coarse grained systems](Representations#coarse-grained-systems).

![The Overview tab of a Martini system: 9 proteins, 900 DPPC lipids, water and ions](img/System-window/cg-overview.png)

### Trajectory

The frames and the time span, the time between frames, what every frame holds (positions, and velocities when the file has them), and the box: constant, or changing, with the range of its volume. It also shows the frame that is currently shown. For each file loaded along the trajectory it says how it relates to the frames, for example `edr (aspirin-phospholipase.edr): every 1 ps, covers every frame`. See [Gromacs energies](File-formats#gromacs-energies-edr).

### Series

The quantities loaded along the trajectory: an energy file, or the columns of an `.xvg` or `.csv` file, one node per file. Each row is a series that the [Timeline](Timeline) and the [Distributions](Distributions) can plot.

| Action | Input |
|---|---|
| Plot it | drag the row into a subplot of the Timeline or the Distributions |
| Toggle it in the first Timeline subplot | double click the row |
| More | right click: **Show in timeline** (**Subplot 1**, **Subplot 2**, **New subplot**), **Show distribution**, **Copy script expression** |
| Find a term | type in **Filter by name** |

![The right click menu of a series row](img/System-window/system-series-menu.png)

**Copy script expression** copies the `attr("...")` line that reads the series, ready to paste in the [script editor](Script-editor). For the same data as a flat list of paths, together with the results of your script, see the [Attributes](Attributes) window.

## Atom Types

![The Atom Types tab](img/System-window/system-atom-types.png)

The **Atom Types** tab lists the atom types of the system: the **Type**, its element (**El**), the **Radius** and the **Mass** that VIAMD uses, and how many atoms it has (**Atoms**, with the share of the system). **Filter by name or element** narrows the list. Select a type to edit it. You can set its radius, color and mass, or link it to the default of its element (**Link to element defaults**), and **Reset** a change.

- **Element Defaults** sets the defaults per element, on a periodic table. Types linked to an element follow it.
- Select an atomistic type and click its **Element** to change it. The **Coarse grained** checkbox marks a type as a bead; bead types carry custom properties instead of following element defaults.
- **Atom Element Mappings** lists saved mappings when present.

Changing a radius or a color here changes it in every representation that uses it.

## Residue Types

The **Residue Types** tab lists the residue types in the system. Filter by name, standard residue or kind, and select a type to inspect or edit its color. A recognized standard residue can use its residue defaults; editing its color unlinks it. **Reset** restores the loaded value, and the table offers tools to reset or optimize colors.

The **Res Type** representation color mapping uses these type colors. This is distinct from coloring by residue sequence or index.

> **Image placeholder:** the Residue Types table and the selected type's color and default-link controls.
