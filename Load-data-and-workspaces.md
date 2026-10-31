# Load data and workspaces

## Loading structures

Use **File > Open File...** (<kbd>Ctrl</kbd> + <kbd>L</kbd>) or drag a file onto VIAMD. Load the structure first, then its trajectory, then any supplemental data.

| Step | Examples | What it adds |
|---|---|---|
| Structure | `.pdb`, `.gro`, `.tpr`, `.xyz` | atoms and their initial coordinates; topology and force-field data when available |
| Trajectory | `.xtc`, `.trr`, `.dcd` | frames for the loaded structure |
| Supplemental data | `.edr`, `.xvg`, `.csv`, `.itp`/`.top` | energies, table columns or additional topology |

A multi-frame structure file, such as a multi-model PDB or XYZ, can supply both the structure and the trajectory. See [File formats](File-formats) for the complete list and build-dependent formats.

For Gromacs, load the `.tpr` when available: it includes topology and force-field information that a `.gro` does not. Then open the `.xtc` or `.trr`. Atom counts must match, and coordinates must use the same atom ordering as the structure; matching counts alone cannot detect a wrongly paired system.

For the **unmerged `amber` branch**, a matching PDB can be loaded on its own or supplemented with `.prmtop` before loading the NetCDF trajectory. Alternatively, start with a topology and a separate coordinate source. See [Amber support](Amber-support#loading-workflows); these readers are not in the `docu` baseline.

> **Image placeholder:** the File menu and a loaded system's System > Overview, showing a structure, trajectory and supplemental energy file.

## Check what was loaded

Open **Windows > System** to inspect the input files, composition, atom types, trajectory frames and supplemental series. [Attributes](Attributes) lists available values and lets you drag plottable rows into Timeline or Distributions.

VIAMD creates [default representations](Representations#default-representations-and-workspaces) from the recognized composition. They can include protein, lipid and nucleic cartoons, atom-based representations and a hidden box. Water is normally hidden. Coarse-grained systems are inferred from the input; there is no **Coarse Grained** load checkbox.

Use **Settings > Keep Representations** to retain your representations when loading another topology. This does not override the contents of a loaded workspace.

## Saving and opening workspaces

Use **File > Save Workspace** (<kbd>Ctrl</kbd> + <kbd>S</kbd>) or **Save Workspace As...** to save a `.via` file. Open one with **File > Open Workspace...** (<kbd>Ctrl</kbd> + <kbd>O</kbd>) or drag it onto the application.

A workspace describes an analysis rather than embedding the input data. It keeps:

- the input files, organized by system and trajectory/run, with paths relative to the workspace;
- the camera, focus and periodic-image counts;
- representations and groups, including contexts, order, visibility and colors;
- the script, stored selections, periods and markers;
- plot series and styles, and which analysis windows are open;
- the visual look: shading, background, tone mapping and depth of field.

Keep the referenced files available when moving or sharing a workspace. Saving the script is not the same as saving all computed results: evaluate it after loading when the views need data.

Window placement, preferred display units and computer-specific rendering preferences are kept separately in `imgui.ini`. A workspace does not impose its author's render resolution, anti-aliasing or other computer preferences. See [Settings](Settings#what-is-saved-where).

## Older workspaces and numeric input

Older workspaces are still read. A legacy Timeline time filter is converted to a named [period](Periods-and-markers). Saving with the current version writes the current workspace format; keep a separate copy if you also need to use an older VIAMD build.

Use a decimal point (`.`) in numbers, regardless of the operating system's locale. Values written with a decimal comma in an older workspace can be rejected and reported in the log; they are not safely interchangeable with decimal points because commas also separate vector components.
