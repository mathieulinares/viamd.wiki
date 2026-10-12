# Script editor

The scripting editor, can be seen as a workspace where the user can write expressions and assign them to identifiers. These identifiers are then exposed throughout the application where they can be visualized.

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226834924-ab2a138f-1cbd-4aff-b914-800509a8464f.png" width="600">
</p>

In the example above, d1 is evaluated as the distance between atom 10 and 30. a1 is evaluated as the dihedral angle between atom 1, 2 and 3 of every alanine residue in my system. r is the radial distribution function between C and H in a radius of 10 Å. and v is the spatial distribution function of the hydrogen with respect to the alanine 2 to 8. You can then compute properties by pressing the evaluate button, or <kbd>Shift</kbd> + <kbd>Enter</kbd>. You can comment a line in the script editor with #.

Press <kbd>F1</kbd> with the mouse over a name in the script, or with the text cursor in it, to open the reference for that procedure. The same text is on the [Language reference](Language-reference) page.

## Script Visualization
By hovering over expressions in the script editor window, you can get visual feedback of the expression you are trying to evaluate, the following three examples are given:

<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/225915255-6a288f51-fac3-4dc7-9fef-9ddfc924399e.png" width="600">
<img src="https://user-images.githubusercontent.com/38646069/225916006-311f125a-73f3-42f8-b797-c6abebd5b78d.png" width="600">
<img src="https://user-images.githubusercontent.com/38646069/225915225-aa791fe4-7ad1-433d-aff4-a7b8787ed7c3.png" width="600">
</p>

For more details about the semantic and functions available, please read the [language](Language-reference) page.

## Create properties from spatial view
In the spatial view, you can [select atom(s)](Spatial-view#selection) by using a left click of the mouse in combination with the <kbd>Shift</kbd> key. To unselect, <kbd>Shift</kbd> + right click. By performing a right clicking on the selection and then Script :
  * when two atoms are selected, VIAMD is going to propose you to calculate a distance or save a selection
  * when three atoms are selected, VIAMD is going to propose you to calculate an angle or save a selection
  * when four atoms are selected, VIAMD is going to propose you to calculate a dihedral angle or save a selection
  * when more than four atoms are selected, VIAMD is going to propose you to save it as a selection.

VIAMD is going to propose you several ways to calculate your property or store your selection as can be seen in the example below.
<p align="center">
<img src="https://user-images.githubusercontent.com/38646069/226841979-7b7b1dad-2bc7-4de4-bcea-16901b84e8ee.png" width="600">
</p>
Note that if the three following lines will output the same results ([dynamic] float[1] rad)

```
ang1 = angle(43, 45, 47);
ang1 = angle(1, 3, 5) in residue(5);
ang1 = angle(1, 3, 5) in resid(1);
```

The following expression will evaluate the angle for each of the 15 alanine residue of my system and the output will be of the form ([dynamic] float[15] rad)

```
ang1 = angle(1, 3, 5) in resname("ALA");
```

## See what exists

The [Attributes](Attributes) window (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd>) lists every attribute VIAMD holds: the results of the script as `script/<name>`, the columns of the system and the files you loaded. Drag a property from it into the Timeline or the Distributions.
