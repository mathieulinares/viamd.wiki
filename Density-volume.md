# Density volume

The Density volume window shows the spatial distribution functions (SDF) that the [script](Script-editor) evaluates, such as `sdf(...)`, as a volume around a reference structure. Open it with **Windows > Density Volume**.

![The Density volume window with three layers](img/Density-volume/densityvolume.png)

> The layers as chips, **Layers** and **View** menus, and several volumes at once need the VIAMD version with the unified series model, not yet released.

## Layers

Each volume you show is a **layer**, drawn by the window as a **chip** under the menu bar.

- **Add** a volume from the **Properties** menu, or drag it from there or from a cube-marked row of the [Attributes](Attributes) window onto the 3D canvas.
- **Show or hide**: click the chip.
- **Edit**: right click the chip for its style, **Duplicate** or **Remove**. The same volume can be shown twice with different styles.
- **Remove** by dragging the chip out of the window.

Up to six volumes share one camera. The **Layers** menu holds the same settings for every layer, **View** the settings of the window, and **Export** opens [Import and export](Import-and-export) on the active layer to save it as a `.cube` file. A new layer is drawn as one isosurface in a colour of its own, so that several are told apart at once. Direct volume rendering stays available, but several of them are hard to read.

![The editor of a layer](img/Density-volume/layer-editor.png)

The editor of a layer has **Remove**, **Duplicate** and **Visible**, then three sections:

- **Volume**: *Isosurfaces* (a list of isovalues, each with its colour, and **Add** and **Clear**), *Direct Volume Rendering*, or *Off*.
- **Clip planes**: a range along x, y and z.
- **Show**: the *Bounding Box* and its colour, and the *Reference Structure* with *Show Superimposed Structures* and its type and colour.

## Rendering

- **Isosurfaces:** set the isovalue, its colour and its opacity. Several isovalues can be shown.
- **Direct volume rendering (DVR):** scale the density and the opacity for a colour scale. Viridis or Plasma are good choices. DVR and isosurfaces can be combined.
- **Clip planes** cut the volume along the three axes. This is useful when the distribution lies along one of them.
- The **bounding box** has its own colour.
- **Reference structures:** show the frame of reference only, or superimpose all similar structures; choose their type and colour.
- **Legend and colormap:** opaque, transparent or split, with or without a checkerboard.

Layers are sorted by depth along each ray, so the order of the chips does not matter. With several layers the isosurfaces are found by sampling the volume in half-voxel steps, which can miss features smaller than a voxel; the window says so. To see an exact isosurface of one volume, hide the other layers. Isosurfaces that coincide have no front or back, so give them different isovalues.

## Moving the camera

You zoom and translate the structure the same way as in the spatial view. The first volume you add fits the camera and later ones keep it.

## The workspace

Layers are saved in the [workspace](Load-data-and-workspaces) with their style, visibility and order. Workspaces that hold a single density from an earlier version open unchanged. The coordinate system widget is a setting of the window.

## Try it

Open the [showcase workspace](Example-workspaces): the `sdf` lines of its script give two volumes, shown as two layers. The [Tutorial 3](Tutorial-3-Amyloid-probes) also uses this window.
