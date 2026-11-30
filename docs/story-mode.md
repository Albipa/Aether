# Story mode

Story mode analyzes the active raster, chooses a terrain or image-oriented
sequence, derives scenes through `OperationRegistry`, and plays them in a
full-screen Swing window. It does not interpret arbitrary raster values as
physical elevation unless the input metadata and user provide that meaning.

## Inputs and outputs

- **Input:** any loaded single-band `Raster`; NoData, NaN, and infinities are
  excluded from statistics and remain transparent in rendered scenes.
- **Output:** an ephemeral `Storyboard` with a timed scene sequence,
  pre-rendered Java2D images, measured input statistics, and messages for
  skipped operations. It does not add derived layers to the project.
- **Controls:** choose a hero analysis, palette, and total duration before
  pressing **Present**. Full-screen playback starts automatically; **Space**
  pauses/resumes, **Left/Right** seeks between scene boundaries, and **Escape**
  exits.

## Template choice and parameters

Story mode counts valid cells, computes minimum, maximum, mean, population
standard deviation, mean four-neighbor absolute difference, and mean absolute
second difference, both normalized by the data range. It classifies a raster
as terrain-like when it is at least 3×3, has at least nine valid cells,
non-zero range, meaningful neighbor differences, normalized neighbor
difference no greater than 0.20, and normalized second difference no greater
than 0.08. Flat, tiny, or rough image-like rasters skip terrain-only analyses
and receive an explanation in the application log and storyboard notes.

Terrain scenes use the available registered operations (`hillshade`,
`slope-degrees`, and `flow-accumulation`). The selected hero analysis invokes
`viewshed`, `cost-distance`, or `flood-from-sea` with trace capture. The
viewshed/cost-distance origin is the highest valid cell; the flood level is
minimum plus 35% of the measured input range. Cost friction is one plus the
registered slope result divided by 45, with NoData preserved. Viewshed radius
is capped at 120 cell widths. Algorithm traces are converted to sequential
wavefront images by `AlgorithmTracePlayback`.

The final count-up reports the valid-cell count; the accompanying maximum is
the actual maximum sample. Viewshed and flood percentages use counts from the
computed result and trace. No values are inferred from raster dimensions or
fabricated.

## Playback explanation and pseudo-code

Each scene stores its actual raster result or rendered 3D view as a named
timeline layer. Eased opacity transitions cross-fade consecutive scenes.
Captions use a thin plain font with timed fade-in and fade-out. The opening
terrain scene begins at zero opacity; the final black image fades over the
summary.

```text
measure valid values and neighbor differences
if data is smooth terrain with meaningful relief:
    render point-cloud and ridge-line views
    run registered hillshade, slope, and flow-accumulation operations
    run the selected registered hero operation with trace capture
    render trace snapshots as a spreading light wave
else:
    render the input and, when non-flat, registered Sobel edges
append a count-up summary and fade to black
play the scenes on a Swing timer; allow pause and scene seeking
```

## Complexity, memory, and edge cases

Classification takes O(width × height) time and O(1) auxiliary memory.
Registered raster operations retain their own algorithmic complexity; raster
rendering is downsampled during playback, and 3D rendering uses at most 20,000
sampled grid points. Story rendering retains display images for scene
cross-fades, so memory is proportional to scene count and rendered resolution.

NoData holes propagate through registered operations and remain transparent.
Non-finite samples are treated as NoData. Empty and one-cell rasters still get
a short raster/summary/fade story. Flat data omits slope, hillshade, flow, and
hero scenes. Rasters smaller than 3×3 skip terrain derivatives. Missing
registered operations are logged and skipped; failures from unexpected
operation errors are reported rather than silently replaced.

## GUI exposure

Select the hero, palette, and duration beside the view toolbar, then click
**Present**; the non-blocking progress dialog includes cancellation.
