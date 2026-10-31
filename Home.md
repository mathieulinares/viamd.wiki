# VIAMD

VIAMD is an interactive analysis tool for molecular dynamics (MD) written in C/C++. VIAMD is developed at the PDC Center for High Performance Computing (KTH, Stockholm). It allows a visual exploration of large-scale spatio-temporal molecular dynamics simulation data. 

> **Image placeholder:** the current VIAMD main window with representation groups, script property marks and named Timeline periods.

After [loading a trajectory](Load-data-and-workspaces#loading-structures), you can navigate through it using the [animation window](Animation). Using the [script editor](Script-editor) and VIAMD [language](Language-reference), one can derive a series of geometrical parameters for a molecule or an ensemble of molecules. These parameters can then be followed in the [Timeline](Timeline) and [Distributions](Distributions) windows.

Use named [periods and markers](Periods-and-markers) to annotate events and compare script-property distributions over different parts of a trajectory. For the atoms shown in the spatial view, use [atom filters](Filtering#atom-filter) and [representation groups](Representations#groups-and-context). The [Ramachandran](Ramachandran) and [Shape space](Shape-space) windows have their own configurable analysis layers.

> **Version scope:** the MD pages describe the `docu` development branch at `a1466a3b`, including upstream development through `8445b91a`. Older binaries can have different controls. [Amber support](Amber-support), [DNA analysis](DNA-analysis) and [Movie Maker](Movie-maker) are documented separately as features on unmerged branches; they are not in that baseline.

## Where to start

| I want to... | Go to |
|---|---|
| Install VIAMD | [Install](Install) |
| See what the window shows | [Quick tour](Quick-tour) |
| Learn by doing | [Tutorials](Tutorials) |
| Look up a mouse or keyboard action | [Keyboard and mouse](Keyboard-and-mouse) |
| See what is loaded | [System window](System-window) |
| Compute and plot properties | [Script editor](Script-editor), [Working with series](Working-with-series) |
| Compare structures in analysis layers | [Working with layers](Working-with-layers), [Ramachandran](Ramachandran), [Shape space](Shape-space) |
| Mark events and compare parts of a trajectory | [Periods and markers](Periods-and-markers), [Distributions](Distributions) |
| Inspect or track bonds | [Bonds and interactions](Bonds-and-interactions) |
| Try Amber files | [Amber support](Amber-support) (separate branch) |
| Display neighboring simulation cells | [Periodic images](Periodic-images) |
| Look up a script function | [Language reference](Language-reference) |
| Make a movie | [Movie maker](Movie-maker) (separate branch) |
| Something does not work | [Troubleshooting](Troubleshooting) |

To illustrate the functionalities of VIAMD, the tutorials use three datasets: (A) a multiple PDB file of a poly-alanine chain; (B) A Gromacs trajectory of an aspirin molecule being pulled out of its specific binding to Phospholipase A2. The dynamic was performed from the crystal structure (1OXR) of the complex (C) a gromacs trajectory of luminescent probes in interaction with AB-amyloid. (More details on the [Datasets](Datasets) page.)

A series of videos is available on [youtube](https://youtube.com/playlist?list=PLNx9MpJY8ffr9CeK7WefdOnuGRw_E5rSj&si=VatBHEwiL7jWyhPK).

## Updates

If you want to stay informed about the latest update of VIAMD, please register your email address to the [form](https://forms.gle/fAxuWob8nMLcrS5h9). 

## Citations

If you are using VIAMD for your research, please cite the following article:

* General Framework:
  * R Skånberg, I Hotz, A Ynnerman, M Linares, VIAMD: a Software for Visual Interactive Analysis of Molecular Dynamics, J. Chem. Inf. Model. 2023, 63, 23, 7382–7391 - https://doi.org/10.1021/acs.jcim.3c01033
  * R Skånberg, C König, P Norman, M Linares, D Jönsson, I Hotz, A Ynnerman, VIA-MD: Visual Interactive Analysis of Molecular Dynamics, 2018, Eurographics Proceedings, p. 19–27

* Specific tool:
  * Selection tool: Robin Skånberg, Mathieu Linares, Martin Falk, Ingrid Hotz, Anders Ynnerman, MolFind-Integrated Multi-Selection Schemes for Complex Molecular Structures, 2019, The Eurographics Association, p. 17-21​
  * Shape Space and Spatial Distribution Function: Robin Skånberg, Martin Falk, Mathieu Linares, Anders Ynnerman, Ingrid Hotz, Tracking Internal Frames of Reference for Consistent Molecular Distribution Functions, 2021, IEEE Transactions on Visualization and Computer Graphics, 28 (9), 3126-3137​
