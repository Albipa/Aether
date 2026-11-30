# Software 3D terrain rendering

`aether.render.Raster3DRenderer` projects an elevation raster into a Java2D
`BufferedImage`. It uses no graphics API beyond Java2D image buffers and no
native libraries. The elevation raster defines geometry; an aligned color
raster supplies colormap values. The same renderer can therefore show slope,
flow accumulation, or another layer on a DEM surface. Inputs must have
identical dimensions, cell size, and lower-left origin.

## Camera and perspective math

The camera is an `OrbitCamera` with yaw, pitch (radians), distance, and a world
coordinate target. Raster columns increase east; row zero is north. Yaw zero
places the camera south of the target and looks north. Let the camera direction
from target be

```text
offset = (d cos(pitch) sin(yaw), -d cos(pitch) cos(yaw), d sin(pitch))
```

The normalized forward vector (camera toward target) is
`(-cos(pitch) sin(yaw), cos(pitch) cos(yaw), -sin(pitch))`; the right vector is
`(cos(yaw), sin(yaw), 0)` and camera-up is their orthogonal complement
`(-sin(yaw) sin(pitch), cos(yaw) sin(pitch), cos(pitch))`. A point relative to
the camera is dotted with these three basis vectors to obtain camera-space
right, up, and depth coordinates.

For viewport height `H`, width `W`, and vertical field of view `fov`, the focal
length in pixels is

```text
f = min(W, H) / (2 tan(fov / 2))
screenX = W / 2 + f * cameraRight / depth
screenY = H / 2 - f * cameraUp / depth
```

Points in front of the near plane are clipped; triangles crossing it are
clipped in camera space before projection. Raster elevations are multiplied by
vertical exaggeration around the camera target elevation.

## Hidden-surface removal

Every adjacent valid grid quad is split into two triangles. Triangles are
clipped, projected, and scan-converted into a z-buffer. Screen-space
barycentric weights interpolate reciprocal depth, which is perspective-correct.
The z-buffer is then used to reject hidden ridge-line segments, wireframe
segments, and point-cloud samples. Thus visibility is independent of raster
row order and works from all yaw angles; the renderer does not rely on a
painter's-order approximation.

## Styles and adaptive sampling

* **Ridge lines:** selected raster rows are drawn as glowing lines; hidden
  sections are suppressed by the depth buffer.
* **Point cloud:** visible grid samples are drawn as soft dots.
* **Wireframe:** horizontal and vertical grid edges are depth-tested.

Sampling preserves both raster endpoints and chooses a grid no larger than the
configured maximum point count (40,000 by default). A 200-by-200 input is
rendered at full sample density; larger rasters are reduced before projection.
Color normalization uses the sampled color range so large layers do not require
a full-raster statistics scan on every frame.
During mouse motion or camera drift, `Raster3DView` automatically uses a
half-size viewport, at most 10,000 mesh points, and a smaller bloom radius; it
restores full quality after motion settles. The resulting scene uses the 2D
renderer's thresholded separable Gaussian blur and additive bloom path.

## Camera animation and interaction

`OrbitCamera.interpolateTo` linearly interpolates pitch, distance, and target,
and interpolates yaw along the shortest angular arc. `Timeline.resolve` uses
this method for camera keyframes, so orbit state can be animated. `Raster3DView`
is a Swing component: drag to orbit, wheel to zoom, and
`setAutoDrift(true)` to enable a slow real-time yaw drift. Manual dragging stops
the drift.

## Pseudocode

```text
sample height and color rasters on an adaptive shared grid
transform each height vertex to camera coordinates
for every valid grid quad:
    split quad into two triangles
    clip triangles against the near plane
    project and rasterize triangles, keeping nearest reciprocal depth
for the selected style:
    project each line or point
    clip to viewport and near plane
    draw only samples whose depth is not behind the z-buffer
extract bright pixels
apply separable Gaussian blur
add bloom to the rendered image
```

The grid transform and depth pass are `O(V + T + P)`, where `V` is the sampled
vertex count, `T` is the number of covered triangle pixels, and `P` is the
viewport pixel count for image allocation and bloom. Working memory is
`O(V + P)`; it stores primitive vertex arrays and one depth buffer rather than
per-cell objects or frame snapshots.

No external implementation or code was copied or adapted for this feature.
