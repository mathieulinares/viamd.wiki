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
  * One for the PFTAA molecules, aks probes (residue name: PFT) with Spacefill type and Type coloring.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/8fd41a01-9136-487d-b3d0-2917bbb69adf" width="900">
</p>
</details>


## Property calculations

### Defining groups for adsorbed and non-adsorbed molecules
* We can start by counting the number of residue PFT attached to the amyloid fibrils during the trajectory. You can use the count and within function to select all the probes within 2.0 Å of the protein and then evaluate.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/787ddcf6-5575-4e4b-a96b-3e9aa62a967f" width="900">
</p>
</details>

* By hovering on the time line, you can see the number of molecules attached to the fibrils along the trajectory. This operation being computationally intense, we recommend you to comment this line for the rest of the tutorial.

* We are then going to select a subset of probes that are adsorbed during the full trajectory. For that place yourself at the first step of the simulation and use the Selection Query to select all the PFT residues within 2.0 Å of the protein. Apply and save your selection by right clicking one of the highlighted molecules. Name your selection "ads" in the script and evaluate it.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/22041c2d-5213-4818-81ca-9eb529d70fe3" width="900">
</p>
</details>

* To check that all the molecules in the ads subset stay adsorbed during the full trajectory. You can define new representation using the "ads" filter and coloring the molecules in red for instance (*Uniform Color*), You need to increase slightly the vdw radius of the representation. By playing the trajectory, you can make sure than all the red molecules stay adsorbed. 
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/860fc31c-0a08-469c-90c6-9971ece409c1" width="900">
</p>
</details>

* To define a subset of molecules not adsorbed to the protein, we are going to place ourselves at the end of the trajectory and using the same Selection Query as before, select all the molecules adsorbed and save them as "ads_end". You can then create a "not_ads" group by excluding the "ads_end group and the protein. You can then evaluate.   

* To define a subset of molecules not adsorbed to the protein, we are going to place ourselves at the end of the trajectory and using the same Selection Query as before, select all the molecules adsorbed and save them as "ads_end". You can then create a "not_ads" group by excluding the "ads_end" group and the protein. You can then evaluate.
* To check that all the molecules in the not_ads subset are not adsorbed during the full trajectory. You can define a new representation using the "not_ads" filter and coloring the molecules in green for instance (*Uniform Color*), You need to increase slightly the vdw radius of the representation. By playing the trajectory, you can make sure than all the green molecules are never adsorbed during the trajectory. 
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/87d970c1-9bcf-4fe7-a5f2-1252597e6a58" width="900">
</p>
</details>

### Calculating dihedral angles 
* For the full trajectory 
Zoom in on a PFT molecules and select (<kbd>Shift</kbd> + left click) the fours atoms 22, 20, 1, 2. Then right click on the selection and then click on Script. Choose then to calculate the dihedral angle for resname("PFT"). dih1 will appear in your script editor.

<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/20a69124-7293-4ab2-b11e-410854ea638a" width="900">
</p>
</details>
Repeat for the three remaining dihedral angles between the thiophenes of the molecules. and then evaluate.
Take some time to look at the distributions of dihedral angles.

<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/867fa6dd-f297-4038-b77e-9a4934dc399a" width="900">
</p>
</details>
 
* We can then repeat the operation but instead calculating the distributions only for the molecule adsorbed during the trajectory.
For that we can just define a new parameters dih(i)-ads by applying the calculation of the dihedral only to the "ads" subset. Once done, you can then evaluate.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/376ab939-23e8-41e1-8476-73d752716390" width="900">
</p>
</details>

* We can repeat the same operation for the non adsorbed molecules.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/26bb0ecf-5e32-4949-ab63-0d7180b9aede" width="900">
</p>
</details>

* To get a better insight of the conformational change happening upon adsorption, we can group the dihedral angles based on the symmetry of the molecules and focus only on the two dihedral angles at the center of the molecules. We can then define a new parameters for the center dihedral as the union of dih2 and dih3. We can do that for the adsorbed and not adsorbed subset. Then evaluate.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/59ff784b-6846-4dbc-83e6-3bb1edbba987" width="900">
</p>
</details>
Note that the non adsorbed molecules are more present in the cis conformation than in the trans one. However for the molecule adsorbed, the trans conformation is preferred. The probes are actually getting more linear to fit into a pocket along the fibrils.

