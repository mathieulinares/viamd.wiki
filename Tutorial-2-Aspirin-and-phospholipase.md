# Tutorial 2: aspirin leaving phospholipase A2

This second tutorial is going to use the dataset #2. This dataset consists of an aspirin ligand being pulled out of its specific binding to Phospholipase A2. The dynamic was performed from the crystal structure (1OXR) of the complex. In this dynamic a biased potential was applied to pull the molecule out of pocket. This trajectory has been obtain with GROMACS using the Amber force-field. This trajectory was produce for pedagogical purpose for this tutorial. It is available to download from the provided [link](https://drive.google.com/drive/folders/1UkJ0Aeu8Z91gFymqKp_cZ9j004n7lWgC?usp=drive_link). An edr file of the trajectory is also provided.

![Screenshot from 2023-09-08 13-37-15](https://github.com/scanberg/viamd/assets/38646069/d4d16504-d279-492e-8303-867db54f0f2b)

## Prerequisite knowledge
You are expected to have performed the [first tutorial](Tutorial-1-Alanine-chain) before starting this one.
   
## Loading and basic representations
* By using the menu *File* > *Open File...*, load the file aspirin-phospholipase.gro. 
* Then by using the menu *File* > *Open File...*, load the corresponding trajectory file aspirin-phospholipase.xtc.
* Alternatively you can drag and drop the two files successively. Open **Windows > System** to see what was loaded (see the [System window](System-window)).
* Open the *Representations* window and modify to have two representations:
  * One for the Protein with Cartoon type and Secondary Structure coloring.
  * One for the aspirin (residue name: AIN) with Spacefill type and Type coloring.
<details>
 <summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228208460-456d2af3-9590-4cc8-b120-4b9f72594328.png" width="900">
</p>
</details>


## Recentering
* In the *Selection* menu, set *Select by* to *Component*. Select the aspirin molecule with <kbd>Shift</kbd> + left click, right click it and choose *Set as Centering Target*. Then open the *Operations* menu and tick the box next to *Center Target*. See [Centering the trajectory](Spatial-view#centering-the-trajectory).
* Play the trajectory.
* Recenter the trajectory on the protein: set *Select by* to *Instance*, select the protein, and choose *Set as Centering Target* again. 

## Dynamic representations
* In the Animation window, go at the beginning of the trajectory.
* By using the keyword within, add two new representations:
  * One for the atom in the protein within a radius of 5 Å of the residue AIN. Aka, the pocket. This representation should have Licorice type and Res Idx coloring.
  * One for the atom of water within in a radius of 4 Å of the residue AIN. This representation should have Licorice type and Type coloring.

<details>
 <summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228209304-ae862438-8f00-45ec-a16b-2cf071581530.png" width="900">
</p>
</details>

* Play the dynamic without ticking the two auto-update checkboxes and observe what is happening. 
* Go to the beginning of the trajectory.
* Tick the box to auto-update for the representation of water around the aspirin molecule only and play the dynamic. In this way, you keep the representation of the pocket unchanged when the molecule is leaving the pocket, while the water around the aspirin molecule are updated for every frame.
* You can observe that the dynamic selection used so far incorporate the atoms within 5 Å of residue AIN. Try to modify the two expressions used for filtering by using the function 'residue()' to incorporate all the atom of a residue if any atom of this residue is included.

<details>
 <summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228209764-d32cbc22-f07c-41c5-938e-1db0eb1a1157.png" width="900">
</p>
</details>


## Visual
Take some time to look at the *Visuals* menu, where one can tune several parameters to improve the look of the visualization. See [Rendering](Rendering).

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226549498-69c7555c-dbe0-404e-ae1e-d3a5590e3460.png" width="400">
</p>

* You can choose the camera *Mode* between Orthographic and Perspective and change the field of view for the latter, you can also change the background color and its intensity.
* *Temporal Anti-Aliasing* reuses the previous frames to smooth the image. It comes with an optional *Motion Blur* and *Sharpen*.
* *Ambient Occlusion* darkens the creases and cavities. You can choose its *Mode* (*Performance* or *Quality*), its *Intensity*, and a *Temporal Filter* that removes the flicker. These are important to play with to properly describe shadow in cavity for example.
* Change the *Depth of Field* to create some blur effect. For that double click on the aspirin molecule to focus the camera on it and adjust the *Blur Strength*.
* Tonemapping: VIAMD internally uses an ad-hoc physically based lighting model with photometric units as floating point numbers that needs to be mapped to the display range (0-255). The tonemapper controls performs this operations and can be configured using parameters such as exposure and gamma to control the curve.
* *Simulation Box* displays the simulation box in the spatial view. You can adjust the line color.

<details>
<summary>Reveal to see if you did a better job than the author of this tutorial to create a beautiful visualization</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228210760-f4b21dc3-7bbf-45df-b6c1-945931dfba1e.png" width="900">
</p>
</details>

## Selection 
In this part of the tutorial we will use the selection tools to define the binding pocket of the aspirin molecule. In the spatial view, the user can make spatial selections of individual atoms or regions by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, <kbd>Shift</kbd> + right click. With a right click on the selected region and choosing the Selection menu, you can invert, query or grow your selection.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225879783-8cac2e16-d84a-42cc-b819-abd46856af2b.png" width="200">
</p>
In the selection menu, you can choose your level of granularity (Atom, Component or Instance) and grow following covalent bond or radially. The selection is going to be applied only to active representations. Finally your selection can be stored and used later in the script editor or in the representation window. Alternatively a right click on your selection in the spatial view, followed by a click on script, will allow you to save your selection in the script editor.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226302917-8121a6cf-f48d-478a-b47a-96916526bd4e.png" width="400">
</p>

We are now going the selection tool to select the pocket and save the selection. We are going to do that in two ways
* The first way is going to take profit of the filtering done in the representations:
  * Use a Spacefill representation for the residue of protein within 5.0 Å of the aspirin molecule.
  * Set *Select by* to *Component* in the *Selection* menu.
  * In combination with the <kbd>Shift</kbd> key, left click on all the residue making the pocket. You can rotate and zoom, as well as move backward and forward to move the aspirin molecule away.
  * Do a right click on your selection and select script, save your selection at the residue level in the script editor. 
  * Rename your selection as pocket_1 in the script editor
<details>
<summary>Reveal to see how your system should look like.</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228213807-fdb8e58b-735a-470d-bd1d-9ebdae7365d6.png" width="900">
</p>
</details> 
<details>
<summary>Another option</summary>
Instead of manually left clicking on all the residue making the pocket, one could make use of the previous representation to target all the atoms making the pocket:

```
sel1 = residue(protein and within(5.0, resname("AIN")));
```
</details>

* Another way to select the pocket is to use the radial grow tool of the selection:
  * Let's start by hiding the water molecule in our representations and go at the beginning of the trajectory.
  * Select the aspirin molecule and then right click on it to open the selection menu and choose Grow.
  * Choose radial and grow by 5Å and then Apply.
  * Remove the aspirin molecule from your selection: <kbd>Shift</kbd> + right click on the aspirin.
  * In the Selection menu, you can Create a new stored selection.
  * Call it pocket_2 and store it.
  * Now pocket_2 could be used as a filter for representations or property calculation.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228216228-f565724a-1554-46e9-9d27-e460da1f9eb8.png" width="900">
</p>
</details>

## Property calculation
In this part of the tutorial, we will define some key geometrical parameters to analyze this trajectory.
* Let's start by evaluating the dihedral `dih1`, dihedral angle by the individual atoms `8`, `17`, `18`, and `20`of the aspirin molecule: 
  * This can be done directly in the script editor. Note, that if you want to do that by selecting the four atoms in the spatial view, you need first to set *Select by* to *Atom* in the *Selection* menu.
  * Evaluate and display the timeline.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228221058-bbd3c58f-3da5-4bfd-90a7-303b09aa8f76.png" width="900">
</p>
</details>

* Let's now focus on calculating the distance between the pocket and the aspirin molecule. A simple way to do that is to use the distance function:
```
d1 = distance(pocket_1,resname("AIN"));
```

* Play with the language with trying the different expressions and use visual feedback to understand the difference between the different expression: 
```
d2 = distance_pair(pocket_1,resname("AIN"));
d3 = distance_pair(pocket_1,com(resname("AIN")));
d4 = distance_pair(flatten(pocket_1),com(resname("AIN")));
```

* Let's know focus on dih1 and d1 only, we recommend to hide the other series in the Timeline and Distributions (click their legend entries):
  * You can turn on the filtering in the timeline to obtain filtered distribution.
  * By looking at both dih1 and d1 properties and playing the dynamic with filtering, we can clearly correlate the change in dih1 to the distance to the pocket. When bound to the protein, the aspirin is locked in a conformation and start to rotate freely after leaving the pocket.

<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/228239018-a6d7853e-ccdc-429c-8c75-9935364dbb46.png" width="900">
</p>
</details>

## Import parameters
Load the energy file `aspirin-phospholipase.edr` like the other files (**File > Open File...**, or drop it on the window). Then [read](Import-and-export#importing-data-from-files) the LJ and Coulombic interaction energies between the protein and the aspirin molecule with `attr`, and sum them as a new property `Tot`. You can also find the energy terms in the [System window](System-window#series), under *Series*, and drag them into the Timeline:

```
Coul = attr("edr/coul_sr_protein_ain");
LJ = attr("edr/lj_sr_protein_ain");
Tot = Coul + LJ;
```
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="
https://github.com/scanberg/viamd/assets/38646069/d5f94870-1a53-48ac-92d5-01fb72299ba6" width="900">
</p>
</details>

Take some time to explore the trajectory with all the properties plotted and filtering to understand how they are connected.

## Save your workspace (.via)
A workspace file (.via) can be saved and will include information regarding your trajectory input file(s) (relative path with respect to via file), the camera position and focus, the different representations used, the content of your VIAMD script editor as well as some rendering information (SSAO,...). This .via file can then be loaded directly in VIAMD (Open Workspace). Alternatively, you can drag and drop a via file in VIAMD for automatic loading. 
* Save your workspace.
* Open it with a text editor and text some time to understand the different part.
* You can modify the .via file in a text editor prior to opening in with VIAMD.  

<details>
<summary>This is more or less how your workspace file should look like</summary>
<pre>
[Files]
MoleculeFile=aspirin-phospholipase.gro
TrajectoryFile=aspirin-phospholipase.xtc
CoarseGrained=0
Deperiodize=1

[Animation]
Frame=91.126
Fps=6.32
Interpolation=2

[RenderSettings]
SsaoEnabled=1
SsaoIntensity=10
SsaoRadius=7.146
SsaoBias=0.26
DofEnabled=0
DofFocusScale=1

[Camera]
Position=1.80133,21.8221,77.5342
Rotation=0.0953498,-0.465246,0.140921,0.868675
Distance=54.3429

[Representation]
Name=rep
Filter=protein
Enabled=1
Type=3
ColorMapping=8
StaticColor=1,1,1,1
Radius=1
Tension=0.5
Width=1
Thickness=1

[Representation]
Name=rep
Filter=resname("AIN")
Enabled=1
Type=0
ColorMapping=1
StaticColor=1,1,1,1
Radius=0.667
Tension=0.5
Width=1
Thickness=1

[Representation]
Name=rep
Filter=protein and residue(within(5.0,resname("AIN")))
Enabled=1
Type=1
ColorMapping=4
StaticColor=1,1,1,1
Radius=0.652
Tension=0.5
Width=1
Thickness=1

[Representation]
Name=rep
Filter=resname("SOL") and residue(within(4.0,resname("AIN")))
Enabled=1
Type=1
ColorMapping=1
StaticColor=1,1,1,1
Radius=1
Tension=0.5
Width=1
Thickness=1

[Script]
Text="""pocket_1 = residue({5,9,18,21:23,27:31,44,47:48,63,100});
dih1 = dihedral(8, 17, 18, 20) in resname("AIN");
d1 = distance(pocket_1,resname("AIN"));
d2 = distance_pair(pocket_1,resname("AIN"));
d3 = distance_pair(pocket_1,com(resname("AIN")));
d4 = distance_pair(flatten(pocket_1),com(resname("AIN")));
Coul = attr("edr/coul_sr_protein_ain");
LJ = attr("edr/lj_sr_protein_ain");
Tot = Coul + LJ;
"""

[Selection]
Label=pocket_2
Mask=###JwMAAAABAAIAgAAC8P8fIAgBwH8gBIAAB/j//wAA4P//YBcgDCAAAAeAGYAAAP5AM+AFEkAAAvD/P0AG4BwAAcD/4AFu4AUAAsD//0Ce4BcABAAAAAAA###
</pre>
</details>

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/227518757-590d3bfa-ee6b-42eb-b371-25743da1b208.png"  width="150" alt="This is the VIAMD logo" >
</p>

