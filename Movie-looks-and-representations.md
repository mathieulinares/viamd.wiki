# Looks and representations

> **Branch preview:** requires the separate [`video` branch](Movie-maker); Movie Maker is not in the `docu` baseline.

**Movie maker:** [Overview](Movie-maker) · [Editor and preview](Movie-editor-and-preview) · [Output and timing](Movie-output-and-timing) · [Camera and keyframes](Movie-camera-and-keyframes) · [Looks and representations](Movie-looks-and-representations) · [Overlays](Movie-overlays) · [Timeline](Movie-timeline)

## Looks

<!-- TODO screenshot: capture the Movie Editor Looks tab with the look-parameter list, a Depth of field blur key, and the corresponding look lane visible. -->

Background color and intensity, ambient occlusion, exposure, depth-of-field blur, near and far clipping planes and focus distance can change during the movie.

After the upstream renderer update, occlusion radius is no longer adjustable. Old occlusion-radius and depth-of-field-blur keys are retained in workspaces but inactive, with a message when loaded: their old units cannot be converted reliably. Re-key **Depth of field blur** using the new aperture units. Other parameter IDs are unchanged.

1. Pick the parameter in the list.
2. Set it up in **Visuals** at some preview time.
3. **Key Now**.

The table lists keys with time, value, ease and **Remove**. With **Animate parameters** on, keys are followed when scrubbing, previewing and recording; afterwards the values go back to what they were.

## Representations

### Keying a property

Pick a representation and a property, set it up in the **Representations** window as it should be at the preview time, and **Key Now**.

- **Visible:** shown or hidden. Solid representations cannot fade, so they grow in or shrink away instead: at a key they start going to the new state over **Transition (s)** (default 2, set above the table; 0 is instant), their sizes scaled during that time and hidden at zero. Key it once to appear and once to go. Keys closer than the transition turn around from where it was. Electronic-structure and dipole representations cannot be scaled: they are shown fully until the transition ends and then vanish.
- **Scales** (**Radius scale**, **Ball scale**, **Bond scale**, **Width**, **Coil**, ... whatever the type has), **Tint scale** and **Saturation** move smoothly with the usual **Ease**.
- **Base color** (visible where color mapping is Uniform) and **Tint color** (visible where **Tint scale** > 0), edited in the table; in the lane their keys are squares in their color.

A key belongs to a representation by an id that survives moving, duplicating or removing representations and is saved in the workspace; removing a representation removes its keys. **Animate parameters** switches these on with the look keys. Tint and saturation recolor the atoms every frame, which is slow for very large systems; scales and visibility are cheap.

### The overview lane

The **Representations** lane (the representation overview) has one band per system (protein, ligand, water, ...). A colored block is a stretch where one representation is shown; colors identify types. A block that starts where another ends stays on the same line and the two cross-fade; only representations shown at the same time stack. **Layout... > Lines** sets how a system is drawn: **Compact** (default), one line per system with overlapping blocks sharing its height; **Stacked**, another full line only where blocks overlap; **Separate**, a line for each representation, grouped by system. Stacked and Separate make the lane grow unless **Fit to window** is on. **Block height** (×0.5 to ×2.5) makes the blocks taller or flatter, and the lane with them; it has no effect with **Fit to window**. A representation enabled without keys has a block over the whole movie.

- **Drag** a bar to move it, or an end to change when it starts or stops. Times land on frames with **Snap to frames**; a bar stays between its neighbours.
- **Double click** empty space in a system row to add one of its existing representations (a tenth of the movie long, up to that representation's next block); it may overlap others.
- **Right click** a block: switch that interval to another existing representation of the system, or **Remove block**. Switching keeps other systems and property keys; overlapping target blocks merge. Removing the last block leaves the representation hidden.
- Clicking a block selects its representation (and **Visible**) for the **Representation lane**.

**Systems.** Representations named alike up to the first hyphen share a row: `protein-cartoon`, `protein-cpk`, `protein-vdw` belong to `protein`. A plain `protein` joins the same row (its block is labelled with the type). Other names without a hyphen get a row of their own. Rename in the Representations window to group. Switching a block chooses an existing representation; it does not make a new selection.

**Swap.** **Swap with the next of its group** hands over at the preview time from the selected representation to the next one of its group with the transition, e.g. `protein-cartoon` shrinks away while `protein-cpk` grows in. A representation without keys is taken to have been shown (the one that goes) or hidden (the one that comes) until then.
