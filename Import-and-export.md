# Import and export

## Property Export
In the Script Editor, File > Export, you have the possibility to export temporal, and distribution data that you have evaluated in the script editor as xvg or csv format.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/4676ef3e-8bc3-44a5-a401-c10894b62b9f" width="600" >
</p>

The density evaluated in the density volume window can also be saved as cube file:

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226318605-0f44ea8d-3206-424e-923a-49d654234bb4.png" width="600" >
</p> 


## Property import
In the script editor, you can import properties using the import function. One can import single or multiple column xvg or csv file as well as gromacs energy file (edr).
```
b = import(prop.xvg);
c = inport(prop.csv);
edr = import(energies.edr);
```
Once evaluated, the parameters are going to appear in the time line and distribution. In the case of the edr file, by hovering on the import keyword in the script editor, you can see all the terms contained in the edr file.
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/cff24b34-b3fc-4330-803a-276a12298597" width="600" >
</p> 
You can then make your selection to extract individual terms using the following syntax.

```
Coul = import('aspirin-phospholipase.edr', 67);
LJ = import('aspirin-phospholipase.edr', 68);
Tot = Coul + LJ;
``` 

Alternatively, you can use the name of the property you want to extract as a string.
```
Coul = import('aspirin-phospholipase.edr', "Coul-SR:Protein-AIN");
LJ = import('aspirin-phospholipase.edr', "LJ-SR:Protein-AIN");
Tot = Coul + LJ;
``` 



<p align="center">
<img src="
https://github.com/scanberg/viamd/assets/38646069/ee6ecc5c-a7f9-4422-800d-f584e6b98c75" width="600" >
</p> 
