# Representations

A representation defines **what is drawn** and **how**. Its atom filter chooses the atoms, its type chooses their geometry, and its color settings choose their appearance. Several representations can show the same atoms in different ways.

Open **Windows > Representations**. Expand a row to edit its properties. The current interface uses one property grid: type and filter first, then sections such as **Color** and **Geometry**.

> **Image placeholder:** the current Representations window with a group, an expanded Cartoon representation and the Color and Geometry sections.

## Add, show and organize

The folder-plus button adds a group; the plus button adds a representation. The trash button asks for confirmation before removing every representation and group.

Each row has a name, visibility control, duplicate and remove controls. Right click a row for its context menu. Drag its leading handle to move it between rows or into a group.

### Groups and context

A group organizes representations and other groups. Hiding it hides everything within it, without discarding the visibility choices of its children.

- **Add representation** or **Add group** in a group's context menu creates a child.
- **Group** puts a row into a new group in its current place.
- **Ungroup** removes the group but keeps its children.
- **Duplicate** copies the group and its contents; **Remove** removes both.

The group's **context** field is optional. Empty, it only groups rows. With an atom filter, it supplies the context in which child filters are evaluated, as with `in` in the script. For example, within a group whose context is `chain(2)`, `residue(1)` refers to that context's first residue and `all` to all atoms in that context. Nested groups evaluate their context within the surrounding context.

This is more than a final intersection with a selection: local indices and expressions are interpreted in that context. Moving a representation into a filtered group can therefore change what it shows.

> **Image placeholder:** a group with a nonempty context and two child representations, with a child filter tooltip explaining its context.

## Atom filters and updates

