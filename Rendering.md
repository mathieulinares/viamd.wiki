# Rendering

## The Visuals menu

The **Visuals** menu of the menu bar tunes how the 3D view is drawn.

![The Visuals menu](img/Rendering/visuals-menu.png)

**Reset View** at the top of the menu puts the camera back.

### Camera and background

- **Mode** under **Camera**: *Perspective* or *Orthographic*. For perspective you can change the **Field of View**.
- **Background**: the color and its intensity.
- **VSync**: wait for the screen to refresh before drawing the next frame. It is on by default, switch it off to see the true frame rate.

### Anti-aliasing

- **Anti-Aliasing (FXAA)** smooths the edges.
- **Temporal Anti-Aliasing** reuses the previous frames to smooth the edges and details, with **History Min** and **History Max**. Under it you find **Motion Blur** with its strength, and **Sharpen** with its strength.
- **Isosurfaces**: *Fast* samples the volume once per voxel along each ray, and can miss parts of a surface that are thinner than a voxel. *Exact* intersects every cell a ray passes through and misses nothing. See [Density volume](Density-volume).

### Ambient occlusion

**Ambient Occlusion** darkens creases and cavities, where less light reaches. **Mode** is *Performance* (point samples) or *Quality* (screen-space slices, which finds creases and cavities better). **Intensity** sets the strength. **Temporal Filter** accumulates the occlusion over frames: it removes the flicker in crevasses and allows a sharper result.

### Depth of field

**Depth of Field** blurs what is not at the distance of the focus. **Blur Strength** is the blur of distant objects as a percentage of the height of the view. The focus is set by double clicking an atom in the [spatial view](Spatial-view): the camera then looks at it.

### Tone mapping

VIAMD uses an ad-hoc physically based lighting model, with photometric units as floating point numbers. The tone mapper maps them to the display range (0-255). **Exposure** and **Gamma** control the curve.

### Simulation box

**Simulation Box** shows the box in the spatial view. You can set its line color.

## Screenshot

The **Screenshot** menu takes a picture of the 3D view as `.jpg`, `.png` or `.bmp`. **Hide GUI** saves the view alone at a **Resolution** you choose: *Window*, *Full HD*, *Quad HD*, *4K*, *8K* or *Custom*.

![The Screenshot menu](img/Rendering/screenshot-menu.png)

## Settings

The **Settings** menu sets the font size, the units quantities are shown in and whether representations are kept when you load a new topology. See [Settings](Settings).

## In a movie

Most of these settings can change during a [movie](Movie-looks-and-representations).
