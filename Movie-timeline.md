# The timeline

> **Branch preview:** requires the separate [`video` branch](Movie-maker); Movie Maker is not in the `docu` baseline.

**Movie maker:** [Overview](Movie-maker) · [Editor and preview](Movie-editor-and-preview) · [Output and timing](Movie-output-and-timing) · [Camera and keyframes](Movie-camera-and-keyframes) · [Looks and representations](Movie-looks-and-representations) · [Overlays](Movie-overlays) · [Timeline](Movie-timeline)

<!-- TODO screenshot: capture the Movie Editor timeline with the ruler, camera, trajectory, lens, representation, overlay and look lanes visible; include the lane toggles and playhead. -->

The lanes share the time axis; the yellow line is the playhead. Above them, **Lanes** is a row of toggles, one per lane (lit when shown): **Ruler**, **Camera**, **Trajectory**, **Lens**, **Representations**, **Overlays**, **Rep keys** and **Look**, in the order the lanes are drawn. On the line below, **All**, **Camera work** and **Scene work** are presets and **Layout...** opens lane height, **Fit to window**, **Snap to frames**, **Show whole movie** and the representations lane's **Lines** and **Block height**. When the **Rep keys** or **Look** lanes are on, a second row picks what they show. Numbers on the lanes' axes and in the mouse readout are short: at most two decimals, without trailing zeros.

## Lanes

- **Ruler:** the time axis with a tick per frame once frames are a few pixels apart, the movie's markers as yellow triangles (click to go there), and the preview time. Click or drag in it to move the preview time. Every lane has its name in its top left corner.
- **Trajectory:** the frame shown at each moment. Drag the blue **Start** and **End** lines. Orange dots are keys with a pinned frame: drag sideways for time, up or down for frame.
- **Camera lane:** the camera on one lane. Before the first key and after the last one the lane is hatched grey: the camera holds still there. The first row has keys as orange dots with number and name (yellow at the preview time). Drag sideways to change when, click to go there, right click for **Go to** and **Remove** (and the name), double click an empty spot to add a key there on the path, without moving the camera. Row **Look at**: a blue band over keys that look at atoms ("3 atoms", "atom 12"). Row **Focus**: a magenta band from each key that sets the focus to the next one that does, its transition darker, with what is sharp and the blur. Row **Spin**: a purple band over stretches with extra turns (`+2 x`). Row **Frame**: a green mark, with the frame number, at each key that pins a frame. A key added by double click looks at the atoms its two neighbours look at; a spin's turns stay with the part ending at the later key.
- **Lens:** field of view (left axis, degrees, 1 to 170) and camera distance (right axis) on one plot, with a legend. Drag dots sideways for time and up or down for value; each dot belongs to its curve's axis (distance moves the camera along its line of sight).
- **Look parameter lane:** the parameter chosen at the top. Double click adds a key, drag changes it, right click removes.
- **Representation lane:** the property chosen with the two lists next to it. The line is the value, dots are keys; same editing. For **Visible**, double click turns it around at that time; the first one on a representation without keys also keys its present state at 0 so it holds until then.
- **Representation overview:** see [above](Movie-looks-and-representations#the-overview-lane).
- **Overlay lane:** overlays as bars (one row and color per kind), markers as small yellow triangles. Drag a bar to move it, an end to change when it starts or stops. Moving a whole bar moves the in and out times of its subplots; small ticks in a bar show where subplots come in. Hover for name and times.

## Picking and moving things together

Camera keys, trajectory, lens (distance and FOV), look-parameter and representation-lane keys, overlay bars and overview blocks can be picked and moved as a group.

- **Pick:** click an item (a white ring shows it). **<kbd>Ctrl</kbd> + click** adds or removes. **Drag on a lane's empty background** draws a box (<kbd>Ctrl</kbd> or <kbd>Shift</kbd>: adds; in the camera lane it picks by time only). A click on the background puts all down. **Pick all** (<kbd>Ctrl</kbd> + <kbd>A</kbd>) picks the camera keys and the shown look and representation keys. A camera key is one key in every lane it appears in. Clicking a key's handle in the viewport picks it too.
- **Move:** drag a picked item and all move by the same time and, in lanes with a value, by the same amount (frame, distance, FOV, parameter value, property value; colors and **Visible** move in time only). A tooltip shows how far (`5 keys: +1.20 s  +0.5`). The group stays inside the movie, keeping the spacing, and lands on frames with **Snap to frames**. Dragging an unpicked key picks it alone. One drag is one undo step. A key landing on another in the same lane replaces it on release.
- **Bars and blocks:** dragging a picked bar or block by its middle moves everything picked by the same time, and takes along what is timed inside a bar. A block stops at other blocks of its representation. Dragging an end still changes only that end. <kbd>Delete</kbd> removes picked blocks and keys (never an overlay). Unkeyed blocks cannot be picked.
- **Stretch:** the percentage box next to **Copy** stretches the time between picked items about the first one or the preview time (the list beside it). 100 % is unchanged. It stops where something would leave the movie. One undo step.
- **Inspector:** a line above the lanes says how many of each kind are picked. **first at** moves all so the first is at the typed time. The ease list sets how the movie gets to every picked key (**(mixed)** when they differ). One picked camera key can be renamed there.
- **Keyboard** (mouse over the lanes): left/right move picked keys one frame (<kbd>Shift</kbd> one second, <kbd>Ctrl</kbd> ten frames); up/down change the value of the lane last used (<kbd>Shift</kbd> ten steps); <kbd>Delete</kbd> removes; <kbd>Esc</kbd> puts down; **<kbd>Ctrl</kbd>+<kbd>C</kbd>** / **<kbd>Ctrl</kbd>+<kbd>V</kbd>** copy and paste with the first at the preview time. **Pick all**, **Put down**, <kbd>Delete</kbd>, **Copy** and **Paste** above the lanes do the same.

## Zoom, panning and layout

- <kbd>Ctrl</kbd> + wheel zooms time; **Show whole movie** resets. Because dragging on the background picks, pan with the **middle mouse button**, **<kbd>Shift</kbd> + wheel** or sideways scrolling.
- **Lane height** (60 to 400 px) times each lane's proportion (drag between lanes to change it). The window scrolls with the wheel when lanes do not fit; the overview, overlay and camera lanes grow to fit their rows without making others taller. **Fit to window** shares the window height among the lanes instead, and then the wheel zooms.
- The **Lanes** toggles hide or show a lane; the settings below are in **Layout...**.
- **Snap to frames** (default on): dragged keys, the playhead, the trajectory start and end, and keys added at the preview time land on a frame at the **Output FPS**.
