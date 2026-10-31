# Transition analysis

Two windows analyze the excited states of a VeloxChem response calculation: **Transition Analysis** shows where an excitation takes the electron, and **Charge Transfer Analysis** measures how much charge moves between parts of the system. Both appear under **Windows > Quantum Chemistry** when the file contains excited states, and they share the state selected in the [Response window](Spectra) and the same atom groups.

For the surfaces themselves, see [Natural Transition Orbital](Electronic-Structure-Representation#natural-transition-orbital) and [Transition Density](Electronic-Structure-Representation#transition-density). The [VeloxChem workflow](VeloxChem#response-and-transition) applies both windows to a donor–acceptor molecule.

## Transition Analysis

Pick a state in the **Transition State Index** list, or click its peak in the Response window. The window shows:

- The **detachment** and **attachment** densities of the state, side by side, built from its natural transition orbitals. The **isovalue** sets their surfaces; as for densities in the representation, the surface is drawn at isovalue².
- The **electric** and **magnetic transition dipole moments** as arrows, with their angle when **Show Angle** is on.
- A **transition diagram** of the excitation over the atom groups you define.

**Settings** sets the density colors, optionally linking the attachment and detachment colors, and the transition dipoles: **Enabled**, **Scale**, **Show Angle** and the electric and magnetic colors. **File > Export Transition Diagram** saves the diagram as SVG.

> **Image placeholder:** the Transition Analysis window with detachment and attachment densities, transition dipoles and a two-group transition diagram.

### Define groups

All atoms start **Unassigned**: VIAMD does not split the molecule for you, because the groups decide what the diagram means. To make a group:

1. Select atoms in the window's 3D panel: <kbd>Shift</kbd> + left click or drag to select, <kbd>Shift</kbd> + right click to deselect, <kbd>Shift</kbd> + left click on the background to clear.
2. Right click an atom and choose **Assign to new group**, or **Assign to group** to add the atoms to an existing one.

Tick **Edit mode** to rename groups, change their colors, reorder or merge them, delete one (its atoms become unassigned) or **Add new group**. Hover a group in the table to highlight its atoms. The groups are saved with the workspace.

### Read the diagram

The bottom of the diagram is how the **detachment** density, the hole, is distributed over the groups; the top is how the **attachment** density, the particle, is distributed. The bands in between show the transfer from group to group. A band from a group to itself is a local excitation; a band between two groups is charge transfer.

The band widths between groups are inferred from the two distributions: they are a consistent estimate, not a measurement of which group gave to which. Use **Charge Transfer Analysis** with **Atoms via NTOs** to measure them.

## Charge Transfer Analysis

The **Charge Transfer Analysis** window draws the excitation of a **State** as a flow diagram. The **Route** sets what the flow passes through:

| Route | Shows |
|---|---|
| **Groups only** | the group-to-group flow of the Transition Analysis diagram, inferred from the hole and particle distributions |
| **Atoms via NTOs** | the flow measured through the natural transition orbitals, from groups down to atoms; double click a group to open its atoms |
| **Orbitals** | which canonical molecular orbitals the NTOs are built from; exact, with no atoms involved |

Other controls:

- **Show above** folds contributions under a share of their column into **Others**; double click **Others** to list its members. **Others cap** limits how much one **Others** may hold; leave it at 100 % so that **Show above** keeps its meaning.
- **Even sizes** evens out the heights of orbital columns so that small channels stay readable; atom columns stay proportional.
- **Expand all** and **Collapse all** open or close the atom level of **Atoms via NTOs**.
- **Order** sorts rows **By contribution** or for **Fewest crossings**.

In the diagram, left drag pans, the wheel zooms, <kbd>Shift</kbd> + left click or drag selects, <kbd>Shift</kbd> + right deselects and double clicking empty space refits. Right click for group actions on the selection: **Create new group**, **Add to group**, **Remove from groups**, **Clear selection**. These are the same groups as in Transition Analysis.

**Settings** styles the boxes and ribbons. **File > Export Diagram (SVG)** saves the diagram.

> **Image placeholder:** the Charge Transfer Analysis window with the Atoms via NTOs route, one group opened to its atoms.
