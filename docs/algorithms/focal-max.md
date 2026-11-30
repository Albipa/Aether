# Focal Maximum

## Purpose and signature

Computes a local maximum: `FocalOps.max(Raster source, int radius, WindowShape shape, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Radius is measured in cells; choose a rectangular or circular footprint and
either NoData or edge-replicated border behavior.

## Explanation and pseudo-code

```text
for each cell:
    visit the selected footprint
    if the footprint or selected border contains NoData: output NoData
    otherwise output its maximum
```

## Complexity and edge cases

Time O(n × footprint area), temporary memory O(1). Radius zero copies valid
cells; NoData is strict within the footprint.

## GUI exposure

The future Focal Tools dialog exposes maximum with a radius, shape, and border mode.
