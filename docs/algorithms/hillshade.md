# Hillshade

## Purpose and signature

Illuminates terrain: `TerrainOps.hillshade(Raster elevation, double azimuthDegrees, double altitudeDegrees, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Azimuth is clockwise from north in [0, 360]; altitude is above the horizon in
[0, 90]. The 3×3 Horn stencil estimates the surface normal.

## Explanation and pseudo-code

```text
for each cell with a complete valid 3x3 stencil:
    estimate east and north gradients
    dot normalized terrain normal with light vector
    output 255 * max(0, dot)
```

## Complexity and edge cases

Time O(n), scratch memory O(1). NoData and border behavior follow the selected
stencil mode. A flat surface is illuminated by sin(altitude).

## GUI exposure

The future Terrain menu exposes hillshade with azimuth, altitude, and borders.
