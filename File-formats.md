# File formats

VIAMD reads many formats. Open a file with **File > Open File...** (<kbd>Ctrl</kbd>+<kbd>L</kbd>) or drop it on the window. The extension decides how it is read.

## Three roles

| Role | What it does | Examples |
|---|---|---|
| **System** | defines the atoms, and often the first frame | `.pdb`, `.gro`, `.tpr`, `.cif` |
| **Trajectory** | adds frames to a system already loaded. The number of atoms must match | `.xtc`, `.trr`, `.dcd` |
| **Supplemental** | adds data *next to* the trajectory without changing the atoms | `.edr`, `.xvg`, `.csv`, `.itp`/`.top` |

Load the system first, then the trajectory, then the supplemental files. Some formats play two roles at once: a `.pdb` or `.xyz` file with several models is a system and a trajectory.

## Formats

| Format | Extension | Role |
|---|---|---|
| Protein Data Bank | `.pdb` | system and trajectory |
| Gromacs structure | `.gro` | system |
| xyz, xmol, Tinker | `.xyz`, `.xmol`, `.arc` | system and trajectory |
| PDBx/mmCIF | `.cif` | system |
| LAMMPS data | `.data` | system |
| LAMMPS trajectory | `.lammpstrj` | trajectory |
| Gromacs compressed trajectory | `.xtc` | trajectory |
| Gromacs lossless trajectory | `.trr` | trajectory |
| DCD trajectory | `.dcd` | trajectory |
| ASE trajectory | `.traj` | system and trajectory |
| H5MD | `.h5md` | system and trajectory |
| VeloxChem | `.h5` | system and trajectory, with the quantum chemistry data. See [VeloxChem](VeloxChem) |
| Molden, TREXIO | `.molden`, `.trexio` | system, with orbitals |
| **Gromacs run input** | `.tpr` | system, with a full topology |
| Gromacs topology | `.itp`, `.top` | supplemental |
| **Gromacs energy** | `.edr` | supplemental, one value per frame |
| xmgrace columns | `.xvg` | supplemental, one value per frame |
| Comma separated values | `.csv` | supplemental, one value per frame |

Which formats are available depends on how your VIAMD was built; the HDF5 based ones (H5MD, TREXIO, VeloxChem) need HDF5.

## Gromacs run input (`.tpr`)

A `.tpr` is what `grompp` writes and `mdrun` reads. It describes the *system*, not just where the atoms are, so loading it gives a better structure than a `.gro` does. VIAMD reads from it:

- the molecule types, with name, type, mass, charge, element and residue of each atom, their bonds and their non-bonded exclusions;
- how the molecules are laid out in the system;
- the Lennard-Jones parameters of every pair of non-bonded types, and how `mdrun` computes the non-bonded interactions (potentials, modifiers, cut-offs);
- the box, the coordinates and, when they are stored, the velocities.

The bonded force-field parameters, the 1-4 pairs and the rest of the simulation parameters are skipped. All versions that GROMACS itself can still read are supported, from GROMACS 4.0 (tpx version 58), in single and double precision. Newer files are read as long as the topology generation is a known one.

**Why use it:** the bonds come from the file and are not inferred from distances, and the masses, charges and elements are the ones of the force field. Load the `.tpr` first, then the `.xtc` or `.trr` on top.

**What it adds to the attributes:** per-atom attributes under `atom/`, such as `atom/charge` (in elementary charges) and `atom/velocity` when the file holds velocities. They show up in the [Attributes](Attributes) window, and you can color a representation by one of them: set *atom color* to *Attribute* in the [Representations](Representations) window.

## Gromacs energies (`.edr`)

An energy file holds one value per energy term and per frame written by `mdrun`. Load it next to the trajectory. VIAMD publishes its content as [attributes](Attributes) of the trajectory, under `edr/`:

| Attribute | Content |
|---|---|
| `edr/time` | the time of each row of the file, in ps |
| `edr/<term>` | one attribute per energy term, in the unit of the term |
| `edr/<name>` for a tensor | the nine terms `<name>-XX` to `<name>-ZZ` together, as a 3x3 matrix per row, for example `vir` and `pres` |
| `edr/<name>` for a vector | the three terms `<name>-X`, `-Y`, `-Z` together, for example `box` |
| `edr/source` | the path of the file, so that a saved workspace can load it again |

