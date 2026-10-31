# Example workspaces

Workspaces (`.via`) to open in VIAMD while reading the pages. Download one with the link, then use **File > Open Workspace** or drop it on the window.

The aspirin workspaces refer to `aspirin-phospholipase.gro`, `.xtc` and `.edr` in their own folder. Download them from [Datasets](Datasets) and put them next to the workspace.

| Workspace | Shows | Needs | Pages |
|---|---|---|---|
| [tutorial-2.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/tutorial-2.via) | the pocket, the dihedral and the distance series, the energy between the protein and the aspirin | the aspirin files | [Tutorial 2](Tutorial-2-Aspirin-and-phospholipase) |
| [tutorial-3.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/tutorial-3.via) | the probes of the amyloid system, the groups `ads` and `free`, the density volume | `amyloid-pftaa.gro` and `.xtc` (see [Datasets](Datasets)) | [Tutorial 3](Tutorial-3-Amyloid-probes) |
| [showcase_gui.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/showcase_gui.via) | Timeline and Distributions series, Ramachandran and Shape space layers, one selected density volume and an energy read with `attr` | the aspirin files; the documented `docu` baseline | [Working with series](Working-with-series), [Working with layers](Working-with-layers), [Density volume](Density-volume) |
| [aspirin_phospholipase_movie.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/aspirin_phospholipase_movie.via) | an 80 s movie: camera keys, blur keys, representation keys, markers, overlays | the aspirin files; the separate `video` branch | [Movie maker](Movie-maker), [Overlays](Movie-overlays), [Timeline](Movie-timeline) |
| [aspirin_binding_movie.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/aspirin_binding_movie.via) | a 60 s movie in five chapters: dolly zoom, bullet time, hand-overs between representations | the aspirin files; the separate `video` branch | [Movie maker](Movie-maker), [Camera and keyframes](Movie-camera-and-keyframes) |
| [fov_and_focus.via](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/fov_and_focus.via) with [fov_and_focus.xyz](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/fov_and_focus.xyz) | field of view and depth of field on a tiny synthetic system | the separate `video` branch; keep the two files together | [Camera and keyframes](Movie-camera-and-keyframes) |

The workspaces of the tutorials are on the tutorial pages. Evaluate the script after opening a workspace when its plots or volume need computation. The raw links above refer to the published fork wiki; unpublished edits on a local wiki branch are available from the local `examples/` folder until published.

## Structure files with a force field (.tpr)

Two GROMACS run input files to try what a `.tpr` brings: the bonds, the masses, the charges as the attribute `atom/charge`, and the force field for the [Contacts](Contacts) energies. Download one and drop it on the window. They are the data of other people, shared under the licence **CC-BY 4.0**: keep the credit when you reuse them.

| File | System | Used in |
|---|---|---|
| [hMff_60SDS_monomer_CHARMM36m_OPC_37C_replica0.tpr](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/hMff_60SDS_monomer_CHARMM36m_OPC_37C_replica0.tpr) | atomistic: the hMff tail anchor peptide in a micelle of 60 SDS, with sodium ions and OPC water (CHARMM36m) | [Coloring by an attribute](Tutorial-1-Alanine-chain#coloring-by-an-attribute), [Contacts](Contacts), [System window](System-window) |
| [M-4-900-300.tpr](https://raw.githubusercontent.com/wiki/mathieulinares/viamd/examples/M-4-900-300.tpr) | coarse grained (Martini): a membrane of 900 lipids crowded with 9 proteins, at 300 K | [Coarse grained systems](Representations#coarse-grained-systems) |

**Credits**

* `hMff_60SDS_monomer_CHARMM36m_OPC_37C_replica0.tpr`: Morgan Regnier, *Micelle size screening - hMff tail anchor simulation - 60 SDS - Na neutralized - CHARMM36m - 310K - OPC water model*, Zenodo, 2023, [10.5281/zenodo.7733867](https://doi.org/10.5281/zenodo.7733867). The record also holds the trajectories.
* `M-4-900-300.tpr`: Matti Javanainen, *Medium membranes crowded with proteins at different temperatures*, Zenodo, 2020, [10.5281/zenodo.3604289](https://doi.org/10.5281/zenodo.3604289). The record holds the other temperatures (300, 315, 330 and 345 K) and the trajectories (2.7 GB each). The simulation parameters follow [10.5281/zenodo.846428](https://doi.org/10.5281/zenodo.846428).
