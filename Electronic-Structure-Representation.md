# Electronic Structure Representation

The **Electronic Structure** representation draws an orbital or density from the loaded data. Use it alongside ordinary atom representations: in an embedded calculation, the electronic surface describes the QM region while the environment remains part of the same system.

For general representation controls, including groups, filters and isosurface rendering, see [Representations](Representations) and [Rendering](Rendering#isosurfaces).

## QM and embedding regions

VIAMD can read VeloxChem `.h5`, Molden `.molden` and TREXIO `.trexio` files. Available data depends on the file and on whether VIAMD was built with `VIAMD_ENABLE_QM=ON`; see [File formats](File-formats) and [Install](Install#step-3-configure-using-cmake).

For a polarizable-embedding VeloxChem calculation:

- The HDF5 output names the potential file in its SCF settings; the `.pot` file itself is separate and is looked for beside the `.h5`.
- Open the VeloxChem `.h5` as a system to add its environment sites. Loading it as supplemental data does not append those sites.
- The `.pot` supplies the embedding sites; its `_pe` and `_npe` fragment suffixes identify polarizable and non-polarizable fragments. When the run kept induced dipoles, VIAMD reads them from the HDF5 output.
- The environment sites join the atom system after the QM atoms. The `qm` and `environment` filters let you select the two regions in representation groups.

The environment's per-atom attributes include `atom/charge` and `atom/polarizability`; `atom/induced_dipole` is available when the calculation output contains induced dipoles. Use the `Attribute` coloring mode to color environment atoms by these values.

## Choose what to draw

Add an **Electronic Structure** representation. The **Source** options depend on the loaded data and can include molecular orbitals, electron density, natural transition orbitals, transition-density components, and other density properties saved in the file. Spin channels or components are offered only when the data provide them.

For an embedded system, a useful arrangement is:

1. Add an atom representation filtered by `qm` for the quantum region.
2. Add an **Electronic Structure** representation for its orbital or density.
3. Add a separate atom representation filtered by `environment` for the embedding sites; color it by a relevant attribute when available.

The surfaces are generated from the electronic data, not from the environment's atom representation. The environment can nevertheless influence the quantum calculation and can be shown in the same 3D view.

## Color surfaces by a field

In the representation's **Color** section, choose **Field** under **coloring**. VIAMD offers fields when the loaded data contain the required information:

| Field | What it describes |
|---|---|
| **Electrostatic Potential** | The QM region's nuclei and ground-state electron density. It does not include the embedding environment. |
| **Embedding Potential** | The environment's electrostatic potential on the QM surface. It includes induced dipoles when the calculation kept them; otherwise the UI identifies it as the permanent part only. |
| **Average Local Ionization Energy** | A property of the QM region derived from occupied orbitals. |
| **Local Electron Attachment Energy** | A property derived from bound virtual orbitals, when the data contain them. |

The **isovalue** defines the surface; the selected field colors that surface. Field isolines are contours of the color field on the surface, not additional density isosurfaces. See [Fields and isolines on electronic surfaces](Representations#fields-and-isolines-on-electronic-surfaces).

For a worked VeloxChem example, see [VeloxChem workflow](VeloxChem). For response spectra, transitions and critical-point analysis, see [Electronic Structure Analysis](Electronic-Structure-Analysis).
