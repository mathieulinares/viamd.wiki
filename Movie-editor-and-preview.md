# The editor and the preview

> **Branch preview:** requires the separate [`video` branch](Movie-maker); Movie Maker is not in the `docu` baseline.

**Movie maker:** [Overview](Movie-maker) · [Editor and preview](Movie-editor-and-preview) · [Output and timing](Movie-output-and-timing) · [Camera and keyframes](Movie-camera-and-keyframes) · [Looks and representations](Movie-looks-and-representations) · [Overlays](Movie-overlays) · [Timeline](Movie-timeline)

Open it with **Windows > Movie**. One window holds everything:

- **Left, the timeline:** lanes on a shared time axis for the trajectory frame, camera, lens (field of view and distance), looks, representations and overlays.
- **Right, the controls:** tabs **Output**, **Timing**, **Camera**, **Looks**, **Representations** and **Overlays**.
- Drag the divider to resize the panels. Each scrolls on its own. The **Timeline** and **Controls** boxes hide either one (one always stays).
- **Top:** playback (**Play Preview**, **Play from start**, **Repeat**) and the preview-time scrubber.
- **Right, above the tabs:** **Undo** and **Redo** (<kbd>Ctrl</kbd>+<kbd>Z</kbd>, <kbd>Ctrl</kbd>+<kbd>Y</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd>) cover everything on the movie: camera keys, look and representation keys, overlays, the length and the trajectory timing. Below them the **Keyframes** section: **Add Keyframe**, **with trajectory frame**, **Key on Selection**. While recording, **Stop Recording**, **Pause** and the progress are shown there too.
- **Start Recording** is at the bottom of the **Output** tab, with a summary of frames, seconds and pixel size.

## Scene view, Movie preview and Preview

The large button at the top right (or <kbd>Tab</kbd>; hold <kbd>Tab</kbd> to peek at the other one) switches the viewport between two views. Neither changes the keys, the playback or the recording, and the switch is disabled while recording.

| | **Scene view** | **Movie preview** |
|---|---|---|
| Camera | Your own editor camera | The movie camera |
| Shows | The recording frame (outside dimmed), the camera path and key handles | The recording frame (outside dimmed), the overlays, and the path only if **Show path** is ticked in this mode |
| Scrubbing and playing | The green movie camera moves along the path; the trajectory plays; your view stays | The viewport is the movie camera, following the keys: a camera turning around the system looks like the system turning |

Each mode remembers its own view. The first time you enter Scene view it frames the whole camera path, seen from where you were looking; **Fit path** does that again. Both frame it, close and centred, in the frame. Both modes show the same recording frame, the same size and in the same place (in the part of the viewport the Movie window leaves free, beside, above or below it), with what is outside dimmed: what is in the frame is what a key added from the view records, so keys are aimed the same way in both modes. The view turns around the middle of the frame, and in Scene view the mouse wheel zooms towards the point under the mouse. **Add Keyframe** (K) adds a key at the preview time with what the frame shows, in both modes; **Update position** in the key table works in both too. To add a key where the path already has the camera, without changing the path's shape, right click **Add Keyframe** > **Add a key on the path**, or double click the Camera lane at that time.

Next to the Timeline and Controls boxes: **Fit path** (Scene view only), **Show path** and **Live picture** (Scene view only). **Show path** has a setting of its own in each mode: in Scene view it draws the path, in Movie preview it adds the path over the movie camera's view.

In Movie preview the frame is placed in the part of the viewport the Movie window leaves free, so the window never hides the picture, with the movie camera's view centred in the frame as in the recording (the projection is shifted with the frame; the camera and the keys do not change). Move the window and the frame moves along. When the window floats in the middle, or is moved out of the main window, the frame is centred in the whole viewport.

**Live picture** shows a small live picture of the movie camera, with overlays, in the lower right of the Movie window, so you can drag the path in the viewport and watch the shot at the same time. Right click it for its size (**Small**, **Medium**, **Large**, **Extra large**) or to hide it. The sizes are a part of the Movie window's width, so the picture grows on a large screen, at most about 45 % of the window's height. It costs one extra render when the picture changes (at most about 20 times a second), so switch it off on very large systems. It has no temporal anti-aliasing or sharpening, and no property visualization.

## Preview: watch the movie

The green **Preview** button next to the switch plays the movie in the viewport as it will be recorded, with every window, the menu and the camera path hidden and black outside the frame. It always starts from the beginning of the movie. A bar at the bottom has play/pause, back to the start, the time slider (scrubbing pauses, release resumes), **Repeat** and **Exit preview**. It hides after a moment while the mouse is still and the movie plays; move the mouse to bring it back. <kbd>Space</kbd> plays and pauses, <kbd>Esc</kbd> leaves. Whenever the Movie window is up, <kbd>Space</kbd> plays and pauses the movie (as **Play Preview**), not the trajectory; in a text field it types a space. Opening the Movie window stops the trajectory if it was playing; closing it stops the movie, and <kbd>Space</kbd> plays the trajectory again. Leaving stops the playback and goes back to Scene view if that was shown. It cannot be entered while recording.
