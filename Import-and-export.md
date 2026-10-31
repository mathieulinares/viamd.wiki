# Import and export

## Property Export
In the Script Editor, **File > Export** opens the Property Export window. It writes what the script has evaluated, or what was loaded from an energy file, to a file.

> **Image placeholder:** Property Export with Data Type set to Distribution and the Property list showing a script result over all frames and over named periods.

* **Data Type**: *Temporal* (one value per frame), *Distribution* (the histogram, with a **Num Bins** slider) or *Density Volume*.
* **Property**: the series to write. It lists what the plots offer for that data type.
* **File Format**: a table format (such as xvg or csv) for temporal and distribution data, and `.cube` for a density volume.

Press **Export** and choose the file. The columns are written in the units shown on the plot axes. The density volume is written as a Gaussian Cube file.

### Results over periods

For **Distribution** and **Density Volume**, the property list also offers script results over named [periods](Periods-and-markers), for example `d1 (Bound)`. Choose that entry to export the result over its frames. **Temporal** exports the temporal property; it does not offer a separate entry for each period.

Select each result separately: exporting a distribution does not export all the comparison curves of a subplot together, or copy its styling. Period comparisons of loaded values require a script property that reads them with `attr(...)`.

Wait for an active evaluation to finish before exporting. Check the result's evaluation status first: available data is not necessarily up to date with your latest script or period edits.

[Shape space](Shape-space#export-and-script) has a separate toolbar export for the selected evaluated layer. It writes every evaluated frame, even when the displayed layer uses a period.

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

On the separate `amber` branch, Amber `mdout`/`mden` terms use paths such as `attr("amber_energy/etot")`; restarted segments have their own paths and time axes. See [Amber support](Amber-support#energy-series).

```
Coul = attr("edr/coul_sr_protein_ain");
LJ = attr("edr/lj_sr_protein_ain");
Tot = Coul + LJ;
```

Once evaluated, the properties appear in the Timeline and Distributions windows like any other. The [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) lists every term and column that was loaded, and you can drag one into the Timeline without writing a line of script. The [System window](System-window#series) lists them by file, and its context menu has **Copy script expression**. Hover `attr` in the script editor to see what it can read.

> `import()` no longer exists. A script that uses it must be changed to load the file and read it with `attr`.
