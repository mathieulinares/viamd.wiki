# VIAMD for VeloxChem

VIAMD supports visualization of VeloxChem output. VeloxChem is a Python-based open source quantum chemistry software developed for the calculation of molecular properties and simulation of a variety of spectroscopies. VeloxChem features interactive program access through Jupyter notebooks as well as large-scale calculations in contemporary high-performance computing (HPC) environments. To know more about VeloxChem please visit the [website](https://veloxchem.org/) or the [github](https://github.com/VeloxChem/VeloxChem).
 
<!-- TODO screenshot: replace the legacy banner image with a current VIAMD VeloxChem workspace overview. -->
![image](https://github.com/user-attachments/assets/604e6389-9712-4d7b-a945-9e0c1b187e28)


## Installation
### Step 1: Get up to date with VIAMD

Pull the latest version:

```git pull --recurse-submodules```

### Step 2: Install dependencies 
Apart from the other dependencies, VIAMD needs the libhdf5-serial-dev library for handling the VeloxChem's hdf5 files.

For Ubuntu:
```sudo apt-get install libhdf5-serial-dev```

For Mac:
```brew install hdf5```

### Step 3: Configure using CMAKE
```
cd viamd
mkdir build
cd build
cmake -DVIAMD_ENABLE_VELOXCHEM=ON -DMD_ENABLE_VLX=ON ..
```
At this stage, the path to the HDF5 libraries should be defined:
<!-- TODO screenshot: replace the legacy image with the current CMake configuration showing HDF5/VeloxChem enabled. -->
![image](https://github.com/user-attachments/assets/9592913e-4a21-455d-b188-16a41c8ac19a)

### Step 4: Build
```
cmake --build .
```

### Step 5: Run
```
cd bin
./viamd
```

## Visualizing VeloxChem output
### Loading and Representations
As output, VeloxChem is producing a file.out and a file.h5. Only the h5 file is used for visualization in VIAMD. For the following we are going to use the [output files provided](https://drive.google.com/drive/folders/1hO0n-yMODM_IZ30IdQAhA_T-VPNkj0on?usp=sharing) for a thiophene quinoxaline system.
* By using the menu *File* > *Open File...*, load the file tq.h5
* Alternatively you can drag and drop the file tq.h5 in VIAMD.

By default VIAMD is going to create two representations, one for the atomic structure using Ball and Stick representation, and one for the electronic structure, with the HOMO orbital represented by default.

<!-- TODO screenshot: replace the legacy image with the current main window after loading the supplied VeloxChem HDF5 structure, showing the molecule and HOMO representation. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/2db705ab-1ab4-4280-bcd9-1551e4fe1853" alt="drawing" width="600">
</p>

In addition to the orbital, you can also plot the molecular orbital density (the square of the orbital) or the electron density.
<!-- TODO screenshot: replace both legacy images with current VIAMD views of the molecular orbital density and electron density. -->
| Molecular Orbital Density    | Electron Density |
| -------- | ------- |
|![Screenshot from 2025-05-07 09-23-38](https://github.com/user-attachments/assets/ed55150e-083d-4e8b-9eb8-ce058ebdd7d8)|![Screenshot from 2025-05-07 09-25-04](https://github.com/user-attachments/assets/10334ab8-0351-49ca-afcf-a8ac95fe990d)|

### Orbital grid
By clicking on *Windows* > *VeloxChem* > *Orbital Grid*, you will display the Orbital Grid.

<!-- TODO screenshot: replace the legacy image with the current Orbital Grid window showing the orbital table and grid. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/f206cc32-49cd-4728-beb9-d13562dd143d" alt="drawing" width="800">
</p>

The grid is tunable in dimension up to 4 x 4, one can change the color for the positive and negative phase of the orbital as well as the transparency. The table on the left shows all the orbitals and their energy and occupancy, the orbital showed in the grid are highlighted in grey in the table.

### Response and Transition 
In the output file provided we have calculated the absorption and circular dichroism for the first 10 excited states and saved the NTO as requested in the input file.

```
@response
property: absorption
nstates: 10
nto: yes
@end
```
To open the response windows and visualize your spectra, click on *Windows* > *VeloxChem* > *Response*

In the response window, you can choose your unit for the x-axis, choose a broadening type and value. By clicking on a specific peak, you will display information about this state. By clicking on *File* > *Export* in the response window, you can export your spectra to xvg or csv file.

<!-- TODO screenshot: replace the legacy image with the current Response window showing the spectrum and selected excitation. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/2731ff20-0518-4533-ab12-b4c5be7e0952" alt="drawing" width="600">
</p>

To open the Transition Analysis windows and analyze the different transitions, click on *Windows* > *VeloxChem* > *Transition Analysis*.
The Response and Transition Analysis windows are interactively connected, so clicking on the peak in the response window will activate this specific state in the transition Analysis window and vice versa.

<!-- TODO screenshot: replace the legacy image with the current Transition Analysis window showing attachment and detachment densities and transition dipoles. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/56623d47-56f3-4e11-a940-bfd8d8e44327" alt="drawing" width="900">
</p>

In the transition analysis window, the attachment and detachment density are built from the NTO for each excited state. The electric and magnetic transition dipole moment are also shown. In Settings, one can change the color of the density as well as the color and scaling factor of the transition dipole moments.

<!-- TODO screenshot: replace the legacy image with the current Transition Analysis settings for density colors and dipole scaling. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/33e8541a-8520-436f-a124-dd4006d5d529" alt="drawing" width="400">
</p>

The point of the transition analysis window is to study the transition in more details and to decompose it in terms of subgroups of your system to determine local excitation versus charge transfer character. By default, the system understudy is divided in two based on the atom number but the user can redefine the groups. By clicking on edit mode, one can delete the existing group 
(red cross) to start with a blank canvas. To select, one can use the <kbd>Shift</kbd> + left click on specific atom or click and drag. To unselect use <kbd>Shift</kbd> + right click. <kbd>Shift</kbd> + left click on background will unselect everything. Try to select all the atoms of the thiophene ring and then right click on one of the atom and click on *Assign to new goup*. Repeat the operation for the quinoxaline moiety.

<!-- TODO screenshot: replace the legacy image with the current transition-group editing view, showing selection and assignment to a new group. -->
<p align="center">
<img src="https://github.com/user-attachments/assets/be8e68b6-0938-4367-b3c4-873398040513" alt="drawing" width="400">
</p>

By clicking on Edit mode, you can rename the groups to THIO and QUIN to update the transition diagram. The bottom part of the transition diagram gives the distribution of the detachment density between the two groups, and the top part gives the distribution of the attachment density between the two groups. The middle part of the diagram indicates the transfer between the two groups upon the studied electronic transition. For instance, the first excited state is dominated at 73 % by a local excitation on the quinoxaline moiety while the fourth state exhibit a clear charge transfer character with 53% of the charge being transfered from the thiophene to the quinoxaline.
<!-- TODO screenshot: replace both legacy images with current transition diagrams for the first and fourth excited states. -->
| First Excited State | Fourth Excited State |
| -------- | ------- |
|![image](https://github.com/user-attachments/assets/0f1c6dd6-007f-4bf0-b474-15f081a6700c) | ![image](https://github.com/user-attachments/assets/fb287c3d-4c13-4564-820e-151e47b84cd8)|



