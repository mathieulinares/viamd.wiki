# VeloxChem workflow

This page follows one VeloxChem calculation into VIAMD. For reusable features, see [Electronic Structure Representation](Electronic-Structure-Representation) and [Electronic Structure Analysis](Electronic-Structure-Analysis). VeloxChem is an open-source quantum-chemistry package for molecular properties and spectroscopy; see the [website](https://veloxchem.org/) or [source repository](https://github.com/VeloxChem/VeloxChem).
 
<!-- TODO screenshot: replace the legacy banner image with a current VIAMD VeloxChem workspace overview. -->
![image](https://github.com/user-attachments/assets/604e6389-9712-4d7b-a945-9e0c1b187e28)


## Build support

Build VIAMD with `VIAMD_ENABLE_QM=ON` to enable the quantum-chemistry module and its HDF5 readers. See [Install](Install#step-3-configure-using-cmake) for current build instructions; the older VeloxChem-specific CMake switches are no longer needed.

## Visualizing VeloxChem output
### Loading and Representations
VeloxChem produces `.out` and `.h5` files. VIAMD reads the `.h5` for molecular and electronic-structure data. If it references a PE potential file, keep that `.pot` file beside the `.h5` and open the `.h5` as a system to load the environment sites too. See [QM and embedding regions](Electronic-Structure-Representation#qm-and-embedding-regions).

For this example, use the [provided output files](https://drive.google.com/drive/folders/1hO0n-yMODM_IZ30IdQAhA_T-VPNkj0on?usp=sharing) for a thiophene-quinoxaline system. Open `tq.h5` with **File > Open File...** or drag it into VIAMD.

By default VIAMD is going to create two representations, one for the atomic structure using Ball and Stick representation, and one for the electronic structure, with the HOMO orbital represented by default.

<!-- TODO screenshot: replace the legacy image with the current main window after loading the supplied VeloxChem HDF5 structure, showing the molecule and HOMO representation. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/2db705ab-1ab4-4280-bcd9-1551e4fe1853" alt="drawing" width="600">
</p>

In the electronic-structure representation, pick another **orbital**, tick **magnitude** to draw |Ψ| as a single surface, or change the **Source** to the electron density, an NTO or a transition density. See [Sources](Electronic-Structure-Representation#sources).

<!-- TODO screenshot: replace both legacy images with current VIAMD views of the orbital magnitude and electron density. -->
| Molecular Orbital Density    | Electron Density |
| -------- | ------- |
|![Screenshot from 2025-05-07 09-23-38](https://github.com/user-attachments/assets/ed55150e-083d-4e8b-9eb8-ce058ebdd7d8)|![Screenshot from 2025-05-07 09-25-04](https://github.com/user-attachments/assets/10334ab8-0351-49ca-afcf-a8ac95fe990d)|

### Orbital grid
Open **Windows > Quantum Chemistry > Orbital Grid** to look at several orbitals at once. Press **Goto HOMO** to center the grid on the frontier orbitals; the orbitals in the grid are highlighted in the table on the left, which lists every orbital with its energy and occupancy. See [Orbital Grid](Electronic-Structure-Representation#orbital-grid) for all controls.

<!-- TODO screenshot: replace the legacy image with the current Orbital Grid window showing the orbital table and grid. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/f206cc32-49cd-4728-beb9-d13562dd143d" alt="drawing" width="800">
</p>

### Response and transition
The output file was computed with absorption and circular dichroism for the first 10 excited states, saving the NTOs:

```
@response
property: absorption
nstates: 10
nto: yes
@end
```

Open **Windows > Quantum Chemistry > Response**. Set the x-axis unit and the broadening, and hover a peak to read its state. Click the peak of the first state: it becomes the selected state. **File > Export** writes the spectrum to an xvg or csv file. See [Spectra](Spectra).

<!-- TODO screenshot: replace the legacy image with the current Response window showing the spectrum and selected excitation. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/2731ff20-0518-4533-ab12-b4c5be7e0952" alt="drawing" width="600">
</p>

Open **Windows > Quantum Chemistry > Transition Analysis**. It shows the selected state: its detachment and attachment densities, built from the NTOs, and its electric and magnetic transition dipole moments. Selecting another state here or in the Response window updates both windows. **Settings** changes the density colors and the dipole colors and scale.

<!-- TODO screenshot: replace the legacy image with the current Transition Analysis window showing attachment and detachment densities and transition dipoles. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/56623d47-56f3-4e11-a940-bfd8d8e44327" alt="drawing" width="900">
</p>

<!-- TODO screenshot: replace the legacy image with the current Transition Analysis settings for density colors and dipole scaling. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/33e8541a-8520-436f-a124-dd4006d5d529" alt="drawing" width="400">
</p>

### Local excitation or charge transfer
To tell whether an excitation stays on the thiophene or moves charge to the quinoxaline, split the molecule into two groups. All atoms start unassigned.

1. In the Transition Analysis 3D panel, select the atoms of the thiophene ring: <kbd>Shift</kbd> + left click on atoms, or <kbd>Shift</kbd> + drag. <kbd>Shift</kbd> + right click deselects.
2. Right click one of the selected atoms and choose **Assign to new group**.
3. Repeat for the quinoxaline moiety.
4. Tick **Edit mode** and rename the groups THIO and QUIN.

<!-- TODO screenshot: replace the legacy image with the current transition-group editing view, showing selection and assignment to a new group. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/be8e68b6-0938-4367-b3c4-873398040513" alt="drawing" width="400">
</p>

In the transition diagram, the bottom shows how the detachment density is shared between the groups, the top how the attachment density is shared, and the middle the transfer between them. The first excited state is dominated at 73 % by a local excitation on the quinoxaline, while the fourth state has clear charge-transfer character, with 53 % of the charge moving from the thiophene to the quinoxaline.

<!-- TODO screenshot: replace both legacy images with current transition diagrams for the first and fourth excited states. -->
| First Excited State | Fourth Excited State |
| -------- | ------- |
|![image](https://github.com/user-attachments/assets/0f1c6dd6-007f-4bf0-b474-15f081a6700c) | ![image](https://github.com/user-attachments/assets/fb287c3d-4c13-4564-820e-151e47b84cd8)|

The diagram infers the group-to-group transfer from the two distributions. To measure it, open **Windows > Quantum Chemistry > Charge Transfer Analysis**, which uses the same groups, and choose the **Atoms via NTOs** route. See [Transition analysis](Transition-analysis) for both windows.