### Planarity calculation
* We can define a planarity parameters base on the successive dihedral angles of the oligomers. We will use the definition proposed in [this](https://pubs.acs.org/doi/10.1021/jp506797j) article:

$$\mathrm{P} = \sum_{i}^{} \dfrac{||\theta_{i}|-90|}{90}$$

where $\theta_{i}$ is the dihedral angle formed between two adjacent rings, defined between −180 and 180. For each bond
between two aromatic rings, a value between 0 and 1 is added where 0 indicates that the two rings are completely out of plane
with each other and 1 indicates that the are completely planar.

* We can write that formula in the VIAMD script as:
```
p = (abs(abs(dih1)-(PI/2)))/(PI/2)
      + (abs(abs(dih2)-(PI/2)))/(PI/2)
      + (abs(abs(dih3)-(PI/2)))/(PI/2)
      + (abs(abs(dih4)-(PI/2)))/(PI/2);
```
* Calculate the planarity parameter for the two subset of molecules (adsorbed and not adsorbed). 
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/8bdb7268-71ea-4aca-8d2a-87295277e34d" width="900">
</p>
</details>

* By hovering on the distribution you can see that the peak for the planarity is higher for the adsorbed molecules. Together with the change observed for the dihedral angles, we can conclude that when adsorbed on the fibrils, the molecules are getting more linear and but also more planar than the one not adsorbing.

## Spatial distribution function
* Calculate the spatial distribution function of the PFT molecules around the repeating unit of the fibrils in a box of 40 Å (the `sdf` line of the workspace below) and evaluate.
* Open the [Density volume](Density-volume) window. Add the volume from its **Properties** menu, or drag it from the [Attributes](Attributes) window (the row with the cube icon). It appears as a chip under the menu bar, drawn as one isosurface.
* Right click the chip to change the isovalue and the colour, switch to direct volume rendering, clip the volume, or superimpose the reference structures. **Duplicate** the layer to show the same volume with another style.

<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/e2e3f696-b1a1-459b-b6ae-661a8f020ef2" width="900">
</p>
</details>

## Shape space 
* Write a shape space property for the adsorbed group in the script, `s_ads = shapespace(ads);`, and evaluate. You can also select the molecules in the 3D view and use the **Create Property** row of the [Shape space](Shape-space) window.
* Add `s_ads` to the window from its **Properties** menu. You can see the shape space distribution for the 12 molecules in the group. Hover a legend entry to highlight its molecule in the 3D view, and click it to hide or show that molecule. Identify the five molecules that have the narrowest distribution, with a cluster of points close to linear. Using those tools, build a subgroup for those five molecules and call it `super_ads`.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/6369c34d-9c30-4a8e-8d69-0173cd2192c2" width="900">
</p>
</details> 
* Calculate the dihedral angle and group the central dihedral angles for this super_ads subgroup. Calculate also the planarity parameter for this subgroup. Evaluate and look at the distribution in comparison with the ads group on not ads group. See how those molecules are only in trans conformation and are more planar than the one in the two other groups.
<details>
<summary>Reveal to show how your system should look like</summary>
<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/57e083af-1542-42bb-85a1-1f6eeedee9fa" width="900">
</p>
</details> 

## Workspace 
You can save your workspace so you do not have to type all those formulas again!
<details>
<summary>You find below a via file with a very detailed script with all the calculations performed in the present tutorial:</summary>
<pre>

[Files]
MoleculeFile=amyloid-pftaa.gro
TrajectoryFile=amyloid-pftaa.xtc
CoarseGrained=0
Deperiodize=1

[Animation]
Frame=0
Fps=10
Interpolation=2

[RenderSettings]
SsaoEnabled=1
SsaoIntensity=6
SsaoRadius=6
SsaoBias=0.1
DofEnabled=0
DofFocusScale=0

[Camera]
Position=86.7656,185.953,446.726
Rotation=-0.184682,-0.655272,-0.730368,-0.0554329
Distance=41.8259
Mode=0

[Representation]
Name=rep
Filter=protein
Enabled=1
Type=3
ColorMapping=8
StaticColor=1,1,1,1
Param=1,1,1,1
DynamicEval=0

[Representation]
Name=rep
Filter=resname("PFT")
Enabled=1
Type=0
ColorMapping=1
StaticColor=1,1,1,1
Param=1,1,1,1
DynamicEval=0

[ShapeSpace]
Filter=all
MarkerSize=1.4

[Script]
Text="""#This script is an example of how the VIAMD language can be used to derive parameters
#for the analysis of a trajectory. The data set used is available here
#('Datasets#dataset-3').
#This data set is composed of probes in interaction with the AB amyloid fibrils


#Count number of molecules in function of time adsorbed
nb = count(residue(resname("PFT") and within(2.0,protein)));

#By placing yourself at the first step of the simulation and using the Selection Query: 
#residue(resname("PFT") and within(2.0,protein)) and Apply, you can save your selection as ads 
#by right clicking one of the highlighted molecules.;
ads = residue({10629,10633,10635,10637,10653,10659,10661,10665,10678:10679,10684,10686});

#You can then define a representation using the "ads" filter. After evaluation of your script.
#Check that all the molecules stay adsorbed during the full trajectory.


#In the same way, by going at the last frame you can save your selection as abs_end 
#by right clicking one of the highlitghted molecules.;
ads_end = residue({10628:10629,10633,10635:10638,10643,10647,10650,10653:10654,10656,10659,10661,10663:10665,10669:10671,10678:10679,10682,10684,10686});

#This is to select all the molecules not adsorbed at the end
not_ads = residue(not ads_end and not protein);

#You can then define a representation using the "not_ads" filter. After evaluation of your script.
#Check that the molecules are never adsorbed during the full trajectory.


#Calculation of the dihedral angles for the molecules adsorbed from the beginning
dih1_ads = dihedral(22, 20, 1, 2) in ads;
dih2_ads = dihedral(2, 3, 6, 10) in ads;
dih3_ads = dihedral(29, 27, 9, 10) in ads;
dih4_ads = dihedral(35, 33, 31 , 29) in ads;

#Merging the values for the cental dihedral angles of the molecules adsorbed
dih_center_ads={dih2_ads,dih3_ads};

#Calculation of the planarity parameters for the molecules adsorbed from the beginning.
#This parameter was defined in the following paper ("J. Phys. Chem. A 118 (2014), 9820") 

p_ads = (abs(abs(dih1_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih2_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih3_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih4_ads)-(PI/2)))/(PI/2);
      

#Calculation of the dihedral angles for the molecules never adsorbed
dih1_not_ads = dihedral(22, 20, 1, 2) in not_ads;
dih2_not_ads = dihedral(2, 3, 6, 10) in not_ads;
dih3_not_ads = dihedral(29, 27, 9, 10) in not_ads;
dih4_not_ads = dihedral(35, 33, 31 , 29) in not_ads;

#Merging the values for the cental dihedral angles of the molecules never adsorbed
dih_center_not_ads={dih2_not_ads,dih3_not_ads};

#Calculation of the planarity parameters for the molecules never adsorbed
#This parameter was defined in the following paper ("J. Phys. Chem. A 118 (2014), 9820") 

p_not_ads = (abs(abs(dih1_not_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih2_not_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih3_not_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih4_not_ads)-(PI/2)))/(PI/2);
      

#Spatial distribution function of PFTAA molecules around the amyloid
amyloid = chain(:);
pft = resname("PFT");
v= sdf(amyloid,pft,50.0);

#By using the Shape Space window, filter to display only the ads subgroup.
#You can see the shape space distribution for the 12 molecules in the group.
#By hovering on the caption, identify the five molecules that have the most
#narrow distribution with a cluster of point close to linear.
#You can activate and deactivate the plot for a specific residue by clicking on the caption. 
#By hovering over the caption, the molecule gets highlighted in the 3D view.
#Using those tools and by hovering build a subgroup for those five molecules and call it super_ads. 

super_ads = {residue(10633),residue(10637),residue(10665),residue(10678),residue(10679)};

#Calculate the dihedral angle and group the central dihedral angles for this super_ads subgroup.

dih1_super_ads = dihedral(22, 20, 1, 2) in super_ads;
dih2_super_ads = dihedral(2, 3, 6, 10) in super_ads;
dih3_super_ads = dihedral(29, 27, 9, 10) in super_ads;
dih4_super_ads = dihedral(35, 33, 31 , 29) in super_ads;

dih_center_super_ads={dih2_super_ads,dih3_super_ads};

#Calculate also the planarity parameter for this subgroup.
p_super_ads = (abs(abs(dih1_super_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih2_super_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih3_super_ads)-(PI/2)))/(PI/2)
      + (abs(abs(dih4_super_ads)-(PI/2)))/(PI/2);
      

"""
</pre>
</details>
