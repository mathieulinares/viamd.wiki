# Troubleshooting

## A file does not load

- A trajectory (`.xtc`, `.trr`, `.dcd`) needs a system with the same number of atoms. Load the `.gro`, `.pdb` or `.tpr` first. See [File formats](File-formats).
- The HDF5 based formats (H5MD, TREXIO, VeloxChem `.h5`) are only available when your VIAMD was built with HDF5.
- A workspace (`.via`) stores the paths of its files relative to itself. Keep the files next to it, or in the same relative place.

## A property does not appear in the Timeline

- Evaluate the script first (<kbd>Shift</kbd> + <kbd>Enter</kbd>).
- A line that gives a constant, such as `a = count(protein());`, is not a property and cannot be plotted. See [What becomes a property](Language-reference#what-becomes-a-property).
- Open the [Attributes](Attributes) window: everything that can be plotted is listed there, and **Plottable only** hides the rest.

## An energy file does not show up

- The system and the trajectory must be loaded before the `.edr` file. The [System window](System-window) shows which files were loaded and in which order.
- When the trajectory has times, every frame has to find a row in the energy file. A file that does not cover the trajectory is ignored. See [File formats](File-formats#gromacs-energies-edr).
- A script that uses `import(...)` fails: `import` was removed. Load the file and read it with `attr("edr/...")`. See [Import and export](Import-and-export).

## The view is slow

- For a very large system, show only the essential part: hide the solvent and the ions in the [Representations](Representations).
- Lower the quality in [Rendering](Rendering): turn off ambient occlusion or temporal effects.
- On the separate `video` branch, switch off **Live picture** in the Movie window for very large systems.

## Recording a movie on the video branch

- **Start Recording** is disabled until an output folder is chosen in the **Output** tab.
- A video format needs `ffmpeg`, with libx264, libx265 or libvpx-vp9 for the format you chose. If it is missing, record a numbered PNG sequence and encode it afterwards with **Copy ffmpeg command**. See [Output and timing](Movie-output-and-timing).
- The Representations window is locked while recording.

## Something else

Open an [issue](https://github.com/scanberg/viamd/issues) with the VIAMD version, your operating system and, if possible, the workspace file.
