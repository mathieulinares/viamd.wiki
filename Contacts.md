# Contacts

> **Image placeholder:** the current Contacts window with Residue, Molecule, Chain and Part grouping choices.

The **Contacts** window (**Windows > Contacts**) tells which parts of the system touch each other in the current frame, and, for a system that carries its force field, how strongly they interact.

The system is divided into groups, and every pair of particles that belong to two different groups is looked at once. Pairs inside a group are not contacts.

## Settings

| Setting | What it does |
|---|---|
| **Groups** | The unit of the analysis: **Residue**, **Molecule**, **Chain** or **Part**. |
| **Surface distance (Å)** | Two particles are in contact when the gap between their van der Waals surfaces is smaller than this. 0 means touching, a negative value asks for overlap. The default is 1 Å. |

Press **Compute for current frame**. The work runs in the background on a copy of the coordinates of the frame that is shown when you press the button. Move to another frame and press it again to update the result.

These groups have different meanings; see [Selection](Selection#what-a-click-selects). Particles without a group of the chosen kind are excluded, for example an ion with no chain when grouping by Chain. Check the grouping and the reported group count before interpreting contacts.

## Energy

The line under the settings says whether an energy can be reported.

* A system loaded from a `.tpr` carries its non-bonded force field (see [File formats](File-formats#gromacs-run-input-tpr)). The energy between groups is then computed from the force field, with the Lennard-Jones and Coulomb terms listed separately, in kJ/mol. The line names the number of particle types, the Lennard-Jones and Coulomb treatment, and the cut-off, so you can check that it is the one of the simulation.
* Without a force field the window says so and only reports contacts.

![The Contacts window for a peptide (hMff tail anchor) in a micelle of SDS in water, read from a .tpr file: the energy columns and the energy histogram appear](img/Contacts/contacts-energy.png)

The same for the coarse grained system of [Coarse grained systems](Representations#coarse-grained-systems): 21,867 groups, computed in a fraction of a second. The line under the settings names the force field treatment, a potential-shift for the Lennard-Jones term and a reaction field for the Coulomb term.

![The Contacts window for the Martini membrane](img/Contacts/contacts-cg.png)

The files are on the [Example workspaces](Example-workspaces#structure-files-with-a-force-field-tpr) page.

## Result

* A summary line: the number of groups, the number of group pairs in contact, the number of particle pairs in contact, and the time it took. With an energy, a second line gives the total between groups.
* A histogram of the number of contacts per group. With an energy, a second histogram shows the energy per group next to it.
* A table with one row per group: **Group** (its number), **Contacts** (how many other groups it is in contact with), **Pairs** (particle pairs within the surface distance) and, with an energy, **LJ**, **Coulomb** and **Total**. Click a header to sort by it.

Hover a row to highlight the group in the [3D view](Spatial-view).

The window is a prototype: it reports the current frame only, and the result is not saved in the workspace.
