# Structure export

![The Structure Export window](img/Structure-export/structure-export.png)

**Windows > Structure Export** writes atoms of the system, and optionally frames of the trajectory, to a structure file. To write computed data, see [Import and export](Import-and-export).

| Setting | Choices |
|---|---|
| **Atoms to Export** | **Active Selection**, **Visible Atoms** (what the representations show), **Query**, **All Atoms** |
| **Query** | Shown with the **Query** choice: an expression of the [language](Language-reference), for example `resname("AIN")` or `protein and within(5.0, resname("AIN"))`. The atoms it selects are highlighted in the 3D view while the field is edited or hovered. A query that depends on the frame, such as `within`, is evaluated for each exported frame. |
| **Frames to Export** | Only with a trajectory: **All Frames**, **Current Frame**, **Active Frame Range** (the range of the [Timeline](Timeline) filter) |
| **File Format** | `xyz` or `pdb` |

**Export** opens a file dialog and writes the file.

* **xyz**: one block per exported frame, in one file. The elements come from the system.
* **pdb**: the atom records of the system. With more than one frame each one is a `MODEL`. A `CRYST1` line is written from the unit cell of the first exported frame, when there is one.

Use **Query** to extract a ligand with its pocket, or **Active Frame Range** with a filter on the Timeline to write only the frames where a property is in a given range.

An invalid query is reported in the log and nothing is written.
