# Tutorial 1: a chain of alanine

This first tutorial is going to use the preloaded dataset that is automatically loaded when opening VIAMD. It consists of a short trajectory (500 frames) of a single chain consisting of 15 alanine residues.

## Prerequisite knowledge
There is no prerequisite knowledge for this tutorial except a curiosity about molecular dynamics.
   
## Navigation 
* Take some time to get familiar with the navigation in the spatial view. Using the left mouse button, you can rotate the 3D model while holding the right mouse button translates the model. A double click on an atom re-centers the view and sets the camera focus to this specific atom while a double click on the empty background will reset the view. 
* Hover around atoms to get information. The first line indicates the global atom number, residue atom number, atom type, element as well as xyz coordinates. The second line indicates residue name and residue number. And the last line indicates chain name and number. 
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226299440-de3d0427-3713-4bf8-ab4f-f20d1352275a.png"  width="600" alt="">
</p>

## Animation window
In the animation windows, you can start and pause the animation of your trajectory and use the time slider to navigate through it. Alternatively, in the spatial view, you can use the <kbd>Space</kbd> key to start and stop the animation. 

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226300140-1d08ac9e-840e-4c62-a658-e2712cca1d56.png" width="600" alt="">
</p>

* Use the speed slider to tune the speed of the animation. 
* Take some time to experiment with the three interpolation modes provided: *nearest*, *linear*, and *cubic*. 
 
## Script editor
* Take some time to read the lines in the script editor and understand the different properties that are being evaluated. Press <kbd>F1</kbd> with the mouse over a name to open the reference for it.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226834924-ab2a138f-1cbd-4aff-b914-800509a8464f.png" width="600">
</p>

* You can get help through visual feedback by hovering over expressions in the script editor window.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225916006-311f125a-73f3-42f8-b797-c6abebd5b78d.png" width="600">
</p>

* Click on the evaluate button and open the timeline window. To display the evaluated properties, click on *Properties* in the [Timeline](Timeline) window and choose the property or properties you want, or drag them from the [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) into the Timeline. Note that you can increase the number of subplots. To navigate on the timeline, you can zoom in and out with the scroll button of your mouse. Once zoomed in, you can drag and navigate your timeline by left clicking and dragging. While pressing the <kbd>Ctrl</kbd> key and left mouse button, you will jump to this specific point of the trajectory. Double click to reset the view. By hovering on the time line you get a visual feedback of the calculated property in the 3D view.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/db8b01fd-35dc-4f8d-9461-1fd372c6eb9f" width="900">
</p>


* Open the distribution window. The functioning is very similar to the Timeline window as you can drag and drop properties in the window. You can plot several distributions on the same plot and/or use different subplots. You can also zoom in and out with the scroll button of your mouse and navigate with a left click and drag. Double click to reset the view. The distribution is also linked to the timeline and by hovering you get visual feedback in the timeline and in the 3D view.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/ff5a613f-1de0-428a-a402-2cdc250a0b4f" width="400">
</p>

## Calculate new properties
* An easy way to calculate new properties is to type in a new formula and evaluate it. To evaluate the distance between the extremity of the chain (`end_to_end`), we can type in the following formula in the script editor. You can find a list of functions available on the [language](Language-reference) page. 
```
end_to_end = distance(1,151);
```
* Another way is by [selecting atom(s)](Spatial-view#selection) in the spatial view by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, hold <kbd>Shift</kbd> while right clicking. A right click on the selection opens the context menu. Open the context menu and select *Script*:
  * when two atoms are selected, VIAMD is going to propose you to calculate a distance or save a selection
  * when three atoms are selected, VIAMD is going to propose you to calculate an angle or save a selection
  * when four atoms are selected, VIAMD is going to propose you to calculate a dihedral angle or save a selection
  * when more than four atoms are selected, VIAMD is going to propose you to save it as a selection.

* Select two atoms at the extremity of the chain (atom 1 and 151) and use the context menu to add the distance expression to the script editor. Rename this new variable `end_to_end`. Then, evaluate it. 

## Filtering
* Activate the filter in the timeline window and decide the extent of the temporal window. This will add a filtered series (*filt*) for each evaluated parameter in the [Distributions](Distributions) window in addition to the series of the full trajectory (*full*). Play the movie and see how it affects the distribution.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226839778-0e663049-4879-4feb-b977-865746b092cc.png" width="900">
</p>

* Activate the filter in the distribution and let's focus on the distribution of the `end_to_end` distance. By dragging the filter at the left of the window you can filter for short `end_to_end` distances. In the timeline, matching areas are highlighted in gray the moment they fall within the filtered distribution.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226840152-c28bfcbb-d8c8-4297-8cc8-1f10481849c2.png" width="900">
</p>

## Representations 
By using the menu *Windows* -> *Representations*, you open the representation window where you can create/remove, enabled/disabled, clone, and edit different representations for your system: A representation is comprised of a text-based filter using VIAMD [language](Language-reference), which evaluates into an atom visibility mask, a visualization type, and a color scheme.
* Try to modify the current representation and experiment with the type and color. Settle for *Cartoon* as the type and *Secondary structure* as coloring to visualize the change between *beta-sheet* (blue) and *alpha-helice* (grey).
* Create a new representation. By default the new created representation as no filter (all), you can try to apply a filter and get familiar with the VIAMD language. Here a few examples of filter that can be used:
```
residue(1:5)
atom(6:90)
resname("ALA")
```
* Here is an example of several representations using filtering:
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226861292-1d8a70ef-631e-47cf-8f41-19082f9833ee.png" width="900">
</p>

* Let's now get back to a single VDW representation and set *atom color* to *Attribute*. Choose `end_to_end` in the *attribute* list, as well as your favorite color scale. Then click the *auto-update* button. Play back the trajectory. The full molecule is now colored in a function of the `end_to_end` distance.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226854971-7c80cd14-db4b-4c85-80d3-c1bd35ff4f9e.png" width="900">
</p>

* Now change the attribute for `a1`, the individual atoms `1`, `2` and `3` of each alanine are now colored in a function of the angle between each atom 1, 2 and 3.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226854686-1cfdcc5d-dbcd-4ad8-95e5-f4aec0387fde.png" width="900">
</p>

  

#
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/227518757-590d3bfa-ee6b-42eb-b371-25743da1b208.png"  width="150" alt="This is the VIAMD logo" >
</p>

#
