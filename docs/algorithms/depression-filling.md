# Depression Filling

## Purpose and signature

Removes depressions with `HydrologyOps.fillDepressions(Raster elevation)`.
The result contains independent `original` and `filled` rasters for before/after
display; the input is unchanged.

## Inputs, outputs, and parameters

Input is a single-band elevation raster. Valid raster-edge cells and valid cells
adjacent to NoData are treated as drainage outlets. NoData locations remain
NoData.

## Explanation

Uses Priority-Flood: seed the outlet cells in a min-heap ordered by elevation,
then visit each unvisited valid neighbor once. Its filled elevation is the
maximum of its original height and the current spill elevation. This is chosen
because it handles nested depressions in one traversal and has predictable
non-recursive memory use.

## Pseudo-code

```text
copy input to original and filled
mark edge and NoData-adjacent valid cells visited; push them into min-heap
while heap is not empty:
    pop the lowest spill elevation
    for each unvisited valid D8 neighbor:
        mark visited
        filled neighbor = max(original neighbor, spill elevation)
        push neighbor into min-heap
return original and filled
```

## Complexity

Time O(n log n) with the binary min-heap; auxiliary memory O(n), including
visited flags and heap storage. No recursion is used.

## Edge cases

NoData remains unchanged and adjacent cells form outlets. If every cell is
NoData, both snapshots remain NoData. Equal heap elevations are ordered by
row-major index for reproducibility.

## GUI exposure

The future Hydrology panel displays the `original` and `filled` result layers
side by side or as a toggle.
