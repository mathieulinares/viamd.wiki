# Camera and keyframes

> **Branch preview:** requires the separate [`video` branch](Movie-maker); Movie Maker is not in the `docu` baseline.

**Movie maker:** [Overview](Movie-maker) · [Editor and preview](Movie-editor-and-preview) · [Output and timing](Movie-output-and-timing) · [Camera and keyframes](Movie-camera-and-keyframes) · [Looks and representations](Movie-looks-and-representations) · [Overlays](Movie-overlays) · [Timeline](Movie-timeline)

A keyframe is a camera (eye position, look-at point, distance, field of view) at a time, and it can say what it **looks at** and what is **in focus**, each without touching the rest. Between keys the camera moves smoothly; before the first and after the last it holds still.

In Movie preview, previewing and recording always follow the keys; in Scene view your own camera stays and the green movie camera moves along the path.

## Keyframes section (above the tabs)

- **Add Keyframe** (<kbd>K</kbd>): key of what the frame shows at the preview time. When there is a key at the preview time already, the new one goes **2 s later** and the preview time moves there (refused past the movie end). Right click: **Add a key on the path**. **with trajectory frame** also pins the frame shown now.
- **Key on Selection:** key at the preview time framing the selected atoms, from the current direction, and moves the viewport there. Molecules split by the periodic cell are framed as one.

## Camera tab

- **Add Orbit:** fields for turns, duration and axis (**Camera up**, **World X/Y/Z**) set a key at the preview time and another one *duration* later after the camera has gone round the look-at point. Refused if it would run past the movie end.
- **Seamless loop** and **Close Loop:** make the path cyclic so a repeating movie does not jump. **Close Loop** adds a final key in the first key's pose and turns the loop on.
- **Keep upright** (on for new movies), **Up**, **From view:** the camera stays level with the chosen world axis up on screen, so loops and spins cannot leave it tilted. **From view** picks the axis closest to the view's up. Keys then give only where the camera looks from and at; the tilt is the key's **Roll (deg)** (positive leans left, 0 levels), eased smoothly. A key made from the view (<kbd>K</kbd>, **Add Keyframe**, **Key on Selection**, **Update position**) takes the view's own tilt as its Roll, so it plays back as it was seen; set Roll to 0 to level it. A spin around **Camera up** turns around the up axis. Off, the keys' own tilts are used, as in old workspaces; the **Roll** column then shows each tilt with a **Level** button.
- **Paste Keyframe:** puts in the key copied from the table (see below).

## The keyframe table

<!-- TODO screenshot: capture the Camera tab with a key's Look at picker open, waiting for an atom to be picked in the viewport; show the keyframe table. -->

Columns resize by dragging their borders; the table scrolls sideways when wider than the window.

