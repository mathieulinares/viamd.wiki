# Rendering

The **Visuals** menu controls the appearance and rendering quality of the 3D view. It uses collapsible sections, with an on/off switch on the header of optional effects.

> **Image placeholder:** the current Visuals menu, showing Display, View, Shading, Ambient Occlusion, Tone Mapping, Depth of Field, Anti-Aliasing and Isosurfaces.

## Display and view

- **Display > vsync** limits the frame rate to the display's refresh rate.
- **Display > resolution** renders the scene at a fraction of the display resolution and upscales it. The row also shows the actual rendering dimensions. Lower values reduce rendering work but soften detail, especially in motion.
- **View > camera** chooses Perspective or Orthographic. The adjacent **reset** button frames the visible structure from the default direction. Perspective also has **field of view**.
- **View > periodic images** draws neighboring cells. See [Periodic images](Periodic-images).

TAA can reconstruct detail over successive frames at a reduced resolution; FXAA or no anti-aliasing upscales each frame independently. Screenshots are rendered at their requested full resolution, not at the reduced interactive render scale.

## Shading

**mode** chooses:

- **Physically Based**: a plastic-like material lit by a directional light and its environment, then tone mapped.
- **Basic**: a simpler shading model, with an **ambient** amount and a **specular** highlight. Tone mapping is not used.

**light** controls the directional light. In physically based mode, **environment** controls illumination from the surroundings. The background color is only a backdrop: it does not light the scene.

**colors** chooses how atom, cartoon and surface colors are interpreted:

- **sRGB** treats them as picked/display colors.
- **Linear** treats channels as reflected-light fractions, generally giving a lighter, paler appearance.

The background is always shown as picked. Color interpretation, lighting and tone mapping all affect the visible color, so changing one can change the appearance without changing a representation's color swatch.

> **Image placeholder:** the same structure with Physically Based and Basic shading, plus the Shading section showing light, environment and colors.

## Ambient occlusion

**Ambient Occlusion** darkens creases and cavities. **Performance** uses point samples; **Quality** uses screen-space slices to resolve creases more reliably. **intensity** controls its strength.

**temporal filter** accumulates the effect across frames to reduce flicker. With physically based shading, occlusion affects the environment's light, not the direct light.

## Tone mapping

For physically based shading, **Tone Mapping** maps lighting into display colors. The **curve** choices are:

| Curve | Effect |
|---|---|
| **ACES** | the default curve; filmic contrast with color shifts and desaturation |
| **Neutral** | Khronos PBR Neutral; mainly compresses highlights while preserving colors |
| **Filmic** | John Hable's Uncharted 2 curve |
| **None** | no compression curve; values brighter than white clip |

**exposure** scales the light, and **gamma** adjusts the display curve. Tone mapping controls are disabled in Basic shading. The default color interpretation is Linear; use sRGB and Neutral when you want lit surfaces to stay closer to their picked colors.

## Depth of field

**Depth of Field** blurs objects away from the focus distance. **blur** is the amount for distant objects as a percentage of the view height.

Double click an atom in the [spatial view](Spatial-view) to focus and frame it.

## Anti-aliasing

**Anti-Aliasing** has one master switch and two modes:

- **TAA** blends successive, slightly shifted views. It gives smoother still detail, but motion can look softer. **history min** controls retained history where the image changes; **history max** controls it where the image is still.
- **FXAA** smooths each frame independently. It has no frame history, but fine edges can crawl or flicker in motion.

TAA also offers **motion blur** and **sharpen**, each with a strength when enabled. There is no separate prefilter switch.

## Isosurfaces

Two independent choices control isosurfaces:

| Setting | Choices |
|---|---|
| **rendering** | **Ray Casting**, or **Mesh** for electronic-structure surfaces |
| **intersection** | **Fast** or **Exact** for ray-cast surfaces |

**Ray Casting** finds surfaces in an evaluated volume every frame. **Fast** samples along the ray and can miss features thinner than about a voxel; **Exact** intersects each cell and avoids those sampling misses at a higher GPU cost.

**Mesh** extracts electronic-structure surfaces as triangles from the field itself. The representation's resolution sets extraction spacing. Surface changes, such as an isovalue, orbital or frame change, trigger extraction; drawing the resulting mesh is cheaper. Transparent meshes refine over successive frames while the scene is still.

Script volumes remain ray cast even when Mesh is selected. The intersection setting therefore still matters for those volumes. See [Color surfaces by a field](Electronic-Structure-Representation#color-surfaces-by-a-field) for field coloring and isolines.

> **Image placeholder:** the Isosurfaces section with rendering and intersection choices, beside an electronic surface with transparent mesh rendering.

## Saved looks and computer preferences

**save as default** stores the current look for new sessions; **reset to default** restores it. The look includes shading, background, tone mapping and depth of field. A loaded workspace keeps its own look.

Display/performance preferences such as VSync, render resolution, ambient occlusion, anti-aliasing and isosurface rendering are kept for the computer rather than being imposed by each workspace. See [Settings](Settings).

## Simulation box

The box is now a **Simulation Box** representation, not a Visuals switch. Show the default hidden **box** row or add a representation of that type. Set its color, edge thickness, axes and periodic participation in [Representations](Representations#simulation-box-and-periodic-images).

## Screenshot

The **Screenshot** menu saves `.jpg`, `.png` or `.bmp`. **Hide GUI** captures the view alone at **Window**, **Full HD**, **Quad HD**, **4K**, **8K** or **Custom** resolution.

With TAA, a screenshot gathers shifted samples; with anti-aliasing off, it uses a single sample.

![The Screenshot menu](img/Rendering/screenshot-menu.png)