Use expressions such as `protein`, `resname("AIN")` or `residue(1:5)` in **filter**. Suggestions appear while typing, and invalid expressions show an error. See [Filtering](Filtering#atom-filter).

For filters or colors that depend on the current frame, **auto-update** reevaluates them as frames change. With it off, use **update** to refresh manually. This also applies when a representation inherits a frame-dependent group context.

## Visualization types

| Type | What it draws | Main geometry controls |
|---|---|---|
| **Spacefill** | spheres using atom or bead radii | **radius** |
| **Licorice** | covalent bonds as rounded sticks | **radius** |
| **Ball And Stick** | atoms and bonds | **balls**, **sticks** |
| **Ribbons** | flat protein-backbone ribbons | **width**, **thickness** |
| **Cartoon** | protein secondary structure, and recognized lipid and nucleic-acid anatomy | **coil**, **sheet**, **helix**, plus lipid/nucleic controls when available |
| **Bonds** | a selected set of bonds or interactions | line/stick style, radius and color |
| **Electronic Structure** | orbitals and density properties provided by the loaded data | source, surface, color and resolution controls |
| **Dipole Moment** | a dipole supplied by the loaded data | dipole, index when needed, color, scale, radius and offset |
| **Simulation Box** | the system's unit cell | color, thickness and axes |

Electronic-structure choices depend on the loaded data. See [Electronic Structure Representation](Electronic-Structure-Representation) for the available sources and field coloring, and [Rendering](Rendering#isosurfaces) for isosurface rendering modes. The [VeloxChem workflow](VeloxChem) is a worked example.

### Protein, lipid and nucleic cartoons

Protein Cartoon uses different profiles for coil, helix and sheet. A recognized coarse-grained protein with a trace backbone can also use Cartoon and secondary-structure coloring.

For recognized lipids, Cartoon draws head spheres and smooth tails. **two head spheres**, when available, splits a phospholipid head at its phosphate. The **lipid, nucleic** scale controls the size of lipid and nucleic geometry.

Nucleic cartoons show the backbone as a band, the sugar and base rings as slabs, and a connection from sugar to base. **nucleic backbone** and **nucleic rings** tune their radii when that anatomy exists in the system.

These drawings require recognized structural information; a file without the needed backbone or lipid anatomy cannot provide the same cartoon. For nucleic acids, the default is a Cartoon only when at least 10 recognized nucleotides are all on a recognized backbone; otherwise the default uses ordinary atom or bead representations. You can change representations manually.

> **Image placeholder:** protein, lipid and nucleic-acid cartoons, with the matching Geometry controls beside each example.

### Bonds and chain gaps

For Licorice and Ball And Stick, **bond orders** draws multiple bonds and aromatic/delocalized bonds when the system supplies their orders. It does not infer bond orders for a file that lacks them.

**bond color** chooses **Nearest Atom**, **Smooth Atom** or **Uniform Color**; **sharpness** controls the color transition where applicable.

When present, **non-covalent bonds** draws hydrogen bonds and other marked interactions dashed, and **elastic bonds** shows applicable coarse-grained elastic-network or restraint bonds. These controls do not turn those interactions into ordinary covalent molecule bonds.

The separate **Bonds** type can filter a bond set, for example `bond(kind="hydrogen")`, or atoms, in which case it shows the bonds among them. An atom representation can also accept a bond set and show its atoms. See [Bonds and interactions](Bonds-and-interactions) for editing and tracking bonds.

Where a system has chain breaks, **chain gaps** is offered for Cartoon, Ribbons, Licorice and Ball And Stick. It draws dashed connections across missing or unbonded parts of a chain.

## Color mapping

The **coloring** choices include:

| Choice | Mapping |
|---|---|
| **Uniform** | one chosen color |
| **Atom Type** | atom or bead type |
| **Atom Index** | a pseudo-random color from the atom index |
| **Res Name**, **Res Id**, **Res Index** | residue name, sequence identifier or residue index |
| **Res Type** | editable residue-type colors from the [System window](System-window#residue-types) |
| **Chain Id**, **Chain Index** | chain identifier or index |
| **Part Index** | covalent part index |
| **Secondary Structure** | editable colors for unknown, coil, helix and sheet |
| **Attribute** | a per-atom attribute through a color scale |

The **Color** section also has tint and saturation controls. The apparent result depends on the color interpretation and shading chosen in [Visuals](Rendering#shading).

### Coloring by an attribute

Choose **Attribute**, then an attribute with one value per atom under `atom/`, such as `atom/charge` from a `.tpr` file. Script results are not offered as per-atom system attributes. An attribute with several variants also offers an **index**.

The color scale has a legend, automatic or manual range, and a symmetric-range option. Its automatic range uses the atoms shown. **auto-update** refreshes frame-dependent colors as the trajectory changes.

> **Image placeholder:** the current Color section set to Attribute with atom/charge, its range and symmetric controls, and the matching charge legend in the spatial view.

### Fields and isolines on electronic surfaces

An Electronic Structure representation can color its surface by an available field, such as an electrostatic potential, when the dataset contains the information needed to compute it. The field has a color scale and can show isolines. See [Electronic Structure Representation](Electronic-Structure-Representation) for the QM and embedding fields and their data requirements.

On the field legend, hover a value to preview its line, click to add a line, drag an existing line to move it, or right click to edit or remove it. These are lines of a field on a surface, not the density isovalue that defines the surface itself.

> **Image placeholder:** a field-colored electronic surface with its interactive legend, saved isolines and one hovered preview line.

## Coarse grained systems

VIAMD infers coarse-grained particles from the loaded data; there is no longer a **Coarse Grained** checkbox to set when loading.

Where a protein trace is recognized, the default representations include a protein Cartoon colored by secondary structure. Recognized lipids can have their own Cartoon. The remaining beads use a Spacefill **default** representation colored by Type.

Use the [System window](System-window) to inspect the recognized composition. A `.tpr` also provides bead charges and force-field information for attribute coloring and [Contacts](Contacts).

> **Image placeholder:** a Martini system with its inferred protein cartoon, lipid cartoon and remaining beads, alongside the default representation rows.

## Simulation box and periodic images

A system with a unit cell gets a hidden **box** representation by default. Show it to draw the cell. **thickness** sets the edge diameter; zero uses unshaded one-pixel lines. **axes** colors the edges from the cell origin along a, b and c red, green and blue.

**Visuals > View > periodic images** repeats supported representations in neighboring cells. The representation's own **periodic images** checkbox decides whether it participates. See [Periodic images](Periodic-images).

## Default representations and workspaces

Loading a structure creates representations based on the recognized composition: proteins, nucleic acids, lipids, ions, ligands and water where applicable. Short peptides can use Ball And Stick; longer proteins use Cartoon. Water is normally hidden, but is shown for a water-only system. Coarse-grained systems have the defaults described above.

Groups, their contexts, representations, ordering, visibility and appearance are saved in the [workspace](Load-data-and-workspaces#saving-and-opening-workspaces). **Settings > Keep Representations** keeps your representations when loading a new topology; it does not override a workspace's saved representations.
