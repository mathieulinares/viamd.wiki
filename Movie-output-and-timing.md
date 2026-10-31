# Output and timing

> **Branch preview:** requires the separate [`video` branch](Movie-maker); Movie Maker is not in the `docu` baseline.

**Movie maker:** [Overview](Movie-maker) · [Editor and preview](Movie-editor-and-preview) · [Output and timing](Movie-output-and-timing) · [Camera and keyframes](Movie-camera-and-keyframes) · [Looks and representations](Movie-looks-and-representations) · [Overlays](Movie-overlays) · [Timeline](Movie-timeline)

## Output

<!-- TODO screenshot: capture the Movie Editor Output tab with format, resolution, FPS, quality and output-folder controls visible. -->

| Setting | What it does |
|---|---|
| **Select Output Folder...** | Where the movie is written. Recording is disabled until one is chosen. |
| **Filename Prefix** | `prefix.mp4`, or `prefix_00000.png`, `prefix_00001.png`, ... |
| **Format** | **MP4 H.264**, **MP4 H.265** and **WebM VP9** pipe frames straight into ffmpeg (it needs libx264, libx265 or libvpx-vp9 respectively); no image files are written. H.265 files are usually noticeably smaller and are tagged so QuickTime plays them. **PNG sequence** writes one image per frame. |
| **Quality (CRF)** | Video only. Lower is better and larger. H.264: 18 is close to lossless, 23 the default. H.265: 4 to 6 higher looks the same (default 28). VP9: 15 to 35 is usual (default 32, up to 63). |
| **ffmpeg** | Video only. The executable; a bare name is looked up on the PATH. |
| **Copy ffmpeg command** | PNG only. Copies a command that encodes the sequence into an MP4. |
| **Resolution** | **Window** (its size when recording starts), Full HD, Quad HD, 4K, 8K, or **Custom** (**Res X**, **Res Y**). |
| **Output FPS** | Frames per second. The frame count is length × FPS. |
| **Scale** | 100, 75, 50 or 25 % of the size above. Small renders much faster: use it to check a movie first. |
| **Samples per frame** | With temporal anti-aliasing: how many rendered images are averaged per frame. 0 uses the jitter sequence length. Fewer is faster, more smoother. |
| **Render only a range** | Renders the frames between two times (**Range (s)**), e.g. to redo a part. A PNG sequence keeps the frame numbers it has in the whole movie, so the files can replace the old ones. **Start at preview time** and **End at preview time** take the times from the playhead. |
| **Save a workspace copy with the movie** | Writes `prefix.via` next to the movie with the camera path, looks, overlays and settings. Opening it and recording again gives the same movie. |

While recording, **Pause** and **Resume** stop and carry on. The progress bar shows frames done and, after a few frames, the time left. The **Representations** window is locked while recording.

## Timing

<!-- TODO screenshot: capture the Movie Editor Timing tab with trajectory start/end and playback range, plus the camera keyframe table. -->

- **Trajectory Frames:** the first and last frame used. Start after end plays backwards.
- **Movie length (s):** applied on Enter. **Everything on the timeline scales with it** (camera keys, look and representation keys, overlays and fades, the trajectory start and end), so the movie keeps its shape and only gets faster or slower. Frame numbers and spin counts are unchanged.
- **Trajectory plays (s):** the movie times at which the trajectory is at its first and last frame. Before the start it is held on the first frame (for a fly-over first), after the end on the last. These are the blue **Start** and **End** lines in the timeline, where they can also be dragged.
- A grey line shows the average speed in frames per second and relative to the Animation window. **Match Animation speed** sets the movie length so the trajectory plays at that speed.

To vary the speed, pin frames on camera keyframes (**Frame** column below): between two pins the trajectory plays at whatever speed gets from one to the other. A pin before Start or after End moves that line out to it.
