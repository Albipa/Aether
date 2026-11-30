# Raster Resampling

## Purpose

Create a new raster on a different square-cell grid using nearest-neighbor or
bilinear sampling.

## Inputs and outputs

- Input: a `Raster` with finite cell size, origin, and sample geometry.
- Output: a new `Raster`; the input is unchanged.
- The output keeps the source lower-left origin and metadata. Its rows and
  columns are rounded up to cover the source extent.

## Parameters

- `targetCellSize`: finite, positive output cell size.
- Method: nearest neighbor or bilinear, selected by
  `RasterOps.resampleNearest` or `RasterOps.resampleBilinear`.

## Explanation

Each output cell is sampled at its world-coordinate center. Nearest neighbor
copies the value of the source cell containing that center. Bilinear sampling
interpolates between the four surrounding source cell centers. At raster
borders, samples are extended by repeating the nearest edge cell. Bilinear
output is NoData if a positively weighted source sample is NoData.

## Pseudo-code

```text
output dimensions = ceil(source extent / target cell size)
for each output cell:
    world center = output cell center
    if nearest:
        copy containing source cell, clamped to source borders
    else:
        find four source cell centers around world center
        clamp source indexes to source borders
        if any positively weighted sample is NoData:
            write NoData
        else:
            write weighted sum of the four samples
return output
```

## Complexity

- Time: O(output width × output height).
- Memory: O(output width × output height) for the returned raster.

## Edge cases

- Target cell size must be finite and positive.
- Output dimension rounding ensures the output covers the source footprint;
  its eastern or northern edge can extend beyond the source edge by less than
  one output cell.
- One-row and one-column rasters use edge replication.
- NaN, infinities, and the source NoData sentinel are treated as NoData.
- The source is not modified.

## GUI exposure

The current GUI has no raster tools; a future layer menu can offer “Resample”
with a target cell size and nearest/bilinear method.
