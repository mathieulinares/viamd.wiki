# Representations

Upon loading a molecular system, VIAMD creates predefined representations for the protein, nucleic acids, ions, ligands and water. By default the representation for water is hidden. A large system, or one made of coarse-grained particles, gets a single `default` representation instead.

Open the **Representations** window from **Windows > Representations**. There you create, remove, show or hide, clone and edit the representations of your system. A representation is made of:

- a **filter**: a text expression in the VIAMD [language](Language-reference) that gives the atoms to show, for example `protein`, `resname("AIN")` or `residue(1:5)`;
- a **type**, which says how the atoms are drawn;
- a **color**, which says how the atoms are colored.

![The Representations window](img/Representations/representations.png)

The buttons **create new** and **remove all** at the top add and remove representations. Each representation has a name, an eye button to show or hide it, a copy button to clone it and a button to remove it. Name representations after what they show: in the [movie maker](Movie-looks-and-representations) the name decides how the overview groups them.

## Visualization types

• **Spacefill** - Atoms are visualized as spheres with a radius defined by the VDW-radius of the atomic element. The radius of the atoms can be scaled with *radius scale*.
![Spacefill](img/Representations/type-spacefill.png)

• **Licorice** - Covalent bonds are visualized as capsules connecting atoms. The radius of the capsule can be scaled with *radius scale*.
![Licorice](img/Representations/type-licorice.png)

• **Ball And Stick** - Combine Spacefill and Licorice. *Ball scale* and *bond scale* are independent.
![Ball and stick](img/Representations/type-ball-and-stick.png)

• **Ribbons** - The protein backbone splines are visualized using a rectangular profile producing flat ribbons. *Width* and *thickness* can be scaled independently.
![Ribbons](img/Representations/type-ribbons.png)

• **Cartoon** - The protein backbone splines are visualized using a profile based on its secondary structure: small circular (coil), elliptical (helix) and rectangular (sheet). *Coil*, *sheet* and *helix* can be scaled independently.
![Cartoon](img/Representations/type-cartoon.png)

• **Electronic Structure** and **Dipole Moment** - for quantum chemistry data, such as orbitals and densities from a VeloxChem or Molden file. See [VIAMD for VeloxChem](VeloxChem).

### Bonds

For the types that draw bonds (Licorice and Ball And Stick), **bond orders** shows double and triple bonds, and aromatic and delocalized bonds. The orders are the ones the system knows, for example from a DFT calculation (see [VIAMD for VeloxChem](VeloxChem)). **Bond color** is *Nearest Atom* (each half takes the color of the closest atom), *Smooth Atom* (the color blends along the bond) or *Uniform Color*, and **sharpness** sets how sharp that transition is.

## Color mapping

The **atom color** list decides how the atoms of a representation are colored:

• **Uniform Color** - Assign a color of your choice.

• **Type** - Assign the color of the atom type.

• **Serial** - Assign colors by the serial number of the atom. The color is determined by hashing the index, yielding a pseudo-random color.

• **Res Name** - Assign colors by residue name. The color is determined by hashing the name.

• **Seq Id** - Assign colors by the sequence id of the residue.

• **Res Idx** - Assign colors by residue index.

• **Chain Id** - Assign colors by the id of the chain.

• **Chain Idx** - Assign colors by chain index.

• **Secondary Structure** - Assign colors as a function of the secondary structure. The colors for *unknown*, *coil*, *helix* and *sheet* can be edited.

• **Attribute** - Assign colors from a per-atom attribute, through a color scale. See below.

### Coloring by an attribute

Choose **Attribute**, then pick one in the **attribute** list. The list holds the attributes of the system that have one value per atom, which are stored under `atom/`: for example the charges of a `.tpr` file (`atom/charge`) or the data of a quantum chemistry file. See [File formats](File-formats) and the [Attributes](Attributes) window. The results of the script (`script/...`) are not per-atom values of the system and are not in the list. An attribute with several variants gets an **index** slider. Pick a color scale; its range follows the values of the atoms shown. **auto-update** recomputes the representation at every frame.

![A representation colored by the charge of a .tpr file: the attribute, the RdBu color scale with its legend, the automatic symmetric range and the range of the atoms shown](img/Representations/color-by-charge.png)

The scale has a **legend** option, **auto range** takes the range from the atoms shown, **symmetric** makes it symmetric around zero, and **range** sets it by hand. The line *shown atoms* gives the values of the atoms that are visible, here -0.8 to 1.33 e. In the example the sodium ions are blue (positive charge).

## Coarse grained systems

In a coarse grained system, such as a Martini one, a particle is a bead that stands for several atoms. A bead has no element, and the names of the beads are not the names of atoms. VIAMD handles this as follows.

* **Detection.** A system is taken as coarse grained when more than half of its particles are beads. It then gets one representation, *default*, a Spacefill of all the particles colored by *Type*, instead of the representations for the protein, the nucleic acids, the ions, the ligands and the water. When you open a file, the **Coarse Grained** option of the dialog tells VIAMD to read the data as coarse grained particles, which also stops it from inferring bonds, backbones and chemistry from atom names and distances.
* **Kinds.** The [System window](System-window) names what it knows: *Protein (CG)* for the beads of proteins and *Coarse grained* for the others. A bead that is water is a *Water*.
* **Filters.** The usual [filters](Filtering#atom-filter) work: `protein` selects the proteins, and `resname("DPPC")` the lipids of the example below.
* **Types.** Use Spacefill, Licorice or Ball And Stick. **Cartoon** draws nothing for a coarse grained protein: VIAMD cannot map the backbone from the bead names, so there is no backbone to draw.
* **Colors.** *Type*, *Serial*, the names and indices of the residues and of the instances work. In the example the proteins are colored by *Instance Index*, one color for each of the 9 proteins.
* **Charge and energy.** A `.tpr` file brings the charge of each bead (the attribute `atom/charge`, see [Coloring by an attribute](#coloring-by-an-attribute)) and its force field. The [Contacts](Contacts) window then reports the energies between groups, and the radii of the beads come from the force field.

![A Martini membrane of 900 DPPC lipids (grey) with 9 proteins, each of a color](img/Representations/coarse-grained.png)

The example is `M-4-900-300.tpr`, by Matti Javanainen, a membrane crowded with proteins at 300 K. The file and its credit are on the [Example workspaces](Example-workspaces#structure-files-with-a-force-field-tpr) page.