The name of a term is the GROMACS name in lower case, where every run of other characters becomes `_`: `Kinetic En.` is `kinetic_en`, `Coul-SR:Protein-AIN` is `coul_sr_protein_ain`. The original GROMACS name is the label shown in the Attributes window. Terms are grouped into a matrix or a vector only when all of them are present once and share a unit.

Three things to know:

- **The file keeps its own time axis.** Nothing is resampled onto the frames of the trajectory, so nothing is lost when energies were written more often than coordinates. The two are related by time.
- **It must cover the trajectory.** When the trajectory has times, every frame has to find a row in the file. Otherwise nothing is published, because an energy file that does not cover the trajectory belongs to another run.
- **A second energy file replaces the first** one.

Use it in the script, or drag it into a plot:

```
Coul = attr("edr/coul_sr_protein_ain");
LJ = attr("edr/lj_sr_protein_ain");
Tot = Coul + LJ;
```

The same is possible without any script: open the [Attributes](Attributes) window, find the term (the filter helps) and drag it into the [Timeline](Timeline). See also [Tutorial 2](Tutorial-2-Aspirin-and-phospholipase).

## xmgrace and csv files

`.xvg` and `.csv` files are published in the same way, under `xvg/<file>/<legend>` and `csv/<file>/<column>`. A file has its own time axis when the x axis of an xvg file is time, or when the first column of a csv file is named `time`. Otherwise it has one row per frame. Units written in parentheses in a label, like `Distance (nm)`, are kept. A file with a time axis must cover every frame of the trajectory.

## Where the data lives

Everything VIAMD holds besides the atoms is an **attribute** with a path, and the [Attributes](Attributes) window lists them all:

| Path | Content |
|---|---|
| `atom/...` | one value per atom: charge, velocity, and so on |
| `run/<name>/...` | one trajectory and everything sampled along it. `run/<name>/time` is its time axis |
| `run/<name>/edr/...`, `xvg/...`, `csv/...` | the supplemental files loaded next to that trajectory |
| `script/<name>` | the results of your [script](Script-editor) |

In a script, [`attr`](Language-reference#attr) reads an attribute. The path can be absolute (`run/a/edr/potential`) or relative to a run (`edr/potential`) when it exists in exactly one run.

## The System window

**Windows > System** shows what VIAMD has loaded. Its **Overview** tab has four sections:

- **Files**: the files the system was built from, in the order they compose it: the structure, the trajectory, and what was loaded along it. Each row has a role (structure, trajectory, energies, series), the file and what it holds.
- **Composition** and **Trajectory**: what the system is made of, and the frames and times of the trajectory.
- **Series**: the quantities loaded along the trajectory, such as an energy file or the columns of an `.xvg` or `.csv` file, one node per file. Each row can be plotted: drag it into a subplot of the [Timeline](Timeline) or the [Distributions](Distributions), double click it to toggle it in the first Timeline subplot, or use its context menu (**New subplot**, **Show distribution**, **Copy script expression**). **Filter by name** narrows the list.

The **Atom Types** tab lists the atom types and the element each one maps to; you can change the defaults there.

## Writing files

| What | Format | Where |
|---|---|---|
| Series of a plot | `.xvg`, `.csv` | **Export** entry of the plot windows, see [Import and export](Import-and-export) |
| Density volume | `.cube` | **Export** of the [Density volume](Density-volume) |
| Screenshot | `.png`, `.jpg`, `.bmp` | [Rendering](Rendering) |
| Movie | `.mp4`, `.webm`, numbered `.png` | [Movie maker](Movie-maker) |
| Workspace | `.via` | **File > Save Workspace** (<kbd>Ctrl</kbd>+<kbd>S</kbd>), see [Load data and workspaces](Load-data-and-workspaces) |

A workspace stores the paths of the files relative to itself, including the energy file, so that opening it loads them all again.
