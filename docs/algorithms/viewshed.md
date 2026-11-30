# Viewshed

## Purpose and signature

Computes which DEM cells are visible from one observer and can optionally
count visibility from multiple observers:
`ViewshedOps.viewshed(dem, observerCol, observerRow, observerHeight,
targetHeight, maxRadius, earthCurvature, captureTrace)` and
`ViewshedOps.viewshedCount(...)`.

## Inputs and outputs

- `dem`: elevation raster; the observer must be on a valid cell.
- Observer position is a zero-based column and row.
- Observer and target heights are non-negative heights above their DEM cells,
  in the same units as DEM elevations.
- `maxRadius` is a finite, non-negative distance in the raster's world units.
- The single-observer output is 1 for visible cells, 0 for hidden or
  out-of-radius valid cells, and NoData for DEM NoData.
- The optional observer-count output contains the number of observers that
  see each valid cell.
- With `earthCurvature=true`, coordinates and elevations must use meters.
  Spherical Earth drop is `distance² / (2 * 6,371,000 m)`; atmospheric
  refraction is not modeled.

## Algorithm and pseudo-code

This implementation uses target-centered radial ray sampling rather than a
sweep. It is intentionally direct and easy to compare with a brute-force
line-of-sight implementation. Each target is sampled along the center-to-center
ray at intervals no greater than one quarter of a cell's distance; the nearest
cell supplies terrain elevation. A sampled NoData cell blocks the ray. Sampling
the target cell itself before the endpoint is skipped.

```text
for each valid target whose center is within maxRadius:
    if target is the observer:
        mark visible
    else:
        observerZ = DEM(observer) + observerHeight
        targetZ = DEM(target) + targetHeight - curvatureDrop(distance)
        visible = true
        sample the center-to-center ray at <= 0.25-cell intervals:
            map sample to nearest DEM cell
            ignore observer and target cells
            if sample is NoData: visible = false; stop
            terrainZ = DEM(sample) - curvatureDrop(sampleDistance)
            sightlineZ = linear interpolation(observerZ, targetZ)
            if terrainZ > sightlineZ: visible = false; stop
        store 1 if visible, otherwise 0
        if visible and tracing:
            eventTime = distance / maxRadius
```

Earth curvature drop is zero when curvature is disabled. A cell is visible
when no sampled terrain point is strictly above the apparent sightline;
equality is visible. This is not a symmetric relation when observer and target
heights differ, because reversing the endpoints swaps which height applies to
each location.

## Complexity

For `V` valid targets and ray length `L` in cells, one observer costs
`O(V * L)` time in the worst case, with early exit at the first obstruction.
The output uses `O(V)` space; tracing adds one event-time raster. The
multi-observer count API repeats the ray tests per observer and stores only one
count raster.

## Edge cases

A zero radius evaluates only the observer cell, whose trace time is zero.
Invalid observer coordinates use the raster's bounds exception; an observer
on NoData is rejected. DEM NoData targets remain NoData and intermediate
NoData blocks visibility. Non-finite or negative heights and radii are
rejected. Curvature assumes meter units and does not apply atmospheric
refraction. Event times are radial distance divided by the requested radius;
hidden and out-of-radius cells have NoData event times.

## GUI exposure

The future Analysis panel exposes “Viewshed” with observer, height, radius,
curvature, and animation-trace controls.
