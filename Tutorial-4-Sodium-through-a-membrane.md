# Tutorial 4: sodium through a membrane

This simulation shows sodium ions passing though a membrane under an electric field. The dataset is available following the [link](https://drive.google.com/drive/folders/16dKDKavxZLwZM5zOKuShInsriSrTvUxZ?usp=drive_link). This dataset has been provided by Koushik Choudhury and Lucie Delemotte and is extracted from their work "Modulation of Pore Opening of Eukaryotic Sodium Channels by π‑Helices in S6". [J. Phys. Chem. Lett. 2023, 14, 25, 5876–5881](https://doi.org/10.1021/acs.jpclett.3c00803)

![Screenshot from 2024-05-14 13-42-43](https://github.com/scanberg/viamd/assets/38646069/87fe57c6-57c8-4c7d-98a3-01d54a2678dd)

## Prerequisite knowledge
You are expected to have performed the [first](Tutorial-1-Alanine-chain), [second](Tutorial-2-Aspirin-and-phospholipase), and [third](Tutorial-3-Amyloid-probes) tutorial before starting this one.

## Loading data and representations
* By using the menu *File* > *Open File...*, load the file step7_production_rest.gro 
* Then by using the menu *File* > *Open File...*, load the corresponding trajectory file ef.xtc

Upon Loading, VIAMD has created several representations for the protein, ion, membrane and water. By default water is not shown.
For Loading, it is also possible to drag and drop the gro and xtc file one after the other in the VIAMD window.
Let's clean the script editor, and tick the boxes next to *Wrap into Box* and *Make Whole* in the *Operations* menu for a better visualization.

<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/cecd2088-6f7c-409e-b271-92aa53a8fa82" width="900">
</p>
</details>

## Properties calculations

### Positions of Sodium across the membrane
Given the orientation of the membrane in the box, the Sodium ions are passing through following the z-axis of the box. We can collect the z-coordinate of each sodium atom by defining a variable NA using the coord_z function.

```
NA = coord_z(resname("SOD"));
```
This variable NA is of dimension 138 because of the 138 atoms of Sodium present in the system.
After evaluation, we can plot the positions of the Sodium atoms in the timeline and distribution windows. 
In the Timeline, let's plot the position for all the ions by adding the `NA` property (the first one) from the *Properties* menu, or by dragging it from the [Attributes](Attributes) window. By right clicking its legend entry, change the plot type to *Scatter* and the color to *Colormap*. Adjust the marker if needed.
Do the same for the distribution, and try to locate the id of the ion(s) spending a lot of time inside the membrane.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/cbcbd99b-f59f-4adc-af22-24f37676072b" width="900">
</p>
</details>
 
### Densities across the box.
Using the density function along the z-axis, we can evaluate the density of sodium, water, protein and the membrane as follow.
```
dNA = density_z(resname("SOD"));
dwat = density_z(water());
dprot = density_z(protein());
dmem = density_z(resname("POPC"));
```
Evaluate and plot those densities in a second subplot of the Distributions window.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/6b0a22f8-b1b1-4305-91ed-ab9ebc8da284" width="900">
</p>
</details>
 
### Finding the bottleneck

When looking at the coordinate of the sodium atoms, we have identified an atom that had a significant distribution at the center of the membrane (Id 103). Let's create a representation for this atom an hide all representations but the protein. Place yourself around the middle of the trajectory, when this sodium atom stay in the middle of the membrane.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/85aa5c1d-d4b7-4c65-9cef-60af4e3c1304" width="900">
</p>
</details>

In the selection menu on top, set *Select by* to *Component*. Then <kbd>Shift</kbd> + click to select the sodium atom and then right click on it, and the Selection > Grow. This will open the Selection Grow window. Change the grow mode to radial and then grow by 5 Å and Apply to get an active selection. Remove then the sodium from the selection with a <kbd>Shift</kbd> + right click. Finally you can right click on the amino acid highlighted to save your selection in the script.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/e60c65a8-b2c5-4241-bae6-0b5fa7b949e8" width="900">
</p>
</details>

Let's rename this selection as bn for bottleneck and create a new representation for it using bn as a filter.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/7cb38879-11ec-46a8-8709-3cc5b6980e55" width="900">
</p>
</details>
 
### Counting Sodium atom next to the bottleneck

We can now use the bn selection to calculate the number of sodium atom next to the bottleneck using the count function.

```
c = count(resname("SOD") and within(7.0,bn));
```

After evaluation, plot the variable c in the Timeline in a new subplot.

<details>
<summary>Reveal to show how your system should look like.</summary>
<p align="center">
<img src="https://github.com/user-attachments/assets/625f56a0-0e29-4aa1-a57a-e2624c125bbf" width="900">
</p>
</details>



## Workspace

Save your workspace (**File > Save Workspace**) so that the script and the representations are kept. See [Load data and workspaces](Load-data-and-workspaces).
