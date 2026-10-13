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


## Structure export
To write atoms and frames as `xyz` or `pdb`, see [Structure export](Structure-export).

## Importing data from files

See [File formats](File-formats) for what each file adds.

Files holding properties computed elsewhere (GROMACS energies, xmgrace plots, tables) are loaded next to the trajectory: drop them on the window or use **File > Open File...**. They are not read by the script. What they hold becomes *attributes* of the trajectory, and the script reads an attribute with [`attr`](Language-reference#attr).

| File | Read with |
|---|---|
| Energy file (`.edr`) | `attr("edr/potential")` |
| xmgrace columns (`.xvg`) | `attr("xvg/energy/coul_sr_prot_sol")` |
| Comma separated (`.csv`) | `attr("csv/distances/d1_nm")` |

The name after the file kind is the term or column name written in lower case letters, digits and `_`. For an energy file, `Coul-SR:Protein-AIN` becomes `coul_sr_protein_ain`. A file with a time axis must cover every frame of the trajectory.

```
Coul = attr("edr/coul_sr_protein_ain");
LJ = attr("edr/lj_sr_protein_ain");
Tot = Coul + LJ;
```

Once evaluated, the properties appear in the Timeline and Distributions windows like any other. The [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) lists every term and column that was loaded, and you can drag one into the Timeline without writing a line of script. The [System window](System-window#series) lists them by file, and its context menu has **Copy script expression**. Hover `attr` in the script editor to see what it can read.

> `import()` no longer exists. A script that uses it must be changed to load the file and read it with `attr`.
