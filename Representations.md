# Representations

Upon loading a molecular system, VIAMD is creating predefined representations for protein, nucleic, ion, ligand and water. By default the representation for water is hidden. By clicking on Windows>Representations, you open the representation window where you can create/remove, enabled/disabled, clone and edit different representations for your system: A representation is comprised of a text-based filter using VIAMD [language](Language-reference), which evaluates into an atom visibility mask, a visualization type and a color scheme.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/633ca0af-d4e4-4b39-ae5e-9ddc784f16cb" width="300">
</p>

## Visualization Types
• Spacefill - Atoms are visualized as spheres with a radius defined by the VDW-radius
of the atomic element. The radius of the atoms can be scaled with the slider.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/4d57eb83-e6ad-4807-b11e-5429448d0ef9" width="300">
</p>

• Licorice - Covalent bonds are visualized as capsules connecting atoms.The radius of the capsule can be scaled.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/4e5deaa2-0ab7-410f-9c5d-2b1e71f67653" width="300">
</p>

• Ball & Stick - Combine SpaceFill and Licorice. Both ball and bond radius can be scaled independently.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/3ed489c5-3fde-4022-ac45-83ecc2678ab1" width="300">
</p>

• Ribbons - The Protein Backbone splines are visualized using a rectangular profile producing flat ribbons. Width and Thickness can be scaled independently.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/75829a4e-0fdf-41d7-a053-1fa2b515df40" width="300">
</p>

• Cartoon - The Protein Backbone splines are visualized using a profile based on its
secondary structure, small circular (coil), elliptical (helix) and rectangular (sheet). Coil, sheet and helix can be scaled independently.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/acc99947-1f3c-44d4-8d45-f2fd8a51cd89" width="300">
</p>

## Color Mapping
• Custom Color - Assign a user defined color.

• CPK - Assign colors by element type, using a predefined palette: Oxygen: Red, Car-
bon: Black/Gray, Nitrogen: Blue, Hydrogen: White, etc.

• Atom Type - Assign colors by the atoms label, the color is determined by hashing
the atom label yielding a pseudo-random color.

• Atom Idx - Assign colors by atom index, the color is determined by hashing the
unique atom index yielding a pseudo-random color.

• Resname - Assign colors by resname. The color is determined by hashing the id yielding
a pseudo-random color.

• Res Idx - Assign colors by residue index, the color is determined by hashing the
unique residue index yielding a pseudo-random color.

• Chain Id - Assign colors by chain Id, the color is determined by hashing the
unique residue index yielding a pseudo-random color.

• Chain Idx - Assign colors by chain index, the color is determined by hashing the
unique residue index yielding a pseudo-random color.

• Secondary Structure - Assign color in function of the secondary structure. Green for Alpha-helix, Blue for Beta-sheet, and white otherwise.
