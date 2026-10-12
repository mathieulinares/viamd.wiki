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
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/4d57eb83-e6ad-4807-b11e-5429448d0ef9" width="300">
</p>

• **Licorice** - Covalent bonds are visualized as capsules connecting atoms. The radius of the capsule can be scaled with *radius scale*.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/4e5deaa2-0ab7-410f-9c5d-2b1e71f67653" width="300">
</p>

• **Ball And Stick** - Combine Spacefill and Licorice. *Ball scale* and *bond scale* are independent.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/3ed489c5-3fde-4022-ac45-83ecc2678ab1" width="300">
</p>

• **Ribbons** - The protein backbone splines are visualized using a rectangular profile producing flat ribbons. *Width* and *thickness* can be scaled independently.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/75829a4e-0fdf-41d7-a053-1fa2b515df40" width="300">
</p>

• **Cartoon** - The protein backbone splines are visualized using a profile based on its secondary structure: small circular (coil), elliptical (helix) and rectangular (sheet). *Coil*, *sheet* and *helix* can be scaled independently.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/acc99947-1f3c-44d4-8d45-f2fd8a51cd89" width="300">
</p>

• **Electronic Structure** and **Dipole Moment** - for quantum chemistry data, such as orbitals and densities from a VeloxChem or Molden file. See [VIAMD for VeloxChem](VeloxChem).

### Bonds

For the types that draw bonds, **bond orders** shows double and triple bonds. **Bond color** is *Nearest Atom* (each half takes the color of the closest atom), *Smooth Atom* (the color blends along the bond) or *Uniform Color*, and **sharpness** sets how sharp that transition is.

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
