# Electronic Structure Analysis

These analyses use electronic data supplied by the loaded calculation. Which windows and results are available depends on the file and the VIAMD build. Electronic analysis sits alongside the MD tools; it is not a separate workflow.

## Excited states and transitions

For VeloxChem response data, the **Response** window displays the spectrum. Selecting a peak activates the corresponding state in **Transition Analysis**. Transition analysis can show attachment and detachment densities and transition dipoles; **Charge Transfer Analysis** examines contributions from groups of atoms.

See the [VeloxChem workflow](VeloxChem#response-and-transition) for the example calculation. Electronic surfaces and their transition-density sources are described in [Electronic Structure Representation](Electronic-Structure-Representation).

## Electron-density critical points (QTAIM)

Open **Windows > Quantum Chemistry > Critical Points** to search and inspect critical points of the electron density. This tool is available upstream when the loaded electronic data provide the needed GTO basis and density.

- **Analytic** searches the GTO density directly; **Volume** searches a density sampled on a grid, so locations are limited by the voxel resolution.
- The window reports attractor, bond, ring and cage critical points, with density and position; the Laplacian is available when the analytic search provides the Hessian.
- Hovering over or selecting a point in the table highlights or selects its marker in the 3D view. **Paths** displays the supported paths between critical points.
- **Export** writes the critical points and paths as JSON or VTK PolyData (`.vtp`).

## CP branch previews

Chemical-environment attribution and non-covalent interaction (NCI) analysis are available on the fork's [`CP` branch](https://github.com/mathieulinares/viamd/tree/CP), not in upstream master. Their controls and outputs may change while the branch is under development.

For the electronic surfaces these analyses build on, see [Electronic Structure Representation](Electronic-Structure-Representation).
