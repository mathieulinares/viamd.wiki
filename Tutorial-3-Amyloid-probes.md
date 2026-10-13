# Tutorial 3: probes binding amyloid fibrils

> The steps for the Density volume and the Shape space need the VIAMD version with the unified series model, not yet released.

This third tutorial is going to use the dataset #3. This non-biased molecular dynamic simulation illustrates the binding of a pentameric oligothiophene used for the detection of amyloid-β(1–42), responsible for Alzheimer’s disease. It is available to download from the provided [link](https://drive.google.com/drive/folders/10Jx_90a15QQfIE0AMzxE3mj_lUQtTp0z?usp=drive_link).
![Screenshot from 2023-09-08 12-53-25](https://github.com/scanberg/viamd/assets/38646069/d44d3204-3f5f-4dab-9ac2-278a6880f08c)


## Prerequisite knowledge
You are expected to have performed the [first](Tutorial-1-Alanine-chain) and [second](Tutorial-2-Aspirin-and-phospholipase) tutorial before starting this one.
   
## Loading and basic representations
* By using the menu *File* > *Open File...*, load the file amyloid-pftaa.gro 
* Then by using the menu *File* > *Open File...*, load the corresponding trajectory file amyloid-pftaa.xtc
* Open the *Representations* window and modify to have two representations:
  * One for the Protein with Cartoon type and Secondary Structure coloring.
  * One for the PFTAA molecules, aka probes (residue name: PFT) with Spacefill type and Type coloring.
<details>
<summary>Reveal to show how your system should look</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/8fd41a01-9136-487d-b3d0-2917bbb69adf" width="900">
</p>
</details>


## Which probes are adsorbed?

The question of this tutorial is what a probe does to its shape when it sticks to the fibril. A first step is to tell which probes stick.

* In the script editor, write the closest distance between each probe and the protein, and evaluate:

```
d = distance_min(resname("PFT"), protein);
```

`resname("PFT")` is one selection per probe, so `d` has one value per probe, and `distance_min` measures between atoms. Add `d` to the Timeline. A probe that sticks stays at 1.5 to 2 Å from the protein, a probe that does not wanders far away.

![The distance of every probe to the protein along the trajectory](img/Tutorial-3-Amyloid-probes/probe-distances.png)

* In the Distributions, drag the range at the edge of the plot to keep only the distances below 2 Å. The frames where a probe is that close are shaded in the Timeline (see [Filtering](Filtering)).
* To count the adsorbed probes along the trajectory, use `nb = count(residue(resname("PFT") and within(2.0, protein)));`. It is slow, comment it out once you have looked at it.

### Two groups: adsorbed and free

We compare the probes that are adsorbed from the start with the probes that never are.

* Go to the first frame. Open **Selection > Query**, type `resname("PFT") and within(2.0, protein)` and Apply. Right click one of the highlighted probes, choose **Script**, and save the selection at the residue level. Name it `ads`.
* Go to the last frame and do the same. Name the selection `ads_end`. Then write the probes that are not in it:

```
free = residue(resname("PFT") and not ads_end);
```

* Check the two groups with the same distance as before:

```
d_ads = distance_min(ads, protein);
d_free = distance_min(free, protein);
```

![The distance to the protein of the adsorbed probes (top) and of the free ones (bottom)](img/Tutorial-3-Amyloid-probes/group-distances.png)

The probes of `ads` stay at about 1.6 Å, with a few short excursions, and the probes of `free` are never closer than a few ångström. The groups are what we want, and they hold for the whole run.

### Calculating dihedral angles
* Zoom in on a PFT molecule and select (<kbd>Shift</kbd> + left click) the four atoms 22, 20, 1, 2. Right click the selection, click on **Script**, and choose to calculate the dihedral angle for `resname("PFT")`. `dih1` appears in your script editor.
* Repeat for the three other dihedral angles between the thiophenes (the atoms are in the workspace below) and evaluate. Take some time to look at the distributions of the dihedral angles.
* Now calculate the same angles for each group, by adding a context to the calculation:

```
dih1_ads = dihedral(22, 20, 1, 2) in ads;
dih1_free = dihedral(22, 20, 1, 2) in free;
```

and likewise for `dih2` to `dih4`. Evaluate.
* To compare, group the two dihedral angles at the centre of the molecule, which are symmetric, in a single property: `dih_center_ads = {dih2_ads, dih3_ads};` and `dih_center_free = {dih2_free, dih3_free};`. Plot the two in the same Distributions subplot.

Note that the free probes are more often in the cis conformation than in the trans one, while for the adsorbed probes the trans conformation is preferred. The probes get more linear to fit into a pocket along the fibril.

### Planarity
* A planarity parameter can be defined from the successive dihedral angles of the oligomer, as proposed in [this](https://pubs.acs.org/doi/10.1021/jp506797j) article:

$$\mathrm{P} = \sum_{i}^{} \dfrac{||\theta_{i}|-90|}{90}$$

where $\theta_{i}$ is the dihedral angle between two adjacent rings, from -180 to 180. Each bond between two rings adds a value between 0 and 1: 0 when the rings are out of plane with each other, 1 when they are planar.

* In the script:

```
p_ads = ( abs(abs(dih1_ads) - PI/2) + abs(abs(dih2_ads) - PI/2)
        + abs(abs(dih3_ads) - PI/2) + abs(abs(dih4_ads) - PI/2) ) / (PI/2);
```

and the same with `_free`. Evaluate and add the two to the Distributions.
![Top: the four dihedral angles of all the probes. Middle: the central dihedral angles of the adsorbed and of the free probes. Bottom: the planarity of the two groups](img/Tutorial-3-Amyloid-probes/dihedrals-and-planarity.png)

* The peak of the planarity is higher for the adsorbed probes. With the change of the dihedral angles, we conclude that on the fibril the molecules are more linear and also more planar than the free ones.

## Spatial distribution function
* Calculate the spatial distribution function of the PFT molecules around the repeating unit of the fibrils with an extent of 50 Å (the `sdf` line of the [workspace](examples/tutorial-3.via)) and evaluate.
* Open the [Density volume](Density-volume) window. Add the volume from its **Properties** menu, or drag it from the [Attributes](Attributes) window (the row with the cube icon). It appears as a chip under the menu bar, drawn as one isosurface.
* Right click the chip to change the isovalue and the colour, switch to direct volume rendering, clip the volume, or superimpose the reference structures. **Duplicate** the layer to show the same volume with another style.

<details>
<summary>Reveal to show how your system should look</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/e2e3f696-b1a1-459b-b6ae-661a8f020ef2" width="900">
</p>
</details>

## Shape space 
* Write a shape space property for the adsorbed group in the script, `s_ads = shapespace(ads);`, and evaluate. You can also select the molecules in the 3D view and use the **Create Property** row of the [Shape space](Shape-space) window.
* Add `s_ads` to the window from its **Properties** menu. You can see the shape space distribution for the 12 molecules in the group. Hover a legend entry to highlight its molecule in the 3D view, and click it to hide or show that molecule. Identify the five molecules that have the narrowest distribution, with a cluster of points close to linear. Using those tools, build a subgroup for those five molecules and call it `super_ads`.
<details>
<summary>Reveal to show how your system should look</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/6369c34d-9c30-4a8e-8d69-0173cd2192c2" width="900">
</p>
</details> 
* Calculate the dihedral angle and group the central dihedral angles for this super_ads subgroup. Calculate also the planarity parameter for this subgroup. Evaluate and look at the distribution in comparison with the ads group on free group. See how those molecules are only in trans conformation and are more planar than the one in the two other groups.
<details>
<summary>Reveal to show how your system should look</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/57e083af-1542-42bb-85a1-1f6eeedee9fa" width="900">
</p>
</details> 

## Workspace
You can save your workspace so you do not have to type all those formulas again. The workspace of this tutorial, with the whole script, is [tutorial-3.via](examples/tutorial-3.via). Put it next to `amyloid-pftaa.gro` and `amyloid-pftaa.xtc` and open it. See [Example workspaces](Example-workspaces).
