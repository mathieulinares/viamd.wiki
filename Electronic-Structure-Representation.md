# Electronic Structure Representation

The **Electronic Structure** representation draws isosurfaces of an orbital or a density computed from the loaded quantum-chemistry data. It sits in the [Representations](Representations) window next to atom representations and uses the same groups, visibility and workspace saving. This page describes its sources, surfaces and colors, the windows that inspect orbitals, and how a QM/MM calculation is shown.

For spectra, transition analysis and critical points, see [Electronic Structure Analysis](Electronic-Structure-Analysis). The [VeloxChem workflow](VeloxChem) walks through one calculation.

> **Image placeholder:** an Electronic Structure representation's Source, Surface and Color sections beside a HOMO isosurface.

## What the data provide

VIAMD reads VeloxChem `.h5`, Molden `.molden` and TREXIO `.trexio` files when it is built with `VIAMD_ENABLE_QM=ON`; see [File formats](File-formats) and [Install](Install#step-3-configure-using-cmake). A **Source** that the loaded file cannot supply is greyed out.

| Source | Needs | VeloxChem | Molden / TREXIO |
|---|---|---|---|
| **Molecular Orbital** | MO coefficients | yes | yes |
| **Electron Density** | MO coefficients and occupations | yes | yes |
| **Natural Transition Orbital** | response calculation with NTOs saved | yes | no |
| **Transition Density** | response calculation with excited states | yes | no |
| **Density Property** | densities stored in the file as density properties | yes | no |

Spin choices appear only when the data have them: an unrestricted calculation has separate alpha and beta orbitals; a restricted closed-shell file has one set. The **Summary** window (**Windows > Quantum Chemistry > Summary**) shows the method, SCF type (restricted, restricted open-shell or unrestricted), basis set, electron counts, charge and spin multiplicity.

## Sources

### Molecular Orbital

Pick the **orbital** from a list ordered from the highest index down, with its energy in Hartree when the file has energies. The HOMO and LUMO are marked `(homo)` and `(lumo)`; a new representation opens on the HOMO. For an unrestricted calculation choose the **spin**, **Alpha** or **Beta**; the marks then follow that channel.

An orbital Ψ has a sign, so two surfaces are drawn, at +isovalue and −isovalue, in the **positive** and **negative** colors. Tick **magnitude** to draw one surface of |Ψ| instead.

### Electron Density

The ground-state density ρ, built from the orbitals and their occupations. When the data have distinct alpha and beta orbitals, **spin** offers:

| Spin | Surface |
|---|---|
| **Total** | ρα + ρβ, the total electron density |
| **Alpha** | ρα only |
| **Beta** | ρβ only |
| **Difference** | ρα − ρβ, the spin density of an open-shell system |

Total, Alpha and Beta are positive everywhere and give one surface. **Difference** is signed: the positive surface shows excess alpha spin, the negative one excess beta spin. As for orbitals, **magnitude** draws |ρα − ρβ| as one surface.

### Natural Transition Orbital

For an excited **state** from a response calculation, natural transition orbitals describe the excitation as pairs of a **Hole** orbital, which the electron leaves, and a **Particle** orbital, which it goes to. Choose the **component** and the pair, **λ**, listed by its weight; the first pair usually dominates. NTOs are signed like molecular orbitals, with the same **magnitude** option.

### Transition Density

The densities of an excited **state**, built from its response vectors:

| Component | Surface |
|---|---|
| **Detachment** | where electron density is removed on excitation |
| **Attachment** | where electron density is added |
| **Difference** | attachment − detachment: positive where the excited state gains density, negative where it loses it |

Attachment and detachment are positive and drawn as one surface each, in the **attachment** and **detachment** colors. **Difference** is signed and drawn with the positive and negative colors. Add two representations, one for detachment and one for attachment, to see both at once; the [Transition Analysis](Transition-analysis) window shows them side by side for every state.

### Density Property

Densities stored by VeloxChem as named density properties in the `.h5` file. Choose the **property**. Instead of one isovalue, the **Surface** section holds a list of **isovalues**, each with its own value and color; use **+** to add one and **×** to remove it.

## Surface

| Control | What it does |
|---|---|
| **isovalue** | The threshold of the surface. For a signed source both +isovalue and −isovalue are drawn. |
| **optical density** | How much the surfaces absorb of what they enclose: low values give see-through surfaces. |
| **resolution** | The resolution of the volume the surfaces are drawn from, or of the mesh with Mesh rendering. |

For **Electron Density** and **Transition Density**, the surface is drawn at isovalue², so the same slider value gives comparable surfaces for an orbital and for a density. Keep this in mind when comparing with values from other programs. See [Rendering](Rendering#isosurfaces) for Ray Casting and Mesh rendering.

## Color

Under **coloring**, choose:

- **Uniform**: the positive and negative colors for a signed source, or a single color, the attachment color or the detachment color otherwise.
- **Atom Colors**: the surface takes the colors of the nearby atoms, set with the usual atom coloring controls.
- **Field**: the surface is colored by a field evaluated on it; see below.

With Atom Colors or Field, the color rows become a **surface tint** that multiplies the colors; its alpha is the surface opacity. A density property cannot use Atom Colors; with Uniform coloring its surfaces take the color of each isovalue.

### Color surfaces by a field

Choose **Field** under **coloring**, then the field. VIAMD offers a field when the loaded data contain what it needs:

| Field | What it describes |
|---|---|
| **Electrostatic Potential** | The potential of the QM region's nuclei and ground-state electron density. It does not include the embedding environment. |
| **Embedding Potential** | The environment's electrostatic potential on the QM surface. It includes induced dipoles when the calculation kept them; otherwise the UI marks it as the permanent part only. |
| **Average Local Ionization Energy** | Occupied orbital energies weighted by their density; lowest where electrons are least tightly held. Meant for an isodensity surface of 0.001–0.002 au. |
| **Local Electron Attachment Energy** | Energies of bound virtual orbitals weighted by their density; lowest where a nucleophile attacks or a σ-hole sits. Defined for hybrid DFT orbitals, read on the 0.004 au isodensity surface, and 0 everywhere with Hartree–Fock virtuals. |

The **isovalue** defines the surface; the field colors it. The fields are defined on isodensity surfaces, so they are best read on an **Electron Density** representation. Because density surfaces are drawn at isovalue², an isodensity of 0.002 au means an **isovalue** of about 0.045, and 0.004 au about 0.063.

The field has a color scale with an automatic range (1st to 99th percentile on the surface) or a manual one. It can also show isolines: on the field legend, hover a value to preview its line, click to add a line, drag a line to move it, or right click to edit or remove it. Isolines are contours of the field on the surface, not additional isosurfaces of the density.

> **Image placeholder:** a field-colored electronic surface with its interactive legend, saved isolines and one hovered preview line.

## QM and embedding regions

A QM/MM calculation is electronic structure with an environment potential, so it uses the same representations: an Electronic Structure representation for the QM region and atom representations for both regions.

For a polarizable-embedding VeloxChem calculation:

- The HDF5 output names the potential file in its SCF settings; the `.pot` file itself is separate and is looked for beside the `.h5`.
- Open the VeloxChem `.h5` as a system to add its environment sites. Loading it as supplemental data does not append those sites.
- The `.pot` supplies the embedding sites; its `_pe` and `_npe` fragment suffixes identify polarizable and non-polarizable fragments. When the run kept induced dipoles, VIAMD reads them from the HDF5 output.
- The environment sites join the atom system after the QM atoms. The `qm` and `environment` filters select the two regions in representation groups.

The environment's per-atom attributes include `atom/charge` and `atom/polarizability`; `atom/induced_dipole` is available when the output contains induced dipoles. Use the **Attribute** coloring mode to color environment atoms by these values.

A useful arrangement:

1. An atom representation filtered by `qm` for the quantum region.
2. An **Electronic Structure** representation for its orbital or density, colored by **Embedding Potential** to see how the environment acts on it.
3. A separate atom representation filtered by `environment`, colored by `atom/charge` or `atom/induced_dipole`.

The surfaces are computed from the QM data only; the environment shapes them through the calculation and is drawn in the same 3D view.

## Orbital Grid

**Windows > Quantum Chemistry > Orbital Grid** shows several orbitals at once, each in its own panel.

- The table lists every orbital with its occupation and energy; for an unrestricted calculation it has α and β columns and the grid shows the alpha and beta orbital of each row side by side. Sort the table by any column.
- Set the grid size, up to 4 × 4, the isovalue, and the positive and negative colors.
- **Goto HOMO** (**Goto SOMO** for an open-shell calculation) centers the grid on the frontier orbitals. The orbitals in the grid are highlighted in the table.

> **Image placeholder:** the Orbital Grid window with its orbital table and a 3 × 3 grid around the HOMO.

## Export volumes

**Windows > Quantum Chemistry > Export** writes a volume to disk for other programs. Choose the **Source** and, as in the representation, the spin, orbital, excited state, NTO component and λ, or transition-density component. Set the **Volume Resolution** and the **File format**: Gaussian `cube`, or `raw + mhd + xyz`. **Use OBB** fits the volume to an oriented bounding box around the molecule instead of an axis-aligned one.
