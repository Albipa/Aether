# Focal Range

## Purpose and signature

Computes local maximum minus minimum:
`FocalOps.range(Raster source, int radius, WindowShape shape, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Radius is measured in cells. Choose a rectangular or circular footprint and a
border mode.

## Explanation and pseudo-code

```text
for each cell:
    visit the selected footprint
    if any sample is NoData: output NoData
    otherwise output maximum - minimum
```

## Complexity and edge cases

Time O(n × footprint area), temporary memory O(1). Border-crossing behavior is
caller-selected; a non-finite result becomes NoData.

## GUI exposure

The future Focal Tools dialog exposes range with radius, shape, and border mode.
