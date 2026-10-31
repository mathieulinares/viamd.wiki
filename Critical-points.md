# Critical points

The **Critical Points** window finds the critical points of the electron density, the points where its gradient vanishes, as in Bader's quantum theory of atoms in molecules (QTAIM). Open **Windows > Quantum Chemistry > Critical Points**. It needs a calculation with a GTO basis and a ground-state density: VeloxChem, Molden or TREXIO.

> **Image placeholder:** the Critical Points window with its counts and table beside the molecule with critical-point markers and bond paths.

## Search

Tick **Enabled** to search; nothing is computed until you do. Choose the **method**:

| Method | How it works | Controls |
|---|---|---|
| **Analytic** | searches the GTO density itself; every critical point above the density threshold is found and placed to numerical precision, with a proof that none was missed | **ρ >** threshold in au: lower searches a larger region and takes longer; **GPU** runs the sweep on the GPU when available |
| **Volume** | samples the density on a grid and finds the critical points of the samples; positions are no better than a voxel | **Resolution** of the grid; **Per frame** to search again every frame; **Simplify** to leave out points below a density threshold and duplicate saddles |

## Read the result

The counts at the top are also the legend of the markers: **attractors** (nuclear critical points), **bond**, **ring** and **cage** critical points. Hover a count for its signature.

The table lists each point with its type, density, Laplacian and position in Å. The Laplacian is available only from the **Analytic** search, which computes the Hessian. Sort by any column.

- **Size** scales the markers in the 3D view.
- **Paths** draws the bond paths, from each bond critical point to the two attractors it joins, and paths from each ring critical point to the cage critical points beside it.
- Hover a row to highlight its marker in the 3D view; click to select it.

## Export

**Export...** writes the critical points and paths at full precision: positions in bohr, densities and, from the analytic search, the Hessian.

- **`.json`** for scripts.
- **`.vtp`** (VTK PolyData, in the layout the Topology ToolKit uses for a Morse–Smale complex) for ParaView.
