# Animation

Open **Windows > Animation** to play, pause or stop the trajectory. **Time** moves to a point in the run and **Speed** sets playback speed in frames per second; negative speed plays backward.

In the spatial view, <kbd>Space</kbd> plays or pauses. <kbd>←</kbd> and <kbd>→</kbd> step one frame; hold <kbd>Ctrl</kbd> to step ten.

> **Image placeholder:** the current Animation window with Interp., Time, Speed, Stride and the playback buttons; a second state shows Cubic Spline's Tension control.

## Interpolation

**Interp.** chooses how atom positions are displayed between trajectory samples.

| Mode | Behavior |
|---|---|
| **Nearest** | the nearest stored frame, without interpolating coordinates |
| **Linear** | straight interpolation through each frame |
| **Cubic Spline** | a smooth curve through the frames; **Tension** ranges from Catmull-Rom at 0 to easing in and out of each frame at 1 |
| **B-Spline** | a smoother curve that damps frame-to-frame jitter, but does not pass through the interior stored frames |

**B-Spline is a smoothed view, not an exact stored configuration**, even when stopped at an interior frame. Use Nearest when you need to inspect a stored frame's coordinates.

These controls change the displayed motion, not the input trajectory.

## Stride

**Stride** uses every Nth frame as an interpolation sample while playing. At 1, every frame is used. A larger stride can smooth motion but skips intermediate samples and can introduce interpolation artifacts. Playback speed is unchanged.

The slider offers values up to 10 when the trajectory is long enough. <kbd>Ctrl</kbd> + click lets you enter a larger value. When playback is stopped, stride no longer subsamples the trajectory; the chosen interpolation mode still applies, including B-Spline's smoothing.

Stride is a playback setting, not a frame filter for script evaluation or export. Use [periods](Periods-and-markers) to identify spans for analysis.

## Operations

The **Operations** menu changes the coordinates VIAMD shows without touching the input files. **Now** applies an operation to the current frame; **Every frame** keeps it active. **Options** holds the settings of **Center Target**.

| Operation | What it does |
|---|---|
| **Center Target** | moves a target to the middle of the box; see [Centering the trajectory](Spatial-view#centering-the-trajectory) |
| **Wrap into Box** | puts atoms inside the periodic box; molecules across a boundary can be split |
| **Make Whole** | joins molecular pieces split across a periodic boundary |
| **Recompute Bonds** | infers covalent bonds again from distances in the current frame |
| **Track bond changes** | reports bonds formed or broken relative to the persistent system graph without replacing it; see [Bonds and interactions](Bonds-and-interactions#track-changes-across-frames) |

> **Image placeholder:** the current Operations menu, including the bond-tracking scope and Advanced settings.

Operations are distinct from [Periodic images](Periodic-images), which repeat the drawing in neighboring cells without adding atoms.
