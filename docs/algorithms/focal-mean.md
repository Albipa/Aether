# Focal Mean

## Purpose and signature

Computes a local average: `FocalOps.mean(Raster source, int radius, WindowShape shape, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Radius is measured in cells. `RECTANGLE` includes the square; `CIRCLE` includes
cell offsets whose squared distance is at most radius squared.

## Explanation and pseudo-code

```text
for each cell:
    visit the selected footprint using the chosen border mode
    if any sampled cell is NoData: output NoData
    otherwise output arithmetic mean
```

## Complexity and edge cases

Time O(n × footprint area), temporary memory O(1). Radius zero copies valid
cells. Border-crossing windows are NoData or edge-replicated as selected.

## GUI exposure

The future Focal Tools dialog exposes mean, radius, shape, and border mode.
