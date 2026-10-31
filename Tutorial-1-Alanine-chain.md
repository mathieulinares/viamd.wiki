# Tutorial 1: a chain of alanine

This tutorial uses the example normally loaded when VIAMD starts: a 500-frame trajectory of a single chain of 15 alanine residues. If your build omits the default dataset, download [1ALA-500.pdb](https://raw.githubusercontent.com/mathieulinares/viamd/docu/datasets/1ALA-500.pdb) and open it.

## Prerequisite knowledge
There is no prerequisite knowledge for this tutorial except a curiosity about molecular dynamics.
   
## Navigation 
* Take some time to get familiar with the navigation in the spatial view. Using the left mouse button, you can rotate the 3D model while holding the right mouse button translates the model. A double click on an atom re-centers the view and sets the camera focus to this specific atom while a double click on the empty background will reset the view. 
* Hover around to get information. Over an atom the tooltip gives its name, residue and chain, its element, its role (backbone, for example), its chemistry, its position and its indices. Over a cartoon it describes the residue: the secondary structure, the angles φ and ψ, the number of atoms.
> **Image placeholder:** the current atom tooltip showing residue, part and atom information.

## Animation window
In the animation windows, you can start and pause the animation of your trajectory and use the time slider to navigate through it. Alternatively, in the spatial view, you can use the <kbd>Space</kbd> key to start and stop the animation. 

> **Image placeholder:** the current Animation window and interpolation selector.

* Use the speed slider to tune the speed of the animation. 
* Experiment with **Nearest**, **Linear**, **Cubic Spline** and **B-Spline**. B-Spline smooths the motion but does not pass through every stored configuration; use Nearest to inspect exact frames. See [Animation](Animation#interpolation).
 
## Script editor
* Take some time to read the lines in the script editor and understand the different properties that are being evaluated. Press <kbd>F1</kbd> with the mouse over a name to open the reference for it.
  If the editor is empty, enter `d1 = distance(10,30);` and `a1 = angle(2,1,3) in resname("ALA");` as starting examples.
> **Image placeholder:** the current Script Editor showing its property status marks.

* You can get help through visual feedback by hovering over expressions in the script editor window.
![Hovering over an expression shows its type and unit, and the measured distance in the 3D view](img/Tutorial-1-Alanine-chain/hover-expression.png)

* Click on the evaluate button and open the timeline window. To display the evaluated properties, click on *Properties* in the [Timeline](Timeline) window and choose the property or properties you want, or drag them from the [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) into the Timeline. Note that you can increase the number of subplots. To navigate on the timeline, you can zoom in and out with the scroll button of your mouse. Once zoomed in, you can drag and navigate your timeline by left clicking and dragging. While pressing the <kbd>Ctrl</kbd> key and left mouse button, you will jump to this specific point of the trajectory. Double click to reset the view. By hovering on the time line you get a visual feedback of the calculated property in the 3D view.

> **Image placeholder:** the current Timeline with two subplots and a period lane.


* Open the distribution window. The functioning is very similar to the Timeline window as you can drag and drop properties in the window. You can plot several distributions on the same plot and/or use different subplots. You can also zoom in and out with the scroll button of your mouse and navigate with a left click and drag. Double click to reset the view. The distribution is also linked to the timeline and by hovering you get visual feedback in the timeline and in the 3D view.

> **Image placeholder:** the current Distributions window with two subplots.

## Calculate new properties
* An easy way to calculate new properties is to type in a new formula and evaluate it. To evaluate the distance between the extremity of the chain (`end_to_end`), we can type in the following formula in the script editor. You can find a list of functions available on the [language](Language-reference) page. 
```
end_to_end = distance(1,151);
```
* Another way is by [selecting atom(s)](Selection) in the spatial view by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, hold <kbd>Shift</kbd> while right clicking. A right click on the selection opens the context menu. Open the context menu and select *Script*:
  * when two atoms are selected, VIAMD is going to propose you to calculate a distance or save a selection
  * when three atoms are selected, VIAMD is going to propose you to calculate an angle or save a selection
  * when four atoms are selected, VIAMD is going to propose you to calculate a dihedral angle or save a selection
  * when more than four atoms are selected, VIAMD is going to propose you to save it as a selection.

* Select two atoms at the extremity of the chain (atom 1 and 151) and use the context menu to add the distance expression to the script editor. Rename this new variable `end_to_end`. Then, evaluate it. 

## Compare trajectory periods
* In the Timeline, <kbd>Shift</kbd> + drag over frames 150 to 300 and name the resulting period. Add an evaluated property to [Distributions](Distributions), right-click its legend entry and select both **All frames** and the named period under **Periods**.
* Move or resize the period and compare its distribution with the full trajectory. For a window that moves with playback, right-click the period and choose **Follows the current frame**. See [Periods and markers](Periods-and-markers).

> **Image placeholder:** the Timeline with a named period over frames 150 to 300 and its distribution compared with All frames.


## Representations 
By using the menu *Windows* -> *Representations*, you open the representation window where you can create, remove, show, hide, clone and edit different representations for your system: A representation is comprised of a text-based filter using VIAMD [language](Language-reference), which evaluates into an atom visibility mask, a visualization type, and a color scheme.
* Try to modify the current representation and experiment with the type and color. Settle for *Cartoon* as the type and *Secondary structure* as coloring to visualize the change between *beta-sheet* (blue) and *alpha-helix* (grey).
* Create a new representation. By default a newly created representation has no filter (all), you can try to apply a filter and get familiar with the VIAMD language. Here a few examples of filter that can be used:
```
residue(1:5)
atom(6:90)
resname("ALA")
```
* Here is an example of several representations using filtering:
> **Image placeholder:** three current representation rows with different residue filters.

## Coloring by an attribute

A `.tpr` file (a GROMACS run input) carries the charge of every atom, and VIAMD publishes it as the attribute `atom/charge`. You can use it to color a representation, for any structure that comes from a `.tpr` file. The example is a peptide (the hMff tail anchor) in a micelle of SDS, [Example workspaces](Example-workspaces#structure-files-with-a-force-field-tpr) has the file and its credit.

* Open the `.tpr` file (**File > Open File...**). The charge is in the [Attributes](Attributes) window, as `atom/charge`.
* In the [Representations](Representations) window, set **coloring** to *Attribute*. The **attribute** is `charge`. The color scale is *RdBu*: negative charges are red, positive ones blue.
* Tick **legend** to see the scale in the view, and untick **auto range** to set the range by hand.

> **Image placeholder:** the current representation Color section and a structure colored by atom charge.

See [File formats](File-formats#gromacs-run-input-tpr) and [Representations](Representations#coloring-by-an-attribute).

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/227518757-590d3bfa-ee6b-42eb-b371-25743da1b208.png"  width="150" alt="This is the VIAMD logo" >
</p>
