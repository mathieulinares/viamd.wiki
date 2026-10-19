# Periodic images

Periodic images draw the scene again in neighboring unit cells. They help show continuity across a periodic boundary, for example in a membrane, crystal or solvated system.

They are **display copies**, not additional atoms in the loaded system. Showing them does not increase the atom count or extend the trajectory.

## Show neighboring cells

1. Load a system with a periodic unit cell.
2. Open **Visuals > View**.
3. Set **periodic images** along the cell vectors a, b and c.

Each number is how many cells to show in **each direction** along that vector. `0 0 0` shows the original cell only. `1 0 0` adds a cell on each side along a. `1 1 1` adds all 26 surrounding cells.

The control is available when the system has a periodic unit cell. Cell vectors, rather than fixed screen directions, determine where the copies appear.

> **Image placeholder:** the same system with periodic images 0 0 0, 1 0 0 and 1 1 0, with the Visuals > View control visible.

## Choose what repeats

Atom representations, ribbons, cartoons and the Simulation Box can participate. Expand the relevant row in **Representations** and use its **periodic images** checkbox.

For example, repeat the membrane and solvent while leaving a highlighted ligand in the central cell only. Show the **box** representation and enable its periodic images to display the neighboring cell outlines too.

The global counts and each representation's participation are saved in the workspace. More visible cells mean more drawing work; start with copies only along the directions you need.

## Images are not coordinate operations

| Feature | What it does |
|---|---|
| **Periodic images** | repeats the drawing in neighboring cells |
| **Operations > Wrap into Box** | moves displayed coordinates into the primary cell; molecules can be split at its boundary |
| **Operations > Make Whole** | joins molecular pieces split across a boundary |
| **Operations > Center Target** | recenters the coordinates on a chosen target |

You may need **Make Whole** before repeating a system if molecules appear split. These operations change the coordinates VIAMD shows, not the input files. See [Animation](Animation#operations).

Do not confuse periodic images with [periods](Periods-and-markers): periods are named spans of trajectory frames used for analysis.
