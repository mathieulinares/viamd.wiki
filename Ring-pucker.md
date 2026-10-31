# Ring pucker

The **Ring Pucker** window shows how the rings of five to seven atoms are puckered at the frame shown: their Cremer–Pople coordinates, the Altona–Sundaralingam pseudorotation of furanoses, and the name of the nearest IUPAC conformation. Open **Windows > Ring Pucker**.

The window describes one frame. To follow a ring over the trajectory, use [`pucker`](Language-reference#pucker) in the [Script editor](Script-editor) with [`amplitude`](Language-reference#amplitude), [`phase`](Language-reference#phase), [`theta`](Language-reference#theta) and [`pseudorotation`](Language-reference#pseudorotation), and plot the result in the [Timeline](Timeline) or [Distributions](Distributions).

> **Image placeholder:** the Ring Pucker window with the pseudorotation wheel, the six-membered ring map and the ring table, with one ring hovered and highlighted in 3D.

## Choose the rings

| Control | Choices |
|---|---|
| kind | **All rings**, **Not aromatic** (the default) or **Sugars** |
| size | **Any size**, **5 atoms**, **6 atoms** or **7 atoms** |
| **Only selected** | only rings whose atoms are all in the active [selection](Selection) |

The line below the controls gives how many rings are shown out of those found. The settings are saved with the workspace.

## Maps

- **Five-membered rings** sit on the pseudorotation wheel: the phase P = φ2 + 90° runs clockwise from the top and the amplitude Q in Å runs outward. For a furanose, P is its Altona–Sundaralingam phase to within a degree. Shaded sectors mark the envelopes and twists, labeled around the rim.
- **Six-membered rings** sit on a (φ, θ) map of the Cremer–Pople sphere: the chairs at the top and bottom (θ 0° and 180°), boats and skews along θ 90°, and half chairs and envelopes between. Shaded regions mark each kind of conformation.

When every ring on a map is a sugar, the labels use sugar locants, such as <sup>4</sup>C<sub>1</sub> or <sup>3</sup>E for C3'-endo; otherwise they name the kind (C chair, H half chair, E envelope, B boat, S skew). Rings flatter than Q = 0.1 Å have no shape to place and are counted below the maps instead.

## Tables

The **Rings** tab lists each ring with its residue, its conformation and Q in Å, θ and φ2 in degrees, and for furanoses P and τm. Sort by any column. The **Atoms** column is hidden by default; right click the header to show it.

For a ring that is alike all around, such as cyclohexane, the starting atom is arbitrary: its Q and the kind of shape are meaningful, but its θ and φ2 are dimmed because they depend on that choice. See [`pucker`](Language-reference#pucker) for how rings are ordered.

The **Conformations** tab counts the rings shown for each conformation, with their percentage.

## Interact

Hover a ring in the table or on a map to highlight its atoms in the 3D view; the tooltip gives its coordinates. Points of rings already highlighted elsewhere, for example by a selection preview, are enlarged on the maps. See [Visual feedback](Linked-views).
