# Movie maker

> **Branch preview:** Movie Maker is on the fork's [`video` branch](https://github.com/mathieulinares/viamd/tree/video), not in the `docu` baseline. These pages require a build with that branch's feature; screenshots are to be retaken in the relevant layout.

VIAMD records a movie of a trajectory. You choose how long it is, place camera keyframes, key look settings (exposure, background and so on) and the properties of representations (show or hide one, change its size or color), and add overlays (text, a time stamp, a scale bar, a time bar, images, plots of trajectory properties, the visualization of a script property, the VIAMD logo). The result is an MP4 (H.264 or H.265) or WebM file encoded by ffmpeg, or a numbered PNG sequence.

## Quick start

1. Load a trajectory and open **Windows > Movie**.
2. **Output:** click **Select Output Folder...** and pick a format.
3. **Movie length (s)** (Output or Timing): 60 s for a new movie; type another and press Enter. At first the trajectory fills the movie.
4. Set the preview time to 0, set up the view, press <kbd>K</kbd> (**Add Keyframe**).
5. Move the preview time, set up another view, press <kbd>K</kbd> again. Repeat.
6. Press **Play Preview** (or **Play from start**). Switch to **Movie preview** to see the frame and overlays, or press the green **Preview** to watch it without the windows.
7. **Start Recording** (bottom of **Output**). <kbd>Esc</kbd> or **Stop Recording** stops early.

When the recording ends, your own view, the animation playback and the screenshot settings are restored.

## Where to read more

| Page | Contents |
|---|---|
| [Editor and preview](Movie-editor-and-preview) | the Movie window, Scene view, Movie preview, the green Preview |
| [Output and timing](Movie-output-and-timing) | formats, resolution, quality, movie length, trajectory speed |
| [Camera and keyframes](Movie-camera-and-keyframes) | keyframes, look at and focus on, paths, depth of field |
| [Looks and representations](Movie-looks-and-representations) | keying looks and representations, the overview lane |
| [Overlays](Movie-overlays) | text, time stamp, scale bar, logo, image, time bar, property, timeline and distribution |
| [Timeline](Movie-timeline) | lanes, picking and moving, zoom |

## Saving

The movie (length, trajectory timing, camera keys with their names, look-at and focus, look and representation keys, overlays with bin counts and markers with subplot targets, path options and timeline layout) is saved in the workspace (`.via`) under `[Movie]`, with the subplot names the overlays use. Workspaces from earlier versions load and are converted. Whether Scene view or Movie preview is shown, and which editor panels are visible, are not saved.

## Example workspaces

[`examples/aspirin_phospholipase_movie.via`](Example-workspaces) is an 80 s movie of aspirin in phospholipase, with the trajectory played backward. It has camera keys (the first look at the aspirin), keyed depth-of-field blur, representation keys, two markers ("Pocket shown", "Aspirin enters the pocket"), a logo, title, time stamp, scale bar, a time bar with a grey plate, four timeline subplots that come in at different times, a 128-bin distribution with a title, and three property visualization overlays. It opens at the saved preview time (about 55.45 s): set the scrubber to 0 and play.

[`examples/aspirin_binding_movie.via`](Example-workspaces) is a 60 s movie of the same data, built to show what the tools can do together. The trajectory is played in reverse, so aspirin approaches and docks. It is in five chapters:

1. **The approach** (4 to 16 s): the trajectory plays fast, the camera glides in, the waters around aspirin come in.
2. **First contact** (16 to 24 s): a **dolly zoom** at touchdown. Over 7 s the camera backs away from 14 to 80 A while the field of view narrows from 76 to 16 degrees, so aspirin keeps its size and the protein behind it seems to rise. The cartoon hands over to a spacefill surface that loses its color behind aspirin.
3. **Bullet time** (25 to 30.5 s): the trajectory is frozen at the frame with the strongest protein-aspirin Coulomb attraction (frame 288) while the camera goes once around aspirin (a spin of one turn, slightly tilted, with a tinted background and shallow depth of field). The surface changes to licorice, then the pocket residues grow in.
4. **Into the pocket** (31 to 44 s): the cartoon returns and the camera tracks aspirin down into the pocket.
5. **The calcium handshake** (47 to 57 s): in slow motion the carboxylate meets the Ca2+ ion, which swells at the strongest attraction; the waters leave and aspirin changes to spheres. The camera then pulls back for the end title.

The plots are the short-range Lennard-Jones and Coulomb terms from the `.edr` between aspirin and the protein, the Ca2+ ion and the water, and the geometry (distances to the pocket and to the ion, the number of waters around aspirin, the torsion of the carboxylate), each coming in at the time it matters, with four markers. The energies are read from the `.edr` with `attr("edr/...")` in the workspace's script.

The reasoning behind its choices (the physics of the energy terms, the placement of aspirin and of the camera, the dolly zoom, the bullet time, the representation hand-overs) is written up in [`aspirin_binding_movie_article.md`](https://github.com/mathieulinares/viamd/blob/video/docs/aspirin_binding_movie_article.md).

Both refer to `aspirin-phospholipase.gro`, `.xtc` and `.edr` in their own folder, which are not in the repository. Put your copies next to the workspace and use **File > Open Workspace**.

## Tips

- Plan the length first, then place keys. If the pace is wrong, change **Movie length**: everything stays in proportion.
- For a fly-over before the dynamics, drag the blue **Start** line right.
- To slow an event, pin frames on two keys around it and move them further apart.
- If a loop or spin tilts the camera, tick **Keep upright** (use **From view** if up is not +Y).
- **Smooth** keys never stop the camera; use **Ease in/out** or **Hold** where it should rest.
- PNG sequences are safest for very long or large movies; encode them afterwards with **Copy ffmpeg command**.
- Check motion at **Scale** 25 % with few **Samples per frame**, then render at full size. To fix one part, use **Render only a range** with a PNG sequence and replace the files.
- Name representations after their selection (`protein-cartoon`, `protein-cpk`) so the overview keeps them together.

## Known limits

- The older global **Follow target** depth-of-field mode can no longer be set: it is kept only for workspaces that have one. Use a key's **Focus on** instead.
- A timeline or distribution overlay draws at most six series per subplot and the first member of a population, and a timeline overlay has one axis kind for all its subplots.
- Solid representations cannot fade; they grow in and shrink away.
- The Representations window is locked while recording.
- With **Keep upright**, a spin around a horizontal axis flips over at the top and bottom (the camera cannot stay level looking along the up axis). Roll eases as a number, so 170 to -170 degrees turns the long way round.
