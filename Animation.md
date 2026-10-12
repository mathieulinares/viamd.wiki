# Animation

In the animation windows, you can start and pause the animation of your trajectory and use the time slider to navigate through it. Alternatively, in the spatial view, you can use the <kbd>Space</kbd> key to start and stop the animation, and <kbd>←</kbd> and <kbd>→</kbd> to step one frame (with <kbd>Ctrl</kbd>, ten frames). The speed slider can be used to tune the speed of the animation. Three sort of interpolation methods are provided: nearest, linear and cubic.

<p align="center">
<img src="https://github.com/scanberg/viamd/assets/38646069/5db30452-36e9-41ea-9ba1-9aa154be476d" width="600" alt="">
</p>


## Operations
The **Operations** menu changes the coordinates VIAMD shows, without touching your files. Each operation has a button that applies it to the current frame, and a box next to it that applies it to every frame:

| Operation | What it does |
|---|---|
| **Center Target** | moves the target to the middle of the box. See [Centering the trajectory](Spatial-view#centering-the-trajectory) |
| **Wrap into Box** | moves every atom that is outside the periodic box back in through the opposite side (periodic boundary conditions). Molecules across the boundary are split |
| **Make Whole** | joins molecules that are split across the boundary, so that each one is drawn in one piece (unwrap) |
| **Recompute Bonds** | guesses the covalent bonds again from the distances between the atoms, for when bonds form or break, or when the bonds of the file are wrong. For every frame it is slower |

<!-- TODO screenshot: the Operations menu -->
