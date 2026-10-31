# Electronic Structure Analysis

The analyses of a quantum-chemistry calculation are in **Windows > Quantum Chemistry**. They work alongside the MD tools: the same selection, highlighting and 3D view, and the same system when the calculation is QM/MM. Which windows appear depends on the loaded file; see [What the data provide](Electronic-Structure-Representation#what-the-data-provide).

| Window | Page | Needs |
|---|---|---|
| **Response** | [Spectra](Spectra): UV-vis, ECD, ORD, two-photon, IR, Raman, XPS, RIXS | a VeloxChem calculation of the property |
| **Transition Analysis** | [Transition analysis](Transition-analysis#transition-analysis): attachment and detachment densities, transition dipoles, transition diagram | VeloxChem excited states |
| **Charge Transfer Analysis** | [Transition analysis](Transition-analysis#charge-transfer-analysis): measured charge transfer between groups and atoms | VeloxChem excited states with NTOs |
| **Critical Points** | [Critical points](Critical-points): QTAIM critical points and bond paths | a GTO basis and density, from VeloxChem, Molden or TREXIO |

The **Summary**, **Orbital Grid** and **Export** windows of the same menu are described with the [Electronic Structure Representation](Electronic-Structure-Representation).

The windows are linked: selecting an excited state in **Response** selects it in **Transition Analysis** and **Charge Transfer Analysis**, hovering an XPS peak highlights its atom and core orbital, and hovering a critical point highlights its marker. See [Visual feedback](Linked-views).

## CP branch previews

Chemical-environment attribution and non-covalent interaction (NCI) analysis are available on the fork's [`CP` branch](https://github.com/mathieulinares/viamd/tree/CP), not in upstream master. Their controls and outputs may change while the branch is under development.
