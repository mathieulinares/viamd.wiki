# Structure export

> **Image placeholder:** Structure Export with the Frames to Export list open, showing All Frames, Current Frame and named periods.

**Windows > Structure Export** writes atoms of the system, and optionally frames of the trajectory, to a structure file. To write computed data, see [Import and export](Import-and-export).

| Setting | Choices |
|---|---|
| **Atoms to Export** | **Active Selection**, **Visible Atoms** (what the representations show), **Query**, **All Atoms** |
| **Query** | Shown with the **Query** choice: an expression of the [language](Language-reference), for example `resname("AIN")` or `protein and within(5.0, resname("AIN"))`. The atoms it selects are highlighted in the 3D view while the field is edited or hovered. A query that depends on the frame, such as `within`, is evaluated for each exported frame. |
| **Frames to Export** | Only with a trajectory: **All Frames**, **Current Frame**, or a named [period](Periods-and-markers) |
| **File Format** | `xyz` or `pdb` |

**Export** opens a file dialog and writes the file.

* **xyz**: one block per exported frame, in one file. The elements come from the system.
* **pdb**: the atom records of the system. With more than one frame each one is a `MODEL`. A `CRYST1` line is written from the unit cell of the first exported frame, when there is one.

Use **Query** to extract a ligand with its pocket. To write only part of the trajectory, mark and name that span in the Timeline, then choose the period under **Frames to Export**. A following period uses the frames it covers at export time.

An invalid query is reported in the log and nothing is written.