| Column | Meaning |
|---|---|
| **#** | The key's number. Drag it onto another row to move the key's pose there; times stay. |
| **Name** | A name of up to 23 characters ("intro", "close-up"), shown in the camera lane and saved. |
| **Time (s)** | When. The list re-sorts when you finish editing. |
| **Frame** | Tick to pin a trajectory frame to the key, then drag the number. A frame lower than the previous pin plays backwards. |
| **FOV (deg)** | Field of view. Narrow it to zoom without moving. |
| **Look at** | A button that opens what the key looks at: a **selection typed in the language of the filters**, **the selection**, **Pick an atom in the viewport**, **the point the view is aimed at** (fixed), or **Stop tracking**. Atoms are tracked through the trajectory. The eye keeps its place. See [Look at and focus on](#look-at-and-focus-on). |
| **Focus on** | A button that opens what is sharp from this key on, with its transition and ease. **auto** means the key does not set it. |
| **Actions** | Two icon buttons and a **⋯** menu, each with a tooltip: |
| ↦ **Go to** | Moves the viewport to the key. Clicking a key's orange marker in the **Timelines** window does the same. |
| 📷 **Update position** | Moves the key's eye to the viewport camera, still looking at the same point; also takes the FOV and, if pinned, the frame. |
| ⋯ **Duplicate** | Copies the key to one second later. |
| ⋯ **Copy** | Remembers the key. **Paste Keyframe** puts it in at the preview time, replacing one that is there. <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd> do the same for the key at the preview time. |
| ⋯ **Remove** | Deletes the key. |
| **Ease** | How the movie gets *to* this key: **Smooth** passes without stopping, **Ease in/out** slows at both ends, **Linear** is constant speed, **Hold** stays then jumps. |
| **Spin** | Extra whole turns around the look-at point on the way to this key. **...** opens the axis and **Constant speed**. |
| **Roll (deg)** | See **Keep upright**. |

To edit a key: go to it, move around, **Update position**, and **Look at** / **Focus on** to choose the targets. A line below the table shows the eye, look-at point and distance at the preview time (and the focus distance with depth of field).

## Look at and focus on

Every key can say two things besides where the eye is, each on its own and independently of the other keys' times:

- **Look at:** what the camera is aimed at. A **fixed point** (the default: where the pose aims) or **atoms**, tracked through the trajectory: a selection typed in the language of the filters (`protein`, `resname("AIN")`, `resid(12)`, a named selection ...; Enter applies it, red when it is not valid or selects nothing), the current selection, or one atom picked in the viewport. An expression is evaluated again for the system and frame that are shown, so it keeps working when the system is replaced; the centre is mass-weighted and made whole across periodic boundaries. The aim moves from one key's look-at to the next with the key's easing, so a camera can look at one molecule and then turn to another while the eye travels its own way. The look-at path is the *yellow* one in the viewport.
- **Focus on:** what is sharp. A key that sets it (**Set the focus on this key**) chooses **What the camera looks at**, a typed selection, **the selection** or **an atom**, **the point the view is aimed at**, or **a distance** from the camera, plus **Transition** (seconds, from the key's time) and **Ease** for the change of target. A key that does not set it leaves the focus as the key before it set it. **By default the focus is what the camera looks at**: before the first key that sets it, that is what is sharp, with the blur of **Visuals > Depth of Field** (off when it is off). The transition is shortened to end at the next key that sets the focus; the focus path is the *magenta* one.

**How blurred the rest is** is the look parameter **Depth of field blur** (Looks tab and look-parameter lane), not part of the key: key it, ease it and smooth it like any other look parameter, with **Key the blur here** in the Focus on popup as a shortcut. While a key sets the focus, the blur is on when that parameter is above 0, without the global depth-of-field switch.

Where a key is selected, **Look at** and **Focus on** act on that key only. Their targets are saved with the key and are copied, pasted, moved, stretched and deleted with it; undo covers them, and a movie's length scales their transitions.

While the movie is shown or recorded, a key that sets the focus decides what is sharp and how much the rest is blurred; it overrides the global depth-of-field **Focus** setting and the **Focus distance** look parameter. Atoms that are not in the current system are reported once and the key's saved point is used.

Workspaces made with the separate **Look-at** and **Focus** tracks, or with keys that followed a follow target or an atom, are converted when loaded: a camera key is added (on the path, so the movie goes the same way) where a track had a key, tracked keys look at the centre of their atoms, the focus keys become **Focus on** of the key at their time and their blur becomes keys of **Depth of field blur** with the same transitions. The eye path of such a movie can differ slightly from before.

## The camera path in the viewport

**Show path** (at the top of the Movie window) draws the path over the viewport while the editor is open (not in recorded frames). What to draw (time ticks, sight lines, cameras, spin rings) is set here in the Camera tab.

- The eye's path is blue, the look-at path yellow; each is brighter ahead of the preview time than behind.
- **Time ticks:** dots at round times (the step adapts to the movie length) with the time written at some, and chevrons for the direction. Close dots mean slow, far apart mean fast, so the easing can be read off. Yellow diamonds mark the same times on the look-at path.
- **Sight lines:** a thin line from the eye to its target at each tick. **Cameras:** a camera drawn at each key, orange at the preview time. **Spin rings:** the circle a spin goes round, with arrows and the turn count.
- **Key handles:** a round one on the eye (with the key's number and name) and a ring with a cross on what it looks at, joined by a line. White for a key that looks at a fixed point; blue for one that looks at atoms; orange at the preview time. Hovering one highlights the key in the camera lane and vice versa. **Click** goes to the key and picks it. **Drag** the eye handle to move the eye (the target stays), the ring to move the target (the eye stays), <kbd>Ctrl</kbd> to move both. The handle moves in the plane facing you; <kbd>Esc</kbd> cancels; a drag is one undo step.
- **<kbd>Ctrl</kbd> + click on the path** adds a key at that time without moving the camera.
- The **green camera** is the camera at the preview time: a green dot on the eye, a green ring (**looks at**), and a thick arrow between them. Orbit the scene to see the path from other sides.
- With keys that look at atoms, the look-at path follows them through the trajectory. It is computed a few points at a time (frames must be read), so it grows for a moment; the old path stays until the new one is ready.

## Three paths

The viewport shows the paths of the **camera** (blue), what it **looks at** (yellow) and what is **in focus** (magenta, where a key sets it), each with a handle at every key that sets it. **Drag** a handle to move that part of the key only (a tracked look-at or focus becomes a fixed point), <kbd>Ctrl</kbd> to move the eye and the aim together; release to apply, <kbd>Esc</kbd> cancels. **<kbd>Ctrl</kbd> + click** on the path adds a camera key there. The spin is made about the look-at point.

## Global depth of field (ordinary viewport)

Under **Visuals > Depth of Field**, **Focus** chooses what is sharp: **Look-at point** (default, follows the keys), **Distance** (**Focus distance**; **From view** takes the current one; key it as a look parameter to pull focus), **Focus target** (an independent atom/group).

To decouple focus from aim, select an atom or a group, choose **Focus target**, and press **Set focus from selection**. Only sharpness tracks that target: the camera position, look-at point and keys stay unchanged. A group uses its mass-weighted centre and is made whole across periodic boundaries. Focus depth is measured along the camera's viewing direction, not as the straight-line distance to the target.

The target and mode are saved in the workspace. Tracking uses the displayed coordinates, including recentering and orientation correction, in the viewport, live picture, Preview and recording; it has no playback-history-dependent smoothing. A group centre can reduce single-atom jitter. **Clear** removes the focus target; with no valid target, the UI reports that focus falls back to the look-at point. A target behind the camera is clamped to a small positive depth. Replacing the system clears the target so atom indices cannot silently refer to another molecule.

**Blur Strength** uses the upstream renderer's aperture: blur of distant objects as a percentage of the view height, independent of zoom level. The movie's **Depth of field blur** keys use the same units.

## A small FOV and focus tutorial

Open [fov_and_focus.via](Example-workspaces) and press the green **Preview** button. Its companion [fov_and_focus.xyz](Example-workspaces) is a tiny synthetic trajectory, included in the repository: no aspirin files are needed. Keep the two files together.

- **0-18 s, field of view:** all atoms and the camera stay fixed; blur is off. FOV changes from **45 to 20 degrees** (objects grow), then to **70 degrees** (objects shrink), then back to 45. This is lens zoom, not camera travel. The Camera table shows the changing FOV while distance stays at 32 A.
- **18-32 s, depth of field:** FOV, camera position and aim stay fixed. A movie-local focus key turns blur on over two seconds and tracks the centre carbon. The red foreground oxygens become sharp when it reaches their depth (22.5 s), then the blue background nitrogens become sharp at their depth (31.5 s).
- **32-34 s:** focus racks from the moving carbon to a fixed point on the red oxygen over one second.
- **34-36 s:** a no-blur key fades blur to zero over one second. All atoms become sharp again.

Open **Focus on** of the keys at 18, 32 and 34 s: the key at 18 s stores the carbon (atoms), the key at 32 s the red oxygen's fixed position, and the key at 34 s goes back to what the camera looks at. The blur, 0 to 3.5 % and back, is keys of **Depth of field blur** in the Looks tab. The example is in the format of the earlier separate tracks: it is converted to keys when it is loaded.

**In short:** FOV changes how much you see and the apparent size; depth of field changes what is sharp. Narrow FOV does not by itself enable blur. Increasing **Blur Strength** strengthens depth separation, not zoom.
